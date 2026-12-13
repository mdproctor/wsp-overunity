---
title: "Chasing Silent Failures: How 'commit' Broke Turso and Why Service Bindings Matter"
date: 2026-12-13
entry_type: diary
subtype: debugging
projects:
  - mdproctor/overunity
tags:
  - turso
  - cloudflare-workers
  - debugging
  - tdd
  - casehub
---

The casehub.org/casehub-all dashboard has had Turso storage configured for weeks — the YAML has the right URL, the CI workflow has the flush step, the secrets are set. And yet, every time the CI ran, `GET /storage/dora-metrics` returned an empty object and the DORA, Health, and Flaky panels stayed hidden.

This is the story of two silent failures hiding behind success responses.

## The Setup

The overunity CI orchestrator supports a Turso storage backend. After each build, the Finalize job calls `storage_flush()` which POSTs the build payload to a Cloudflare Worker (`overunity-turso`), which then writes it to a Turso libSQL database. The dashboard reads DORA metrics, flaky test stats, and health scores from this database via `/storage/*` endpoints.

The dashboard at `casehub.org/casehub-all/` is served by another Cloudflare Worker (`casehub-ci-dashboard`), which acts as both the KV progress API and a proxy for storage reads.

Simple enough. Except none of it was working.

## Silent Failure 1: 'commit' is a SQLite Reserved Word

The first failure was hiding in the `overunity-turso` worker's `ensureTables()` function. The `builds` table schema has a column named `commit`:

```sql
CREATE TABLE IF NOT EXISTS builds (
  run_id INTEGER PRIMARY KEY,
  repo TEXT NOT NULL,
  commit TEXT NOT NULL,   -- ← the problem
  branch TEXT NOT NULL,
  ...
)
```

`commit` is a SQLite reserved word — it's the SQL `COMMIT` statement. When you use it unquoted as a column name, the CREATE TABLE statement fails. But here's the insidious part: **the libSQL HTTP pipeline API returns a 200 OK even when individual statements fail**. The response contains `{"type": "error"}` in the results array, but the caller wasn't checking individual result types — only the HTTP status code.

So `ensureTables()` ran, the `builds` table silently failed to create, `tablesCreated = true` was set anyway, and every subsequent flush call inserted into a table that didn't exist. Each flush returned `{"ok": true, "phases": N}` — the transaction committed successfully against a table that simply wasn't there.

We only discovered this by adding a temporary `/debug/count` endpoint to the worker that queried `sqlite_master` directly. The result: `builds` wasn't in the table list at all, but `phases`, `test_results`, `heal_events`, and `flaky_tests` were.

The fix: quote the column name as `"commit"` in every SQL statement that references it — CREATE TABLE, INSERT, and SELECT.

```sql
CREATE TABLE IF NOT EXISTS builds (
  run_id INTEGER PRIMARY KEY,
  repo TEXT NOT NULL,
  "commit" TEXT NOT NULL,   -- ← fixed
  ...
)
```

## Silent Failure 2: Same-Account Worker Fetch is Blocked

The second failure was in the dashboard worker. When the dashboard JS fetches `WORKER_URL/t/casehub-all/storage/dora-metrics`, the request hits `casehub-ci-dashboard`. That worker needs to forward the request to `overunity-turso` to get the actual data.

The original code used `fetch(tursoUrl)` — a direct HTTP call. This fails with Cloudflare error 1042 when both workers are on the same account. Cloudflare blocks direct cross-worker fetch calls within the same account as a security boundary.

The fix is a **Service Binding** — a Cloudflare mechanism for same-account worker-to-worker communication that bypasses the HTTP layer entirely:

```toml
# wrangler.toml
[[services]]
binding = "TURSO"
service = "overunity-turso"
```

```js
// Instead of fetch(tursoUrl)
const resp = await env.TURSO.fetch(`https://turso/${storagePath}${url.search}`);
```

The service binding routes the call through Cloudflare's internal network, no external HTTP hop needed.

## The Data Flow (Before and After)

![Turso data flow before and after the fix](images/turso-data-flow.svg)

## What Makes This Hard to Catch

Both failures share the same property: **they return success codes despite doing nothing**. The flush endpoint said `{"ok": true}`. The dashboard proxy returned `{}` with HTTP 200. The CI step concluded "success". Without introspecting the actual data (querying the database, checking the KV), there was no signal that anything was wrong.

This is exactly the type of failure that static analysis and unit tests miss. The tests verify code structure — that the right functions are called, that keys are correct, that auth is checked. But they can't verify that the actual database state matches expectations after a live write.

## Tests Added to Catch This in the Future

Three test layers now guard against regressions:

**Static analysis (`test-turso-worker.mjs`, 11 tests):** Checks that `"commit"` is always double-quoted in SQL, that `readCurrentState` reads from `prefix+'current'` not a hardcoded flat key, that the TURSO service binding is in `wrangler.toml`. These catch structural regressions before deploy.

**Integration (`test-worker-integration.mjs`, 11 tests):** Actually runs the worker against a mock KV and checks runtime behavior — that a finalize with empty KV returns 500 (guards against invalid JSON), that ownership check uses the topology key not the flat key, that phase writes get rejected with 409 on run_id mismatch.

**Data integrity:** A specific test catches the "fabricated data" state — a build that GitHub says failed but all phases show as success with no metadata. This documents the invariant: a real build that concluded as failure must have at least one failure phase with actual timing data.

## What's Still Pending

The visual regression tests (`test-dashboard-visual.mjs`) currently inject test data into the production `casehub-all` topology. Issue [#122](https://github.com/mdproctor/overunity/issues/122) covers creating a dedicated `casehub-all-test` topology so visual tests can be enforced as part of every deploy without touching live data.

The core lesson: when debugging silent failures, the evidence you need is usually two levels deeper than the response code. Check the actual data.
