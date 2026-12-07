## D1: Fleet index approach

**Choice:** Extend the existing sources landing
**Alternatives:**
- New standalone fleet.html — separate entry point, duplicates data-fetching and nav
- Replace sources landing — same outcome but implies larger rewrite scope
**Rationale:** Sources landing already does 80% of what the fleet index needs (federated data aggregation, topology cards, comparison). Adding health scores and alerts is an enrichment, not a new page.
**Trade-offs:** Coupled to existing sources landing structure — a future redesign touches both concerns
**Sources:** index-pages.html sources-landing section, dashboard-sources.example.json
**Exploration:** quick
**Status:** captured

## D2: Aggregate fleet health display

**Choice:** Breakdown-first with worst-pipeline callout — the "9/10 healthy, 1 degraded" breakdown is the headline. The worst pipeline's score is shown as a callout ("worst: pipeline-X at 45") rather than claiming to be "fleet health."
**Alternatives:**
- Pure worst-of as headline — chronically noisy at scale (P(any degraded) → 1 as fleet grows)
- Weighted average — can hide a failing pipeline behind healthy ones
- Percentile-based (p10/p25) — more statistically robust but harder to explain
**Rationale:** The breakdown communicates fleet state more clearly than any single number. The worst-pipeline callout ensures nothing hides without making the headline chronically alarming.
**Trade-offs:** No single "fleet health number" — harder to track over time, but the per-pipeline health scores from #25 already provide that at the pipeline level
**Sources:** issue #87 body, review R1-03 (worst-of noise analysis)
**Exploration:** quick
**Status:** revised (was worst-of headline; reviewer identified chronic noise at scale)
**Depends on:** D3

## D3: Per-pipeline health score source

**Choice:** Use the existing `/storage/health-score` endpoint from #25 — no new formula
**Alternatives:**
- New composite formula (pass rate + ad-hoc penalties) — duplicates existing system, ignores heal effectiveness and time stability, uses build-count windows instead of time windows, creates divergent scores between fleet index and per-topology dashboard
**Rationale:** The existing health score system already computes a 4-component weighted score (0.4×pass_rate + 0.25×heal_effectiveness + 0.2×time_stability + 0.15×(1-flaky_rate)) with configurable time windows, weight redistribution when heal data is absent, and graceful degradation. It returns thresholds in the response payload. Using it ensures coherence between fleet and per-topology views.
**Trade-offs:** Requires Turso storage backend — sources without it won't have health scores (addressed by D6)
**Sources:** assemble-storage-payload.py:168, Turso Worker index.js:251-364, issue #25 spec, review R1-01
**Exploration:** quick
**Status:** revised (was new formula; reviewer identified existing health score system from #25)

## D4: Alert thresholds

**Choice:** Use existing thresholds from the health score endpoint: healthy >= 80 (green), warning >= 60 (yellow), critical < 60 (red)
**Alternatives:**
- New thresholds (50/80) — contradicts existing per-topology dashboard, creates coherence bug where same pipeline shows different alert state in different views
**Rationale:** Health score endpoint already returns thresholds in the response payload. Using them ensures visual consistency across fleet and per-topology views.
**Trade-offs:** None — strictly better to reuse than diverge
**Sources:** Turso Worker index.js:362 (thresholds: { green: 80, yellow: 60 }), review R1-02
**Exploration:** quick
**Status:** revised (was 50/80; reviewer identified existing thresholds at 60/80)
**Depends on:** D3

## D5: Fleet index layout

**Choice:** Visually separated fleet health card at top, federation comparison below
**Alternatives:**
- Interleave health elements into existing sources landing structure — conflates fleet monitoring with data federation, no visual separation between concerns
**Rationale:** Fleet health (monitoring) and federation comparison (analytics) are related but distinct concerns. Visual separation keeps each readable. Health card above source pills means it's always visible regardless of source filtering.
**Trade-offs:** Slightly taller page — but the health card only shows when federated (multiple sources)
**Sources:** index-pages.html sources-landing section, review R1-04, R1-05
**Exploration:** quick
**Status:** revised (was interleaved insertion; reviewer identified conflation of concerns)
**Depends on:** D1

### Layout order

1. Fleet health card (always visible when federated):
   - Alert banner (only when warning/critical exist) — lists affected pipelines, critical first
   - Breakdown headline: "9/10 healthy, 1 degraded" with colored dots
   - Worst-pipeline callout (if any degraded)
2. Source filter pills (unchanged)
3. Overview stats card — extend with per-source health indicator
4. Topology cards — add health badge + color-coded left border + "last built" timestamp
5. Rankings table — add health score column alongside existing pass rate, duration, flaky, trend
6. Comparative charts — unchanged

## D6: Graceful degradation for missing health data

**Choice:** Sources without Turso storage show "—" for health score. Fleet aggregation only considers pipelines with available scores. Breakdown distinguishes "no data" from "healthy" (e.g. "7/8 healthy, 1 degraded — 2 no data").
**Alternatives:** None — graceful degradation is the only viable approach for mixed-backend fleets
**Rationale:** The federated dashboard already handles mixed availability for other data. Health scores follow the same pattern.
**Trade-offs:** Fleet breakdown may show "no data" count which could confuse users unfamiliar with the backend requirements
**Sources:** #101 federated dashboard spec, review R1-07
**Exploration:** quick
**Status:** captured
**Depends on:** D3
