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

## D2: Aggregate fleet health formula

**Choice:** Worst-of with breakdown — headline number is worst individual pipeline health, with a summary row showing how many are healthy/warning/critical
**Alternatives:**
- Pure worst-of — no context on whether the problem is isolated or widespread
- Weighted average — can hide a failing pipeline behind healthy ones
**Rationale:** Fleet index is a monitoring page — worst-of ensures nothing hides. Breakdown row prevents alarm fatigue by showing scope ("9/10 healthy, 1 degraded").
**Trade-offs:** Headline number can look bad when only one pipeline is degraded, but breakdown mitigates this
**Sources:** issue #87 body
**Exploration:** quick
**Status:** captured

## D3: Per-pipeline health score calculation

**Choice:** Composite with penalties — base from pass rate, penalties for leading indicators
**Alternatives:**
- Pass rate only — simple but trailing indicator, misses "passing but degrading" pipelines
**Rationale:** Health score's value is early warning. Flaky count and negative trend are leading indicators of future failures. Penalties are tunable constants.
**Trade-offs:** More complex, penalties are somewhat arbitrary (tunable later)
**Sources:** existing dashboard data: pass rate, flaky rate, duration, trend per topology
**Exploration:** quick
**Status:** captured

### Formula

```
base = pass_rate(last 10 builds) * 100     // 0–100
penalty_flaky = -5 * builds_with_flaky      // builds in last 10 that had flaky tests
penalty_trend = -10 if trend < 0            // recent 5 worse than previous 5
penalty_last_failed = -15 if last build failed
health = clamp(base + penalties, 0, 100)
```

## D4: Alert thresholds

**Choice:** Three-tier — healthy (>=80, green), warning (50-79, yellow), critical (<50, red)
**Alternatives:**
- Binary healthy/degraded — doesn't distinguish "slightly off" from "completely broken"
**Rationale:** Maps to existing dashboard color scheme. Right granularity for monitoring — "keep an eye on this" vs "drop everything."
**Trade-offs:** Two thresholds to tune instead of one
**Sources:** existing CSS variables: --green, --yellow, --red
**Exploration:** quick
**Status:** captured

## D5: Fleet index layout

**Choice:** Insert new elements into existing sources landing in visual priority order
**Alternatives:** None considered — natural insertion points are unambiguous
**Rationale:** Slots into existing structure without rearrangement.
**Trade-offs:** None significant
**Sources:** index-pages.html sources-landing section
**Exploration:** quick
**Status:** captured

### Layout order

1. Alert banner (top, only when warning/critical exist) — lists affected pipelines, critical first
2. Stats bar — extend existing with fleet health score (worst-of, color-coded)
3. Breakdown row — "9/10 healthy, 1 degraded" with colored dots
4. Topology cards — add health badge + color-coded left border + "last built" timestamp
5. Rankings table + charts — unchanged
