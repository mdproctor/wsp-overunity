## D1: Per-class vs aggregate daily series

**Choice:** Per-class daily — each error_class entry gets its own daily[] array
**Alternatives:**
- Single aggregate daily — one combined repair_rate across all classes; simpler but loses per-class trend visibility
**Rationale:** The dashboard already shows per-class bars with individual stats. Trends that roll up across classes hide which specific class is declining, defeating the purpose of temporal data.
**Trade-offs:** Slightly more data in the response (N classes × M days), but bounded by events-only days
**Sources:** Issue #107, health-score daily pattern in index.js:321-334
**Exploration:** quick
**Status:** captured

## D2: Data delivery mechanism

**Choice:** Extend existing heal-stats endpoint response with inline daily[] per class (Approach A)
**Alternatives:**
- Separate /heal-stats/daily endpoint — more separation but extra wiring and dashboard coordination
- Client-side grouping from raw events — maximum flexibility but violates Worker-computes pattern
**Rationale:** Follows the established health-score pattern exactly (Worker computes, dashboard renders). One additional SQL query. No new endpoints, no extra fetch coordination.
**Trade-offs:** Payload grows with daily data, but events-only days keeps it bounded
**Sources:** handleQueryHealthScore daily pattern (index.js:321-334), health-score sparkline (index.html:1103-1144)
**Exploration:** quick
**Status:** captured

## D3: Sparse day handling

**Choice:** Events-only days — only include days where that class had heal events
**Alternatives:**
- All days in window — include every day even with zero events, showing null for no-event days
**Rationale:** Most error classes fire sporadically (once a week or less). Including all 30 days in a 30-day window for a class with 3 events adds 27 null entries that dilute the sparkline and mislead about rate trends. Events-only shows real data points.
**Trade-offs:** Sparkline may show uneven spacing (day gaps), but this accurately represents the sporadic nature of heal events
**Sources:** heal_events table structure (index.js:364), builds.started date join
**Exploration:** quick
**Status:** captured

## D4: Dashboard visualization

**Choice:** Per-class inline sparkline next to each bar row
**Alternatives:**
- Combined multi-line chart — one chart with all classes; richer comparison but visual clutter
- Both sparklines and chart — comprehensive but scope creep
**Rationale:** Consistent with health-score sparkline pattern already in the dashboard. Each class bar already has its own row — adding a small sparkline fits the existing layout naturally. Keeps scope tight for an S-scale issue.
**Trade-offs:** No cross-class comparison view, but the aggregate donut already serves that purpose
**Sources:** health-score sparkline rendering (index.html:1105-1144, .health-sparkline CSS)
**Exploration:** quick
**Status:** captured
