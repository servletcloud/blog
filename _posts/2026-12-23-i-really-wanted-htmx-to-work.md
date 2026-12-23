---
layout: post
title: "I Really Wanted HTMX to Work"
mermaid: true
---

When I started this project, the standard frontend setup felt hard to justify. Just to get a button on screen, the default path pulls in Node or Bun, a massive lockfile, Vite, `tsconfig.json`, a JSON API, duplicated schemas, a client-side cache, and a second test runner, often along with a separate Node SSR deployment (or a multi-stage Dockerfile and an asset-manifest bridge).

As a backend engineer, I already had a capable language on the server with my domain models, validation, and auth. Serializing everything to JSON just to rebuild HTML in the browser felt unnecessary when the server could return HTML directly. [Hotwire](https://hotwired.dev/) in Rails, and then [HTMX](https://htmx.org/) for Python, offered a simpler alternative: fewer moving parts, one monolith, one build, and one Docker image.

I committed to a minimal stack: Python and Starlette, Mustache, HTMX, [Alpine.js](https://alpinejs.dev/) for small local touches, and Tailwind. I bought in enough that I wrote [**Fstache**](https://github.com/servletcloud/fstache), my own Mustache renderer, along the way.

Early on, it worked really well. Shipping was fast, there were no build pipelines or client caches to babysit, and swapping server-rendered HTML felt clean and direct. Then the app grew more interactive, and the complexity I had kept out of my build pipeline started showing up inside the application itself.

## The Surprisingly Complicated Copy Link Button

The first real sign of friction came from an ordinary Share button. The requirement was simple: click Share, create a public link, and copy it to the clipboard.

My first approach was to keep the server in charge. On click, HTMX would hit the server, the server would generate the link and send it back in a custom HTTP response header, and an Alpine directive would copy it. That failed immediately. Browsers only allow clipboard writes during an active **user gesture** (formally *[transient user activation](https://developer.mozilla.org/en-US/docs/Glossary/Transient_activation)*). Because HTMX sends the request asynchronously and fires its response handler in a later event-loop turn, that gesture context is already gone, and the browser blocks the write.

```mermaid
sequenceDiagram
    actor User
    participant Browser as Browser (Alpine)
    participant Server

    User->>Browser: Click Share (gesture active)
    Browser->>Server: Async HTMX POST /share
    Server-->>Browser: 200 OK + share URL header
    Note over Browser: User gesture already expired
    Browser--xBrowser: Clipboard write blocked
```

To make it work, the button had to split responsibilities. Whenever the server rendered an unshared item, it speculatively generated a share ID and signed URL and embedded both in the HTML. On click, Alpine copied the URL synchronously while HTMX sent a `POST` to persist the share ID and morph the updated controls back into the page:

{% raw %}
```html
<button
  x-data
  x-copy
  data-copy-text="{{ share_url }}"
  name="share_id"
  value="{{ share_id }}"
  hx-post="/articles/{{ id }}/share"
  hx-swap="none"
  hx-select-oob="#card-actions-{{ id }}:outerMorph,
                 #toolbar-{{ id }}:outerMorph"
  hx-sync="#item-{{ id }}:drop"
  hx-disable="#card-actions-{{ id }} button,
              #toolbar-{{ id }} button">
```
{% endraw %}

```mermaid
sequenceDiagram
    actor User
    participant Browser as Browser (Alpine)
    participant Server

    Server-->>Browser: HTML with speculative share_id & share_url
    User->>Browser: Click Share (gesture active)
    par Same gesture turn
        Browser->>Browser: Alpine copies share_url synchronously
    and Async persistence
        Browser->>Server: HTMX POST /articles/{id}/share
        Server-->>Browser: Updated HTML (outerMorph)
    end
```

Copying an already shared link was even stranger. I ended up with a dedicated HTTP endpoint whose only job was to return the "Copied!" confirmation HTML. Only the browser knew whether the clipboard write actually succeeded, yet the server rendered the confirmation anyway, meaning the UI could happily say "Copied!" even when copying failed.

Clipboard access is a browser concern in any framework. The awkwardness came from trying to route a browser-only fact through server-rendered UI.

## It Turns Out the Browser Knows Things

That pattern kept coming up.

Because the server doesn't reliably know the user's local timezone or clock, it rendered timestamps in UTC. JavaScript then had to sweep the DOM on page load to localize them, and run again every time HTMX swapped in a new fragment:

```javascript
localizeDatetimes();

document.addEventListener("htmx:after:process", (event) => {
  const root = event.target instanceof Element ? event.target : document;
  localizeDatetimes(root);
});
```

That gave me a two-stage rendering pipeline where every dynamic fragment needed client-side post-processing. Over time, my "occasional browser script" (`app.ts`) grew to 465 lines covering minute-by-minute relative timestamps, timezone detection for calendar exports, clipboard access, history inspection, viewport sizing, scroll restoration, reduced-motion preferences, and keyboard focus.

Small UI details also dragged me into browser timing bugs. Take something as ordinary as opening a dropdown menu near the bottom of the screen and flipping it upward so it doesn't get cut off. You can't measure where the menu sits until it is actually on screen, so I had to wait for Alpine to unhide it, and then wait for the browser's next paint frame before checking its position:

```javascript
$nextTick(() =>
  requestAnimationFrame(() =>
    $refs.menu.classList.toggle(
      "is-up",
      $refs.menu.getBoundingClientRect().bottom > innerHeight
    )
  )
)
```

Putting the cursor into a newly opened inline form had the same kind of timing trouble: if a CSS transition delayed when the input became visible, calling `.focus()` ran too early and did nothing.

Managing in-flight requests took just as much fiddling. Every button needed a policy for disabling controls, blocking double-clicks, and avoiding a flashing spinner when the server responded quickly. My Git log from December 18 sums it up in 26 minutes:

* **16:04:** Add structured profile UI and schema
* **16:13:** Add in-flight HTMX feedback and disable guards
* **16:30:** Fix personalization HTMX disable selectors and pending feedback timing

At that point, it no longer felt like sprinkling a little JavaScript onto server-rendered HTML. I was still doing stateful frontend work, just coordinating Alpine, paint frames, CSS transitions, and HTMX swaps manually.

## Where the Complexity Went

The bigger surprise wasn't the JavaScript glue. It was how much frontend complexity migrated into Python and HTML.

### A frontend view layer in Python

One reason I liked server rendering was avoiding a second set of data models for the UI. Because Mustache is intentionally logicless, though, presentation decisions moved into Python instead. For the personalization page alone, I accumulated a set of view-state classes (`_SpaceViewState`, `_ItemViewState`, `_NoteFormViewState`, `_LanguageFormViewState`, `_InlineErrorViewState`, `_PageViewState`) and builder functions to compute selected options, open panels, error text, and display flags. I had avoided client-side view models by rebuilding them on the backend.

Forms made this even more noticeable. Handling an invalid submission meant parsing input, validating fields and business rules, preserving submitted values, rebuilding dropdown options, keeping the right inline editor open, and returning the right error fragment. My handlers started looking like this:

```python
return HTMLResponse(
    body,
    status_code=200,
    headers={
        "HX-Retarget": f"#{error_slot_id}",
        "HX-Reswap": "innerHTML",
    },
)
```

Callers constructed identifiers like `f"edit-space-error-{space_id}"`, and because my HTMX config ignored `4xx` swaps, validation failures returned HTTP `200`. Each decision made sense on its own, yet together they meant Python needed to know exact DOM IDs and swap strategies just to show an inline error.

### HTML as an untyped API contract

With a JSON API, you expect to maintain a contract between backend and frontend, and TypeScript or schema validation usually catches mistakes early. With HTMX, that contract doesn't go away; it just lives inside your markup:

```html
hx-select="#stories-feed"
hx-select-oob="#stories-subtitle, #stories-categories-toggle"
```

DOM IDs, CSS selectors, HTML nesting, swap modes, custom headers, and event names effectively became my API. Rename an ID or reorganize a Mustache partial, and an interaction elsewhere could break without any static check warning you.

### Page context leaking into handlers

A single user action often affects several parts of the page. Clicking Share can update two Share buttons, a Shared badge, an Unshare option, a filter pill, and feed membership.

Returning the canonical HTML for an item and letting HTMX pick out pieces via `outerMorph` kept things organized, though it meant a handler might reload extra metadata and render a whole card just to update a button. Stranger still, handlers began needing to know *which page* the user was on:

```python
url_state = StoriesUrlState.from_hx_current_url(request)
```

Hiding an item in the main feed collapsed it into an Undo bar, while hiding it in a detail view kept it visible. The domain operation was identical, but the backend had to parse the browser's current URL to decide what HTML to send back.

### Fading locality and slower tests

HTMX's [locality of behavior](https://htmx.org/essays/locality-of-behaviour/) is lovely for simple CRUD. On a real feature in my app, understanding one interaction meant keeping a Python handler, a view builder, several Mustache partials, Alpine directives, `app.ts`, feature CSS, and global HTMX listeners in mind at once. One personalization feature alone ran past 2,500 lines across five main files before counting shared partials, JS, or tests.

Testing also got heavier. A Python unit test can check a view builder, and an HTTP test can inspect an HTML string, but neither tells you whether an unfinished note survives an HTMX morph and Alpine re-initialization. To actually verify that, you need Playwright and a real browser, which makes for a much slower feedback loop.

## The Breaking Point: `confirmDiscard()`

Everything up to this point was manageable. I wrote conventions into my `AGENTS.md`, refactored handler dependencies, standardized canonical HTML responses, and kept going because I genuinely wanted the stack to work.

Then I added multiple independently editable sections to the personalization page. You could be halfway through typing a note in one section, click an unrelated action somewhere else on the page, and the incoming HTML swap would wipe out everything you had typed.

My workaround was a function called `confirmDiscard()`. Once I wired it up, the browser was interrupting users to ask:

> Would you like to discard your unfinished work so I can perform this completely unrelated action?

That was where I drew the line. Up until then, every workaround was an engineering trade-off I was willing to live with to keep a single monolith. `confirmDiscard()` was a UX flaw forced onto users by the architecture.

## Where the Boundary Actually Sits

Some of this friction came from my stack choices. A batteries-included form library, a more expressive template engine, or finer swap targets would have smoothed over several of these issues. None of them were unsolvable, but every workaround pushed me closer to maintaining an ad-hoc frontend framework without static types or fast component tests.

The lesson isn't that HTMX doesn't scale. HTMX shines when **the server already knows everything needed to decide the next visual state of the page**, like in dashboards, admin tools, and search-and-filter views.

The trouble starts when the browser becomes the authority on the UX: unsaved drafts, open editors, keyboard focus, clipboard results, scroll position, and in-flight requests. Past that point, you have a stateful client application whether your `Dockerfile` reflects it or not.

I still like what HTMX stands for, and I still resent the upfront ceremony of modern frontend tooling. Still, pushing browser state and server data through one stream of HTML fragments doesn't remove complexity; it just mixes them together. Once an app gets genuinely interactive, drawing a real frontend boundary is the simpler choice.

> Everything should be made as simple as possible, but not simpler.
