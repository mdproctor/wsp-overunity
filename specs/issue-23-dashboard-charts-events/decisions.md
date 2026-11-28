## D1: Chart library

**Choice:** uPlot (~35KB gzipped) loaded from jsdelivr CDN
**Alternatives:**
- Chart.js (~70KB + zoom plugin) — more polished defaults but 2x size, zoom is a plugin not built-in
- Enhanced SVG (extend existing lineChart) — zero dependency but hundreds of lines of custom plumbing for axes/tooltips/zoom
**Rationale:** Purpose-built for time-series, which is exactly the dashboard use case. Native drag-to-zoom and time axes are built-in. Smallest footprint. Canvas-based for performance. CDN pattern already established (js-yaml).
**Trade-offs:** Less polished defaults than Chart.js — requires more manual styling for visual refinement. Canvas-based means no CSS styling of chart internals.
**Sources:** index.html:268-285 (existing lineChart), issue #23 requirements
**Exploration:** quick
**Status:** captured

## D2: Event log component design

**Choice:** Unified chronological stream with inline filter chips
**Alternatives:**
- Tabbed categories — fragments the timeline, forces tab switching to see related events
- Grouped by build run — duplicates history panel, loses real-time flow
**Rationale:** Event log value is showing what's happening in chronological order. Inline filter chips (build/phase/heal/debug) give control without losing context. Same pattern as browser DevTools console and Grafana Explore.
**Trade-offs:** Single stream can get noisy during active builds with many phases — mitigated by filter chips and severity color-coding.
**Sources:** index.html:236-266 (existing event log), worker/src/index.js:166-178 (/events endpoint), events INTERFACE.md (event types)
**Exploration:** quick
**Status:** captured

## D3: Event polling strategy

**Choice:** Piggyback on existing 30s /progress poll cycle
**Alternatives:**
- Independent 10s poll — faster updates but doubles network traffic, adds complexity
- SSE / WebSocket — real-time push, requires Worker changes, overkill for event frequency
**Rationale:** Build events don't happen at sub-second frequency. 30s is sufficient. No additional infrastructure or backend changes needed. Fetches /events?since=<lastTs> alongside /progress.
**Trade-offs:** 30s latency for new events appearing — acceptable for a CI dashboard.
**Sources:** index.html:514-531 (existing refresh cycle), worker/src/index.js:166-178 (/events endpoint)
**Exploration:** quick
**Status:** captured

## D4: Chart click interaction

**Choice:** Click navigates to corresponding history entry (scrolls + expands)
**Alternatives:**
- Tooltip only — simpler but loses chart→history connection
- Detail popover — duplicates the existing history detail panel
**Rationale:** Reuses existing history detail panel which already shows per-phase breakdown, test errors, self-healing stats. No new UI surfaces needed. Links the two sections.
**Trade-offs:** Requires mapping chart data points back to history run IDs — straightforward since uPlot provides the index.
**Depends on:** D1 (uPlot provides click event handling)
**Sources:** index.html:454-511 (history rendering and toggleHist function)
**Exploration:** quick
**Status:** captured
