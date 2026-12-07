## D1: Degradation detection timing

**Choice:** Query heal-stats during the build finalize flow (per-build, in update-progress.sh)
**Alternatives:**
- Reuse build-time warning results from run-with-progress.sh — avoids duplicate query but couples to build-time-warnings config being enabled
**Rationale:** Degradation events should fire regardless of whether build-time-warnings is opt-in. Per-build finalize gives a holistic view. Decoupled from per-attempt logic.
**Trade-offs:** Extra heal-stats query per build during finalize. Bounded by curl timeout (3s connect, 10s max).
**Sources:** update-progress.sh:355-421 (finalize flow), run-with-progress.sh:509-523 (build-time warnings)
**Exploration:** quick
**Status:** captured

## D2: Cloudflare-KV event emission path

**Choice:** Worker detects degradation internally during finalize KV write (queries heal-stats from within the Worker)
**Alternatives:**
- Shell passes degradation data in finalize payload — avoids logic duplication but adds payload coupling
- Skip cloudflare-kv for now — defers the hardest backend
**Rationale:** Consistent with how cloudflare-kv embeds other events (server-side, not shell). Single source of truth for threshold logic (Worker already has ESCALATION_SUGGESTIONS and warning computation). No new payload contract needed.
**Trade-offs:** Threshold logic runs in two places (shell curl + Worker internal) but both use the same heal-stats endpoint contract
**Sources:** events/cloudflare-kv/backend.sh (no-op events_emit), turso/worker/src/index.js (heal-stats handler)
**Exploration:** quick
**Status:** captured

## D3: Event granularity

**Choice:** One heal.degradation event per degraded error_class
**Alternatives:**
- One aggregate event with an array of all degraded classes — fewer events but harder to filter in webhook subscriptions
**Rationale:** Easier for webhook subscribers to filter by class. Consistent with phase events (one per phase, not one aggregate). Each event self-contained.
**Trade-offs:** More events when multiple classes are degraded (bounded by number of healing classes, ~12 max)
**Sources:** docs/events.md event type patterns, events/INTERFACE.md
**Exploration:** quick
**Status:** captured
