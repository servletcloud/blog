---
layout: post
title: "From 2 Minutes to 15 Seconds for 1 Cent a Run: Rebuilding CI for AI Coding Agents"
mermaid: true
---

Over the past two days, I spent some time rebuilding the test loop for my personal project. (I have not done the math on how many runs it takes to pay back two days of tinkering, mostly because I would rather not know.)

My full verification suite (unit tests, integration tests against real PostgreSQL, [Valkey](https://valkey.io/), and S3-compatible [RustFS](https://rustfs.com/), plus Playwright tests in Chromium) used to take around 2 minutes on my laptop. Now it runs in about 15 seconds, costs roughly 1 cent per run, and leaves my laptop completely quiet.

To run it, I type:

```bash
make verify
```

There is no `git push` and no CI queue. It runs against my current working tree, uncommitted changes included.

What surprised me most about these two days was where the time actually went. I started out provisioning 32 CPU cores in the cloud and snapshotting live Docker containers, and by the end I was shaving three seconds off the run by changing the scope of a Python mock.

## Why I Built This in the First Place

Working with AI coding agents has changed what "fast enough" feels like for a test suite.

When I wrote all the code myself, waiting 2 minutes for a full run a couple of times an hour was completely fine. With coding agents, I already tell them to run small, focused test subsets while they iterate. Even so, before wrapping up or committing, they still run the full verification suite.

Two minutes sounds harmless on paper, until it stacks on top of the time the agent already spent thinking, reading files, and making edits. That extra two-minute pause at the end of every task was enough to break my concentration. I would switch tabs, check messages, lose track of the diff, and spend extra effort getting back into context.

Running everything locally added a few more annoyances:

- Docker containers constantly starting and stopping.
- Multiple agents competing for CPU and memory on the same laptop.
- Loud fans while agents sat waiting on pytest.
- Long blocks of passing test output eating into agent context windows.

Pushing to a branch to trigger remote CI felt too heavy for an inner loop. I wanted something that felt like a local command, had enough remote compute to finish before my attention wandered, and required very little maintenance.

## Starting Simple: 32 Cores in One Python Script

[Render Sandboxes](https://render.com/docs/sandboxes) gave me the building blocks I needed: on-demand VMs with configurable CPU and memory, a Python SDK, hard execution timeouts, and runtime snapshots.

Rather than setting up a separate CI service, I wrote a single ~800-line [`uv`](https://docs.astral.sh/uv/) script. Formatting and linting stay local, and the test suites fan out across four `8c-16g` sandboxes:

```mermaid
flowchart TD
    cmd["make verify"] --> local["Format + Lint (local)"]
    local --> unit["Unit<br/>8 cores · 6 workers"]
    local --> mod["Modules<br/>8 cores · 4 workers"]
    local --> api["API<br/>8 cores · 4 workers"]
    local --> e2e["Browser<br/>8 cores · 4 workers"]
    unit --> done["Collect results & tear down"]
    mod --> done
    api --> done
    e2e --> done
```

That gives me 32 CPU cores, 64 GB of RAM, and 18 concurrent pytest workers on demand, terminated as soon as the run finishes.

The first working warm run looked like this:

```text
Integration API        10.1s
Integration modules    16.6s
Browser                18.5s
Unit                   18.5s
----------------------------
Total                  21.6s
```

Going from 2 minutes on my laptop to 21.6 seconds was already a big relief.

I benchmarked a handful of machine sizes and worker counts (4 vs. 8 cores, 2 to 8 browser workers, 4 to 12 unit workers, and 4 vs. 6 integration workers). As usual, doubling workers did not halve the runtime. Every extra Python worker pays its own startup, import, plugin loading, and test collection overhead. Six workers for unit tests and four for each integration suite worked best.

From there, I wanted to see where the remaining 21.6 seconds were going.

## Snapshotting Running Containers

My integration tests talk to real dependencies through [Testcontainers](https://testcontainers.com/): PostgreSQL, Valkey, RustFS, and Chromium. Even with cached Docker images, creating containers, waiting for readiness checks, and applying database schemas on every run takes several seconds.

Because Render supports runtime snapshots (which capture memory and running processes along with disk state), I tried starting the infrastructure once and snapshotting it while it was already running.

I added services one by one:

- **PostgreSQL:** Start one container, apply `schema.sql` once to `worker_0`, and clone it with `createdb -T` into `worker_1`, `worker_2`, and `worker_3` before any tests connect.
- **Valkey:** One running container, using logical databases 0 through 3 to isolate the four workers.
- **RustFS:** One running container, with separate bucket prefixes per worker (`worker-0` through `worker-3`, 12 buckets total).
- **Chromium:** Installed with its system dependencies.

```mermaid
flowchart TD
    snap["Integration runtime<br/>snapshot (already running)"]
    snap --> pg["PostgreSQL<br/>worker_0..worker_3<br/>(schema pre-applied)"]
    snap --> vk["Valkey<br/>DB 0..3"]
    snap --> s3["RustFS<br/>4 worker prefixes<br/>(12 buckets)"]
    snap --> cr["Chromium<br/>installed with OS deps"]
```

Every new integration sandbox boots with live dependencies ready for connections right away. The local Testcontainers workflow still works as before: if the pre-provisioned URLs are absent from the environment, the tests start their own containers normally.

Together with concurrency tuning and splitting a 1,451-line Playwright test file into five smaller modules, warm runs dropped from 21.6s to around 19s (with Integration API falling from 10.1s to ~6.5s).

## Cutting a 768 KiB Upload Down to 3 KiB

With container startup out of the way, transferring source code across the Atlantic started to matter.

My compressed source archive was roughly 768 KiB. Uploading it to four sandboxes meant sending about 3 MiB over a high-latency link on every run.

I tested two ideas before landing on the final one:

- Uploading once to Backblaze B2 (with an ephemeral symmetric key and short-lived signed URLs) so the four sandboxes could download in parallel. It worked, but added an external service and extra moving parts.
- Keeping a reusable base archive on Render's shared filesystem. That worked too, until I realized the snapshots could carry the base archive themselves.

In the end, I stored a compressed copy of `HEAD`'s source archive directly inside each snapshot (`/tmp/base.tar.zst`) and cached the matching copy on my laptop keyed by snapshot ID.

On each run, I tar the working tree with a fixed timestamp (`--mtime=2000-01-01T00:00:00Z` so unchanged tar headers stay identical), then compress it using Python's built-in [`compression.zstd`](https://docs.python.org/3/library/compression.zstd.html) module with the cached base archive as a raw dictionary (`zstd.ZstdDict(base, is_raw=True)`):

```mermaid
flowchart TD
    base["Cached base archive"] --> delta["Zstd dictionary delta"]
    tree["Current working tree<br/>(fixed mtime)"] --> delta
    delta --> check{"Under 96 KiB?"}
    check -->|Yes| env["VERIFY_DELTA env var"]
    check -->|No| upload["Fallback: full upload"]
    env --> verify["Decompress + SHA-256<br/>verify in sandbox"]
    upload --> verify
```

If the base64-encoded delta is under 96 KiB (safely below Linux's 128 KiB per-environment-variable limit), I skip file uploads completely and pass the delta in the sandbox environment at creation time. Inside the VM, the script reconstructs the tar and checks its SHA-256 digest.

In a representative run:

| Payload per sandbox | Size |
|---|---:|
| Full compressed archive | 768 KiB |
| Zstd dictionary delta | 3,084 bytes |
| Reduction | ~99.6% |

If uncommitted changes push the delta past 96 KiB, the script checks whether refreshing the snapshot's base from a newer `HEAD` fixes it. If the local diff itself is huge, it falls back to a full upload. No extra storage service is needed.

Around the same time, I removed the sequential bottleneck on the laptop. Formatting is the only local step that can modify files. Once it finishes, local linting, creating the source archive, listing cached snapshots, and computing the Zstd delta all run in parallel:

```mermaid
flowchart LR
    fmt["Format"] --> lint["Lint"]
    fmt --> tar["Archive working tree"]
    fmt --> snap["List Render snapshots"]
    tar --> delta["Compute zstd delta"]
    snap --> delta
    lint --> start["Start sandboxes"]
    delta --> start
```

By the time `make lint` finishes (~1.2s), the remote payload is usually ready to go. Total time dropped to ~17.1s, with sandbox boot and source transfer taking 0.87 seconds.

## Why Two Machines Only Saved 13%

At 17.1s, the unit suite (14.8s) was the slowest part of the run.

My rough math looked promising: about 2 seconds of sandbox overhead and 12 seconds of running tests. Splitting the unit suite across two `8c-16g` machines (12 workers instead of 6) seemed like it should bring that down to around 8 seconds.

When I benchmarked it, the numbers told a different story:

| Configuration | Median unit suite |
|---|---:|
| 1 machine × 6 workers | 14.19s |
| 2 machines × 6 workers | 12.32s |

Doubling the machines gave only a 13% improvement.

Instrumenting pytest's phases explained why:

| Phase (earlier profile) | Duration |
|---|---:|
| Python + pytest startup | ~1.3s |
| Test collection | ~4.3s |
| Test execution | ~6.0s |
| Finalization | ~1.6s |

Adding more workers did nothing to reduce Python startup and test collection. Every worker was importing the codebase and collecting all 1,585 unit tests only to run a slice of them. Throwing more cloud cores at duplicated Python work ran straight into [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law).

(And yes, I will rewrite this slow Python in Rust one day. When I know what to rewrite.)

## Cutting Duplicated Python Work

### Precompiled bytecode with checked hashes

During snapshot preparation, I added a `compileall` pass and a `pytest --collect-only` run against the base tree, copying the generated `.pyc` files into the snapshot.

One detail mattered here: because the Zstd delta trick normalizes tar timestamps to `2000-01-01`, standard mtime-based `.pyc` invalidation could serve stale bytecode for edited files. Compiling with [`--invalidation-mode checked-hash`](https://docs.python.org/3/library/compileall.html#cmdoption-compileall-invalidation-mode) avoids that, since Python validates bytecode against the source file's content hash instead of its timestamp.

### Sharding unit files before collection

Originally, all six unit workers collected all 1,585 tests and sliced `items[index::workers]`. Instead, I split the 102 unit test files deterministically across the six workers before starting pytest, and asserted at the end that the merged worker inventories contained all 1,585 unique test IDs with no duplicates or missing tests:

```text
Before: 6 workers × collect all 102 files -> run ~1/6 of tests each
After:  6 workers × collect 17 files      -> run all tests in those files
```

The paired benchmark gave an unexpected result:

| Metric | Before | File-level sharding |
|---|---:|---:|
| Median worker collection | 2.63s | 1.97s |
| Total worker CPU time | 58.82 CPU-s | 48.66 CPU-s (-17%) |
| Mean suite wall time | 12.22s | 12.76s (+0.54s) |

CPU usage dropped by 17%, while wall-clock time got half a second worse.

Looking at why made sense quickly. When tests were distributed round-robin across workers, slow files were averaged across all six cores. Once each file stayed on a single worker, one slow file pinned its worker and set the pace for the whole suite.

## 29 Tests Spending 6 Seconds Creating Mocks

Per-worker timings pointed straight to one outlier: `test_sessions.py`, a file with 29 unit tests, was taking 5.5 to 6.3 seconds by itself. Less than 2% of the unit tests were taking up most of a worker's runtime.

The session logic itself is simple and fast. The slow part was a helper called in every test:

```python
create_autospec(Valkey, instance=True, spec_set=True)
```

[`create_autospec`](https://docs.python.org/3/library/unittest.mock.html#unittest.mock.create_autospec) inspects the target class and its method signatures to build a strict mock. I wanted to keep those contract checks rather than swapping in loose `MagicMock` objects, so instead of rebuilding the autospec in every test, I built it once per module and reset it before each test:

```python
@pytest.fixture(scope="module")
def _shared_client():
    return create_autospec(Valkey, instance=True, spec_set=True)


@pytest.fixture
def client(_shared_client):
    _shared_client.reset_mock(return_value=True, side_effect=True)

    return _shared_client
```

There are two small caveats with this pattern:

1. `reset_mock()` clears call history, return values, and side effects, but leaves directly assigned attributes in place. Those still need to be restored explicitly (or kept on fresh function-scoped fixtures).
2. If a shared mock is returned by an async context manager mock (like an `asyncpg` connection pool), passing an explicit `name=` (for example `create_autospec(asyncpg.Connection, instance=True, spec_set=True, name="connection")`) keeps the parent mock from adopting it as a child attribute.

I applied the same pattern to the other heavy collaborators (`asyncpg.Connection`, AI `Agent` instances, Auth0 clients, and ETL dependencies) and added a short note in `tests/AGENTS.md` so future agent-written tests follow it too.

The unit suite dropped sharply:

| Stage | Median unit suite |
|---|---:|
| File-level sharding | 12.39s |
| Reusable Valkey mocks | ~10.9s |
| Reusable mocks across ETL & auth | 9.14s |

At 9.1 seconds, the unit suite was no longer the bottleneck; Playwright browser tests (11.9s) took over that spot.

I do realize the irony here. None of this mock optimization needed remote workers, runtime snapshots, or Zstd dictionaries. I could have fixed these tests locally without touching a single cloud VM, and there are almost certainly more plain old test optimizations still sitting in the codebase. Building a small distributed CI runner just happened to be the roundabout way I finally profiled my own tests.

## Keeping Output Usable for Agents

When coding agents run `make verify` repeatedly, verbose console output wastes context. A small [`pytest_report_teststatus`](https://docs.pytest.org/en/stable/reference/reference.html#pytest.hookspec.pytest_report_teststatus) hook suppresses passing dots so a green run stays compact:

```text
Local checks
  PASS  Format                 0.1s
  PASS  Lint                   1.2s

Render  ·  4 × 8c-16g  ·  6 unit workers  ·  4 per integration suite
  Source      58510ca35014
  Snapshots   unit cached (3084 B delta)  ·  integration cached (3084 B delta)

  PASS  Integration API        3.9s    108 passed
  PASS  Unit                   9.1s   1585 passed
  PASS  Integration modules    9.5s    151 passed  ·  1 skipped
  PASS  Browser (E2E)         12.3s     21 passed

verify PASS  ·  1865 passed  ·  0 failed  ·  1 skipped  ·  15.1s
```

Detailed logs live in a local cache directory: a `summary.json`, per-suite logs, a short `failures.txt`, and Playwright screenshots and traces when a browser test fails. The runner separates test failures (`FAIL`) from infrastructure errors (`ERROR`), checks that the working tree did not change mid-run before recording a `pre-commit` verification stamp, and enforces hard timeouts on every sandbox.

One neat Python 3.15 detail: because the local coordinator, remote suite runner, and pytest worker all live in one script, [PEP 810](https://peps.python.org/pep-0810/) `lazy import` statements at the top let each mode load only the dependencies it needs.

## Results, Cost, and What I Skipped

Here are the latest three consecutive warm runs from my local verification cache (all 1,865 passed, 0 failed, 1 skipped):

| Suite | Run 1 | Run 2 | Run 3 | Median | Early remote CI | Improvement |
|---|---:|---:|---:|---:|---:|---:|
| Integration API | 3.89s | 4.09s | 3.87s | 3.89s | 10.1s | -61% |
| Unit | 8.77s | 9.27s | 9.14s | 9.14s | 18.5s | -51% |
| Integration modules | 9.48s | 9.85s | 9.54s | 9.54s | 16.6s | -43% |
| Browser (E2E) | 11.55s | 11.89s | 12.30s | 11.89s | 18.5s | -36% |
| **Total wall time** | **14.15s** | **14.47s** | **15.09s** | **14.47s** | **21.6s** | **-33%** |

```text
Local (laptop)        ~120s  (8× slower, loud fans)
Early remote CI        21.6s  ██████████████████████
Warm infrastructure    19.0s  ███████████████████
Zstd source deltas     17.1s  █████████████████
Bytecode + sharding    14.8s  ███████████████
Reusable autospecs     14.5s  ██████████████▌
```

The ~14.5s number is for everyday warm runs with cached snapshots. When lockfiles, `schema.sql`, or setup scripts change, a cold snapshot rebuild takes around 90 to 105 seconds.

For cost, earlier Linux cgroup CPU measurements inside the sandboxes put active compute at roughly $0.01 per full run (about $1 for 100 runs, excluding snapshot builds and storage). With the lower CPU usage from file sharding and reusable mocks, it is likely a bit cheaper now, though I still want to re-measure billing on the current setup before quoting an exact figure.

### What I intentionally left out

I skipped a few options to keep the setup small and close to how Python runs in production:

- External B2 storage and Render shared filesystems (snapshots already carried the base archive).
- Two machines for unit tests, 12 unit workers, or 6 integration workers (diminishing returns for the extra compute).
- Pre-forking after pytest collection, subinterpreters, or custom GC/threading tweaks (too far from production runtime behavior).
- A historical test-duration scheduler (fixing the slow mocks removed the imbalance without adding state to maintain).

## Takeaways

1. **Snapshot live services when you can.** Booting databases and applying schemas before taking the snapshot eliminated container startup during test runs.
2. **A previous archive makes a good compression dictionary.** Zstd dictionaries with fixed tar timestamps shrank a 768 KiB upload to a 3 KiB environment variable.
3. **Track CPU time and wall time separately.** Looking only at wall time would have made me revert file-level sharding. Seeing CPU drop 17% while wall time rose 0.5s pointed straight to the straggler file.
4. **Profile your tests before buying 32 cores.** Running `create_autospec` on large client classes in every test can cost far more than the code under test, and you do not need cloud infrastructure to fix it.
5. **Follow the current bottleneck.** Cloud VMs, container startup, transatlantic uploads, pytest collection, and Python mocks each took a turn at the top of the profile. Fixing one just made the next one visible.
