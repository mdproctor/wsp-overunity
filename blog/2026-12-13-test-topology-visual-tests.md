---
title: "Isolating Visual Tests: How a Single Constant Fixed a Production KV Contamination Risk"
date: 2026-12-13
entry_type: diary
subtype: fix
projects:
  - mdproctor/overunity
tags:
  - testing
  - cloudflare-workers
  - playwright
  - casehub
  - dashboard
---

The casehub-ci-dashboard visual regression tests have been doing something quietly wrong since they were written: every time `WRITE_TOKEN=... node test-dashboard-visual.mjs` runs, it injects fake build data (`run_id=99990001` through `99990004`) into the **production** `casehub-all` KV namespace. The data sits there until the next real CI build overwrites it.

This meant visual tests could never be part of the `predeploy` gate — running them before every `npm run deploy` would corrupt the live dashboard before the new worker version was even deployed. So they stayed manual, ad-hoc, and unenforced.

## The Fix

The worker's routing already supports arbitrary topology names via `/t/{topo}/*`. A second topology `casehub-all-test` costs nothing — it's just a different KV key prefix. No worker changes needed.

Three changes:

**1. `test-dashboard-visual.mjs`** — changed `TOPOLOGY` from `casehub-all` to `casehub-all-test`. Added `TEST_WORKER_URL = \`${WORKER_URL}/t/${TOPOLOGY}\`` and updated `loadPage` to pass `?worker=${encodeURIComponent(TEST_WORKER_URL)}` in the URL. The local HTTP server ignores query params (strips `?` before the file lookup), so the param reaches only the Playwright browser — exactly where it's needed.

**2. `index.html`** — the dashboard had a hardcoded `WORKER_URL` constant. One line change:

```js
// Before
const WORKER_URL = 'https://casehub-ci-dashboard.casehub.workers.dev/t/casehub-all';

// After
const WORKER_URL = new URLSearchParams(location.search).get('worker')
  || 'https://casehub-ci-dashboard.casehub.workers.dev/t/casehub-all';
```

The `?worker=` param is URL-encoded by the test and auto-decoded by `URLSearchParams.get()`. Nothing changes for production users who load the dashboard without the param.

**3. `package.json`** — visual tests added to `predeploy`:

```json
"predeploy": "node test-worker.mjs && node test-worker-integration.mjs && node test-dashboard-visual.mjs"
```

`npm run deploy` now runs all three test suites before the worker goes live. If `WRITE_TOKEN` is not set, the visual test fails immediately — intentional, since deploying without the ability to verify the dashboard is risky anyway.

## Before and After

![Test isolation diagram — before and after #122](images/test-topology-isolation.svg)

## Why It Matters

Visual tests catch a class of regression the static and integration tests can't — rendering bugs. The session that added them was motivated by a real incident: manually reconstructed build data had all phases showing green even though the build concluded as failure. That state passed every static assertion but failed visually.

Keeping these tests manual was always a compromise. Now they're not.

The `casehub-all-test` topology is a permanent fixture in the KV namespace. Test runs write to it, cleanup concludes it, and nothing ever touches `casehub-all` during test execution. The production dashboard is unaffected regardless of how many times the tests run.
