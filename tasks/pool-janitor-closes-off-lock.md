# The pool janitor closes browsers while holding the pool lock

**Status:** open, not started. Opened 2026-12-09 by the lead session, from a pre-sweep review: three
research agents and a clean-context second opinion, all read-only.
**Size:** S. Four call sites in our most-modified upstream file, `deploy/docker/crawler_pool.py`.
**When:** before MAS's next full sweep, riding on the Chrome refresh rebuild 1–3 days before it.
No deploy of its own: one variable per deploy, and Chrome moves weekly anyway.
**Contract:** nothing MAS receives changes. Announce it with the rebuild.

## The concern

`janitor()` takes `LOCK` and then awaits `crawler.close()` with **no timeout**. It does this in four
places: the idle cold close (`async with LOCK:` in `janitor`, ~`:703`→`:713`), the idle hot close
(~`:734`), `_force_close_stuck` → `_log_and_close` (~`:635`) and `_close_unused_permanent` (~`:818`).
Line numbers drift, so find them by name.

`get_crawler` takes the same `LOCK` (~`:303`). In `api.py` it runs after the render gate admits the
request (~`:957`→`:994`) but **before the wall-clock fence starts** (~`:1056`). `release_crawler`
(~`:554`) also needs `LOCK`, and it runs in the `finally` (~`:1387`) *before* the gate slot is
released (~`:1390`).

So a single `close()` that never returns wedges the replica:
- the ≤2 requests holding render slots hang until the ingress gives up at 240 s and returns a 504,
  which MAS's client never retries; two 504s in a row pivot that host to static
  (FINDINGS §Failure taxonomy, "What MAS's client does with each status");
- every later request queues, waits 15 s and gets a 429. MAS retries that, perhaps onto a healthy
  replica;
- **nothing restarts the replica.** Readiness is `/health` (`server.py` ~`:986`, takes no lock), and
  liveness is TCP. Checked against the live app on 2026-12-09 by the reviewer.

`_close_detached` (~`:206`) exists precisely to avoid this. Its docstring calls an inline close
under the lock a total-pool deadlock. It closes off-lock with `EVICT_CLOSE_TIMEOUT_S`. Evictions
already use it; the janitor's four sites predate it, or (the idle closes) are upstream's.

## How big is it (size before you build)

- **Frequency is unknown, and probably low.** On `-se` from 2026-11-15 to 12-09, Log Analytics
  shows 45 idle janitor closes and 12 permanent-browser closes, all under the lock, with no hang.
  It also shows 63 off-lock evictions, with 0 `did not close within`, 0 `FORCE-CLOSING` and 0
  at-capacity/overflow lines. August ran the same under-lock closes over 186,178 requests, and
  MAS's 504-to-static pivot never fired (`tasks/done/post-sweep-closure-2026-08-17.md` §4).
- **Why fix it anyway:** a wedge costs a whole replica silently until scale-in. The fix reuses a
  function we already have. A sweep is ~270,000 requests, ~40× what this image has served.
- **What would make this not worth doing:** finding that Playwright's `browser.close()` for a
  launched browser is already bounded (it kills the process after a timeout). Check that first, in
  Playwright 1.62's Python and driver source. If it's bounded and short, close this task with the
  evidence.

## The fix (keep it this small)

At each of the four sites: take the browser out of the pool structures under the lock, exactly as
today, then hand it to `_close_detached(crawler, key, reason)` instead of awaiting `close()`. That
is a few lines per site. Keep the logging and monitor events.

**Not in this task, deliberately** (the reviewer talked us out of it, and was right):
- **Don't delete `_force_close_stuck` or the overflow-browser / `MAX_PAGES` branches in
  `get_crawler` now.** Both are ours (blame `ed5ead5f`, `dc9ca0bd`) and absent upstream. Both
  logged 0 times in 30 days, and RenderGate (2 renders per replica) makes overflow unreachable. The
  upstream sync after the sweep deletes them for free by taking upstream's side. Deleting them now
  touches the admission path with nothing measured to gain.
- `_force_close_stuck` stamps busy-since only on the 0→1 transition, so a browser kept busy by
  overlapping requests for >600 s would be closed mid-render. Real, but it never fired. It goes
  away with the sync.

## How to verify

- A pure test with a fake crawler whose `close()` never returns: the janitor tick completes,
  `get_crawler` for another key proceeds, and the detached close times out and logs. Model it on the
  existing eviction tests in `test-aitosoft/test_crawler_pool.py`. **Make the test red on today's
  code first**, so it isn't vacuous.
- The full offline suites, then the suite inside the built image (TESTING.md "Inside a built
  image") on the digest you'll ship.
- Production: `did not close within` lines count wedges that would have hung us. Add a check to the
  sweep's daily readout: **a replica that logs `RenderGate REJECT` and no `📊 Pool:` line for over
  2 minutes is wedged.** The Pool line is logged inside the lock every 10–60 s. That check costs no
  code and covers anything this task misses.

## Upstream

Upstream `develop` (`4271a7b`, 2026-11-30) still closes idle browsers under `LOCK` (~`:264`,
`:285`). Once this has run through a sweep, the idle-close half is a small upstream PR. That's the
coordinator's call (CLAUDE.md principle 5).

## What I'm least sure of

1. Whether `browser.close()` can hang at all for a launched browser, or Playwright kills the
   process. If it can't, this is a no-op hardening, and the cheaper answer is to close the task.
2. Whether the ingress's 240 s is the operative bound, or MAS's own client timeout fires first.
   The cost of a wedge is the same either way.
