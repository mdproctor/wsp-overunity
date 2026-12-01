## D1: Debounce model — write-on-completion with deferred progress signaling

**Choice:** Client-side debounce in `run-with-progress.sh`. Defer the `in_progress` write via a background sleep. If the phase completes before the debounce window, cancel the background sender and send only the final status with the start timestamp.
**Alternatives:**
- Server-side coalescing in Worker — Worker can't coordinate independent requests without Durable Objects (not on free tier)
- Debounce in `update-progress.sh` — requires cross-process coordination (PID files) since in_progress and success are separate process invocations
- Eliminate in_progress entirely — loses real-time progress for slow phases
**Rationale:** `run-with-progress.sh` is the only layer that knows both the start time and the completion time in the same process. The debounce is a timing decision between those two events. No cross-process coordination needed.
**Trade-offs:** Background process management in shell. Mitigated by trap cleanup.
**Sources:** `scripts/run-with-progress.sh:165-166` (current synchronous in_progress call), `scripts/backends/dashboard/cloudflare/worker/src/index.js:129-172` (Worker phase-file handler)
**Exploration:** deep-analysis
**Status:** captured

## D2: Debounce threshold — 3 seconds, layered config

**Choice:** 3-second default, layered as hardcoded → environment variable → overunity.yaml config.
**Alternatives:**
- 5 seconds — matches CHECKPOINT_INTERVAL but hides borderline phases
- 10 seconds — saves more writes but loses real-time for medium-speed phases
- Hardcoded only — YAGNI but inconsistent with existing config patterns
**Rationale:** 3s filters phases that complete faster than human reaction time. Layered config follows overunity's existing pattern: `OVERUNITY_PHASE_DEBOUNCE` env var with `:-3` default, populated from `dashboard.debounce` in overunity.yaml via read-config.py.
**Trade-offs:** 3s is conservative — some fast phases in the 3-5s range still get in_progress writes. Consumers can tune via config.
**Sources:** `scripts/read-config.py` (config→env var pattern), issue #73 (trade-off: fast phases never show in_progress)
**Exploration:** quick
**Depends on:** D1 (threshold only matters if debounce is client-side)
**Status:** captured

## D3: started_at passthrough — extra positional argument

**Choice:** `update-progress.sh` accepts an optional 5th positional arg (`started_at`). When provided, uses it directly as the `started` timestamp instead of reading the existing phase file (eliminating a GET HTTP call).
**Alternatives:**
- Environment variable (`OVERUNITY_PHASE_STARTED`) — invisible coupling between scripts
- Always-required arg — changes API for all callers, requires updating dry-run and cleanup paths
**Rationale:** Positional arg is consistent with the existing 4-arg signature (`mode name status logfile`). The 5th arg is optional — callers that don't pass it get the existing read-back behavior. No env coupling.
**Trade-offs:** 5th positional arg makes the call site slightly wider. Acceptable for a function called in exactly 2 places.
**Sources:** `scripts/update-progress.sh:162-163` (current read-back GET for started timestamp)
**Exploration:** quick
**Depends on:** D1 (started_at is only needed because the in_progress write may be skipped)
**Status:** captured

## D4: Eliminate read-back GET unconditionally when started_at provided

**Choice:** When `started_at` is passed, skip the `dashboard_read_phase` GET call entirely. The read-back only retrieves the `started` field — redundant when the caller provides it.
**Alternatives:**
- Skip GET only when debounced — conservative, preserves read-back for slow phases as a safety net
**Rationale:** The GET for the phase-file handler reads existing data only to get `started`. No other field is preserved from the read. When started_at is provided, the GET returns no useful data. Saving 1 HTTP call per phase unconditionally (36 calls per casehub-all build).
**Trade-offs:** If a future phase-file field is set during in_progress and needed during success, this would miss it. Currently no such field exists.
**Sources:** `scripts/update-progress.sh:163-169` (read-back only uses `existing.get('started', ...)`)
**Exploration:** quick
**Depends on:** D3 (this is an optimization enabled by the started_at passthrough)
**Status:** captured
