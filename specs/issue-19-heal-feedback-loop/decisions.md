## D1: Evaluation and escalation architecture

**Choice:** Worker computes effectiveness, dashboard renders warnings. Escalation metadata persisted at flush time via assemble-storage-payload.py.
**Alternatives:**
- Dashboard-side evaluation — simpler but duplicates logic for build-time path
- Separate /heal-warnings endpoint — clean API but unnecessary when heal-stats already has the data
**Rationale:** Worker evaluates threshold so both dashboard and build-time consume the same logic. Transport gap (provider shell functions run in GitHub Actions, Worker on Cloudflare) solved by persisting escalation metadata at flush time.
**Trade-offs:** Escalation metadata is static until next flush — acceptable since it changes only when provider code changes
**Sources:** scripts/backends/storage/INTERFACE.md, scripts/backends/turso/worker/src/index.js, scripts/run-with-progress.sh
**Exploration:** quick
**Status:** revised (R1-01 transport gap)

## D2: Evaluation location — dashboard vs build-time

**Choice:** Dashboard always evaluates (zero build cost). Build-time is opt-in via config.
**Alternatives:**
- Dashboard only, no build-time option — smaller scope but loses real-time annotation
- Build-time always on — adds latency to every healed build
**Rationale:** If healing already fired the build is already slow; an extra storage query is noise. Making it configurable means zero cost for users who don't want it.
**Trade-offs:** Two code paths to maintain (dashboard JS + shell)
**Sources:** Issue #19 requirements
**Exploration:** quick
**Status:** captured

## D3: Escalation suggestion source

**Choice:** Derive from existing provider_healing_rules() description + provider_cache_paths() — no new provider function needed.
**Alternatives:**
- New provider_escalation_suggestions() function — adds interface surface for minimal benefit
- In overunity.yaml — flexible but noisy config
- Static mapping in dashboard JS — diverges from provider knowledge
**Rationale:** The escalation action is typically "clear the cache" with provider-specific paths. The healing rule's description field + cache path gives enough context for a human-actionable suggestion. assemble-storage-payload.py already has access to both.
**Trade-offs:** Less flexibility than a dedicated function — custom escalation text not supported. Acceptable for v1.
**Sources:** scripts/providers/INTERFACE.md, scripts/run-with-progress.sh universal_healing_rules()
**Exploration:** quick
**Status:** revised (R1-03 simpler derivation)

## D4: Threshold configuration

**Choice:** Two triggers: rate below threshold over window (default <70% over health.window days) OR N consecutive failures of same error class (default N=3). Both configurable.
**Alternatives:**
- Rate-only — misses acute regressions where the weekly rate is still above threshold
- Consecutive count only — misses gradual degradation trends
**Rationale:** Rate catches gradual degradation. Consecutive count catches acute regressions immediately (10 successes then 3 failures = 77% rate, still above threshold, but 3 consecutive failures triggers). Query is trivial: ORDER BY ts DESC LIMIT N on heal_events.
**Trade-offs:** Two threshold values to configure instead of one. Acceptable since defaults cover the common case.
**Depends on:** D1 (Worker computes both checks)
**Sources:** Issue #19 requirements, docs/configuration.md health section, R1-04 reviewer finding
**Exploration:** quick
**Status:** revised (R1-04 acute regression gap)

## D5: Dashboard warning UI + event emission

**Choice:** Badge on degraded class bars + banner at top of heal panel with escalation suggestion. Also emit heal.degradation event via events backend for webhook/Slack integration.
**Alternatives:**
- Dedicated warnings card — more prominent but adds visual weight
- Inline in health gauge only — no actionable suggestion shown
- Dashboard-only without event — misses teams using webhook subscribers
**Rationale:** Badge + banner leverages existing heal panel layout. Event emission integrates with existing event system for Slack/PagerDuty routing. Health gauge already surfaces heal_effectiveness degradation numerically.
**Trade-offs:** Warning visibility tied to heal panel being expanded. Mitigated by event emission (event log shows it prominently).
**Depends on:** D4 (threshold definition)
**Sources:** scripts/backends/dashboard/cloudflare/index.html heal panel, events backend INTERFACE.md
**Exploration:** quick
**Status:** revised (R1-09 event emission)

## D6: Build-time impact

**Choice:** Annotation only — no exit code change
**Alternatives:**
- Configurable exit-code change — potential future escalation path when remedy is 0% effective
**Rationale:** Build already fails because retry didn't work. Effectiveness warning is informational context. CI gating on remedy effectiveness is a future option worth considering once feedback loop is proven.
**Trade-offs:** CI can't short-circuit when healing is known-broken. Acceptable for v1.
**Sources:** scripts/run-with-progress.sh run_with_healing()
**Exploration:** quick
**Status:** captured
