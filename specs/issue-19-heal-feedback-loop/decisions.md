## D1: Evaluation and escalation architecture

**Choice:** Worker computes effectiveness, dashboard renders warnings, providers declare escalations
**Alternatives:**
- Dashboard-side evaluation — simpler but duplicates logic for build-time path
- Separate /heal-warnings endpoint — clean API but unnecessary when heal-stats already has the data
**Rationale:** Provider already knows healing rules, so it should also declare escalation suggestions. Worker evaluates threshold so both dashboard and build-time consume the same logic.
**Trade-offs:** Provider interface grows by one optional function; Worker endpoint gains a parameter
**Sources:** scripts/backends/storage/INTERFACE.md, scripts/backends/turso/worker/src/index.js, scripts/run-with-progress.sh
**Exploration:** quick
**Status:** captured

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

**Choice:** Hardcoded in providers via provider_escalation_suggestions()
**Alternatives:**
- In overunity.yaml — flexible but noisy config for something most users won't customise
- Static mapping in dashboard JS — simplest but diverges from provider knowledge
**Rationale:** Provider knows its toolchain best — what "clear entire cache" means for Maven vs npm vs Cargo
**Trade-offs:** New optional function in provider interface
**Sources:** scripts/providers/INTERFACE.md
**Exploration:** quick
**Status:** captured

## D4: Threshold configuration

**Choice:** Rate-over-window only, sharing health.window (default 7 days). Default threshold 70%.
**Alternatives:**
- Both rate and consecutive count — more sensitive but adds per-class state tracking complexity
- Rate with independent window — another config knob for marginal benefit
**Rationale:** Rate-over-window is sufficient when storage already aggregates per-class stats. Consecutive-failure count adds state complexity for marginal gain.
**Trade-offs:** Less sensitive to sudden spikes (3 consecutive failures in one day won't trigger if 7-day rate is still above 70%)
**Sources:** Issue #19 requirements, docs/configuration.md health section
**Exploration:** quick
**Status:** captured

## D5: Dashboard warning UI

**Choice:** Badge on degraded class bars + banner at top of heal panel with escalation suggestion
**Alternatives:**
- Dedicated warnings card — more prominent but adds visual weight
- Inline in health gauge only — no actionable suggestion shown
**Rationale:** Minimal new UI, leverages existing heal panel layout. Banner provides escalation action text.
**Trade-offs:** Warning visibility tied to heal panel being expanded/visible
**Sources:** scripts/backends/dashboard/cloudflare/index.html heal panel
**Exploration:** quick
**Status:** captured

## D6: Build-time impact

**Choice:** Annotation only — no exit code change
**Alternatives:**
- Configurable soft-fail — overkill for a warning supplementary to an already-failed build
**Rationale:** Build already fails because retry didn't work. Effectiveness warning is informational context.
**Trade-offs:** CI can't gate on remedy effectiveness degradation (but that's not a realistic use case)
**Sources:** scripts/run-with-progress.sh run_with_healing()
**Exploration:** quick
**Status:** captured
