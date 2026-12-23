---
layout: post
title: "I Really Wanted HTMX to Work"
mermaid: true
---

A few days ago, I wrote a function called `confirmDiscard()`.

Imagine a page with two sections, Work and Home. Each has its own settings and a form for adding notes.

You start writing a note in Work. Before you finish, you rename Home to Personal and click Save. A dialog appears.

> You have unsaved changes in another form. Discard them to continue?

I even wrote a Playwright test to make sure the dialog appeared. The test passed.

But why should renaming Home delete a half-written note in Work?

## Why I Chose HTMX

I'm a backend engineer. I already had my data models, validation, and login code in Python. Why send JSON to the browser and build the HTML there when I could send the HTML directly?

I liked how [Hotwire](https://hotwired.dev/) worked in Rails. With [HTMX](https://htmx.org/), I could do something similar in Starlette. I used Mustache for templates, [Alpine.js](https://alpinejs.dev/) for small things like dropdown menus, and Tailwind for CSS.

I liked this setup so much that I wrote my own Mustache renderer, [Fstache](https://github.com/servletcloud/fstache).

At first, it worked really well. For example, to load 20 more items, HTMX just replaced the list footer with those items and a new footer. I used the same templates as on the first page.

I used Bun to build the CSS and JavaScript. I didn't need a JSON API, a client-side cache, or a second test runner.

## The HTTP Endpoint That Said "Copied!"

I wanted the Share button to create a public link and copy it to the clipboard in one click.

At first, the server sent the URL back in an HTTP response header. Alpine then tried to copy it. Sometimes that failed.

[Browsers have different rules for clipboard access](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API#security_considerations). In some browsers, you only have a short time after a click to write to the clipboard. If you wait for the server to reply, it may be too late.

So I changed the code. For each item you hadn't shared yet, Python put a new share ID and a signed URL in the HTML. When you clicked Share, Alpine could start copying the URL right away. At the same time, HTMX sent a `POST` to save the ID.

The funny part came when you clicked *Copy link* on an item you'd already shared. The browser had the URL. There was nothing left to save.

I made an HTTP request anyway.

```mermaid
flowchart TD
    Click[Click Copy link] --> Alpine[Alpine writes to the clipboard]
    Click --> HTMX[HTMX requests copy-link-feedback]
    Alpine -->|Write fails| Warn[Log a warning]
    HTMX -->|Server returns HTML| Success[Show Copied!]
```

If the copy failed, Alpine logged a warning. If the HTTP request succeeded, HTMX put "Copied!" on the button. Both could happen on the same click.

Alpine could have shown "Copied!" as soon as it knew the copy had worked. Why was I asking the server to tell me what happened in the browser?

## Where the Complexity Went

By the time I built that page, my little browser script, `app.ts`, had grown to 465 lines. It displayed local times, copied links, restored the scroll position, and managed keyboard focus.

I'd need much of that code with any framework. What surprised me was how often a small change meant editing JavaScript, CSS, templates, and Python.

Here's a summary of three commits I made in 26 minutes on December 18.

* **16:04** Add the page and its database schema
* **16:13** Show progress and disable buttons during HTMX requests
* **16:30** Fix which buttons get disabled and when the progress indicator appears

### My Python handlers knew the DOM IDs

Mustache keeps most of the logic out of templates, so I put it in Python. I wrote classes like `_NoteFormViewState` to track which forms were open, which options were selected, and where to show errors.

A different template engine could have saved me some work. But say the server rejected the new name for a section. I wanted to keep the form open, keep the name you'd typed, and show the error below it. Here's what my Starlette handler returned. I've simplified a few names in the examples.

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

Python had to know the exact ID of the HTML element for the error message. It built that ID with `f"edit-section-error-{section_id}"`. I used `200` because I'd set up HTMX to skip HTML updates on `4xx` responses.

I still had an API to maintain. Part of it was a set of CSS selectors.

Here's how HTMX 4.0.2 updated the list, its subtitle, and a button when you changed a filter.

```html
hx-target="#results"
hx-select="#results"
hx-swap="outerHTML"
hx-select-oob="#results-subtitle, #categories-toggle"
```

If I renamed `results-subtitle` in `main.mustache`, the filters in `filters.mustache` would stop updating the subtitle. I'd get no warning.

### My handlers also knew which page you were on

If you hid an item in the main list, a small bar with an Undo button took its place. If you hid the same item on its own page, it stayed on screen.

Both buttons called the same endpoint. To decide which HTML to return, the Python handler read the page URL from the `HX-Current-URL` header.

```python
url_state = PageUrlState.from_hx_current_url(request)
```

One thing I like about HTMX is [locality of behavior](https://htmx.org/essays/locality-of-behaviour/). You can often tell what a button does just by reading its HTML.

In my case, I also had to read the Python handler, the view builder, the template, and sometimes even the URL parser.

## Back to That Unfinished Note

Remember what happened when you tried to rename Home? The form had these two lines.

```html
hx-target="#sections"
hx-swap="outerHTML"
```

I told HTMX to replace both sections after each change. The controls for each note depended on the whole list.

For example, every note editor had a dropdown for moving the note to another section. Rename Home to Personal and the dropdowns in Work had to change too.

Even the length of the name mattered. All the notes and section names shared one character limit. If you had four characters left, renaming Home to Personal used all four. The Add button would disappear from both sections.

So after each change, Python read the latest data from the database and rendered both sections again.

There was one small problem. Your half-written note in Work wasn't in the database. The only copy was in the text box I'd just told HTMX to replace.

I could have updated smaller parts of the page. But for every change, I'd have to keep track of all the places that used the same data. If I missed one, you'd see old information. If I replaced too much, you could lose what you were typing.

So I wrote `confirmDiscard()`. Before each request, it checked the other forms HTMX was about to replace. If you'd changed any text or dates, it asked if you wanted to discard those changes.

That's when I decided to switch. Renaming Home really did affect Work. **But why should you have to choose between saving the new name and keeping your draft?**

## Why the Draft Survives

I switched to Vue for the pages that require a login. Let's try the same thing again.

Say you type "Ask Sam about Friday" in Work, then rename Home to Personal. The server still sends back both sections, this time as JSON. It still has no idea what you just typed in Work.

Each section has an ID that stays the same even when its name changes. Vue uses that ID to recognize the section already on screen. It can update the heading and the dropdown menus without replacing the text box in Work.

I also changed when the form reads the saved text. It does that **only when you open the note**. After that, it keeps what you type, even if the server sends both sections again.

I could easily have made the same mistake in Vue. In fact, I spent part of the next day fixing other bugs where drafts disappeared or the cursor jumped to another field.

My old Playwright test checked that the warning appeared. The new one starts a note in Work, changes settings in both sections, and checks that the text is still there.

Today I have Vite, TypeScript, Vue Router, a JSON API, a client-side cache, and a second test runner. Almost everything I wanted to avoid when I started.

I still deploy a single Docker image.

And when you rename Home halfway through writing a note in Work, nothing happens to your note.

I wish I'd understood sooner that this was the kind of simplicity I wanted.
