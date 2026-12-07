## D1: Compute layer — server-side Worker routes

**Choice:** New `/storage/dora-metrics` endpoint on the Turso Worker. SQL computes aggregations server-side. Dashboard fetches pre-computed results.
**Alternatives:**
- Client-side only — dashboard JS computes from raw build history. Simpler but duplicates logic for CLI/other consumers.
- Both — Worker route + client fallback for `none` backend. Over-engineered for v1.
**Rationale:** Consistent with health-score and heal-stats patterns. Single source of truth for metric computation. Reusable by CLI tooling (#30).
**Trade-offs:** Requires Worker deployment for any metric change.
**Sources:** Turso Worker (scripts/backends/turso/worker/src/index.js), storage INTERFACE.md
**Exploration:** quick
**Status:** captured

## D2: Lead time definition — build duration

**Choice:** Lead time = `finished - started` (build duration). Use existing columns, no payload changes.
**Alternatives:**
- Add `commit_timestamp` to flush payload — true commit-to-green but requires schema migration, payload changes, and assemble-storage-payload.py changes.
- Use GitHub push event timestamp — available in `GITHUB_EVENT` context but requires payload extension.
**Rationale:** Pragmatic for DORA-lite. Measures "how long does a build take" which is the actionable metric. True commit-to-green can be added later if needed.
**Trade-offs:** Doesn't capture queue delays or time between commit and workflow trigger.
**Sources:** Storage flush payload schema (INTERFACE.md lines 25-78), builds table schema
**Exploration:** quick
**Status:** captured

## D3: Time windows — 7d and 30d with comparison

**Choice:** Return current-window and previous-window metrics for both 7-day and 30-day periods. Dashboard shows delta arrows.
**Alternatives:**
- Configurable `window_days` param — more flexible but adds API complexity for v1.
- Fixed daily/weekly/monthly aggregation levels — heavier SQL, more complex surface.
**Rationale:** Matches health-score's double-window fetch pattern. Covers the issue's "this week vs last week" requirement exactly.
**Trade-offs:** Less flexible than arbitrary windows. Can be extended later.
**Sources:** Health score endpoint (index.js lines 251-364) uses double-window pattern
**Exploration:** quick
**Status:** captured

## D4: Failure rate — simple failed/non-cancelled ratio

**Choice:** Failure rate = `count(conclusion=failure) / count(conclusion != cancelled)`. Healed builds are already `conclusion=success` so they're naturally excluded from failures.
**Alternatives:**
- Separate infra vs code failure rates — more informative but more complex, overlaps with heal-stats panel.
- Exclude healed from denominator — gives "code quality" rate but loses infrastructure visibility.
**Rationale:** The existing data model already handles the "excluding infra_healed" requirement — healed builds succeed. No special logic needed.
**Trade-offs:** Doesn't distinguish infrastructure failures from code failures (heal-stats panel already does this).
**Sources:** Issue #12 failure taxonomy, heal_events table structure
**Exploration:** quick
**Status:** captured

## D5: MTTR — sequential red→green pairing

**Choice:** Walk builds chronologically. For each failure, find the next success. MTTR = avg(green.finished - red.started) across all failure→recovery pairs.
**Alternatives:**
- Average failed build duration — simpler but not really MTTR, doesn't account for consecutive failures.
- Wall-clock gap (next_green.started - red.started) — measures reaction time, not recovery completion.
**Rationale:** This is the real DORA definition. SQLite window functions (LEAD/LAG) handle the sequential pairing cleanly.
**Trade-offs:** More complex SQL. Edge cases: consecutive failures (only the first red in a streak matters), no recovery yet (open incident — exclude from average).
**Sources:** DORA metric definitions
**Exploration:** quick
**Status:** captured

## D6: Dashboard placement — new card after health score

**Choice:** A single "DORA Metrics" card between health score and healing effectiveness. Four stat tiles (frequency, lead time, failure rate, MTTR) each with current value, Δ arrow vs previous period, and a small sparkline.
**Alternatives:**
- Inline in existing stats row — saves space but already dense.
- Separate tab/view — clean but requires tab navigation that doesn't exist.
**Rationale:** Same visual language as health score card. Dedicated panel gives the metrics prominence without cluttering existing views.
**Trade-offs:** Adds vertical space to the dashboard. Cards can be collapsed if needed.
**Sources:** Dashboard HTML (index.html), health score panel pattern
**Exploration:** quick
**Status:** captured

## D7: Storage interface — add new function

**Choice:** Add `storage_query_dora_metrics(window_days)` to INTERFACE.md, implement in turso/backend.sh and none/backend.sh.
**Alternatives:**
- Worker-only route — simpler but breaks the pattern that all storage queries go through the backend interface.
**Rationale:** Consistent with existing pattern. CLI (#30) and other consumers can call it via the shell function.
**Trade-offs:** Every new backend must implement this function.
**Sources:** INTERFACE.md, turso/backend.sh, none/backend.sh
**Exploration:** quick
**Status:** captured
