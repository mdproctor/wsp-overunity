## D1: Extend existing /storage/flaky-tests endpoint

**Choice:** Add score, history, quarantine fields to the existing `/storage/flaky-tests` endpoint. No new endpoint.
**Alternatives:**
- New `/storage/flaky-tracker` endpoint — more surface area, no real benefit for pre-release.
- Extend + keep old shape — over-engineered compatibility for a pre-release project.
**Rationale:** One endpoint, one contract. No external consumers yet — breaking change is fine. Dashboard flaky chart already uses `storage_query_flaky_tests()`.
**Trade-offs:** Existing chart code may need minor updates if response shape changes.
**Sources:** Turso Worker (index.js:159-169), storage INTERFACE.md
**Exploration:** quick
**Status:** captured

## D2: Compute flakiness score at request time

**Choice:** Query `test_results` joined with `builds` to get per-test status across recent builds. Compute flips/appearances in Worker JS. No schema changes.
**Alternatives:**
- Materialize in `flaky_tests` table — faster reads but complex flush logic and drift risk on replays.
- Client-side computation — shifts complexity to frontend, larger payloads.
**Rationale:** `test_results` is indexed on `test_name`. For 50 tests × ~50 builds = ~2500 rows — fast in SQLite. No schema migration needed.
**Trade-offs:** Slightly slower than materialized view. Acceptable for dashboard refresh rates.
**Sources:** test_results table (index.js:383), idx_test_results_name index (index.js:390)
**Exploration:** quick
**Status:** captured

## D3: Ranking by composite cost score

**Choice:** Rank by `flake_rate × appearances`. A test that flakes frequently in many builds ranks highest.
**Alternatives:**
- Pure flake rate — biased toward low-appearance tests (2 builds, 1 flake = 50% rate ranks first).
- Weighted by test duration — more informative but more complex, duration data may be sparse.
**Rationale:** Balances frequency and exposure without needing extra data. Simple to compute.
**Trade-offs:** Doesn't account for test duration or blast radius.
**Sources:** Issue #26 requirement: "ranked by engineering cost"
**Exploration:** quick
**Status:** captured

## D4: Dashboard placement — new card after DORA Metrics

**Choice:** New "Flaky Tests" card between DORA Metrics and Self-Healing panels. Sortable table with sparklines.
**Alternatives:**
- Replace existing flaky chart — loses per-build trend line.
- Tab within Trends card — adds tab UI complexity.
**Rationale:** Consistent with other dashboard cards. Keeps the existing flaky count trend chart in the Trends section.
**Trade-offs:** Adds vertical space. Card can be hidden when no data.
**Sources:** Dashboard HTML, existing card patterns
**Exploration:** quick
**Status:** captured

## D5: Binary sparkline (pass/flaky per build)

**Choice:** Each sparkline point is 0 (passed/absent) or 1 (flaky) across the last N builds. Rendered as small bars or dots on canvas.
**Alternatives:**
- Running flake rate — shows trends but obscures individual incidents.
- Three-state (pass/fail/flaky) — richer but hard to read at sparkline size.
**Rationale:** Compact, easy to read. Shows exactly when a test was flaky. The endpoint returns a small array per test.
**Trade-offs:** Loses distinction between "passed" and "not present in this build."
**Sources:** Heal sparkline pattern (dashboard index.html:1094-1121)
**Exploration:** quick
**Status:** captured
