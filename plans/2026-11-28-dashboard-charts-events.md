# Dashboard Interactive Charts + Event Log Upgrade — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #23 — Interactive charts — axes, tooltips, zoom, time axis
**Issue group:** #23, #29

**Goal:** Replace the dashboard's hand-rolled SVG charts with 5 uPlot
time-series charts (axes, tooltips, drag-to-zoom) and upgrade the raw
text event log to a structured component with filter chips, search,
color-coding, and expandable details.

**Architecture:** Single-file change to
`scripts/backends/dashboard/cloudflare/index.html`. uPlot loaded from
jsdelivr CDN (same pattern as existing js-yaml). Event log merges
server-side `/events` with client-side debug events on the existing 30s
poll cycle. No backend changes.

**Tech Stack:** uPlot 1.x (CDN), vanilla JS, CSS custom properties

## Global Constraints

- Single file: `scripts/backends/dashboard/cloudflare/index.html`
- No build toolchain — CDN script tags only
- No backend changes to Worker or KV schema
- Must preserve all existing functionality: pipeline renderer, stats bar,
  history section, build actions, modals, toast system
- Dark theme: use existing CSS variables (`--bg`, `--surface`, `--surface2`,
  `--border`, `--text`, `--muted`, `--dim`, `--green`, `--yellow`, `--red`,
  `--blue`, `--purple`)
- Mobile responsive (existing `@media (max-width: 768px)` block)
- Testing is manual browser verification — no automated HTML test
  infrastructure exists. Each task ends with specific visual checks.

---

## Batch 1: uPlot Charts

After this batch: all 5 interactive charts render with proper time axes,
Y-axis labels, and dark theme styling. Drag-to-zoom works. The old SVG
charts are gone. Tooltips and click-to-history are wired up.

### Task 1: Add uPlot and replace SVG charts with 5 canvas charts

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html`

**Interfaces:**
- Consumes: `hist` array from `/progress` endpoint (existing `renderCharts(hist)` call)
- Produces: `createChart(container, runs, opts)` factory function;
  `chartInstances[]` array for resize handling; `tooltipEl` DOM element

- [ ] **Step 1: Add uPlot CDN tags in `<head>`**

After the existing js-yaml script tag (line 7), add:

```html
<script src="https://cdn.jsdelivr.net/npm/uplot@1/dist/uPlot.iife.min.js"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/uplot@1/dist/uPlot.min.css">
```

- [ ] **Step 2: Add chart CSS overrides and tooltip styles**

In the `<style>` block, replace the existing `.chart-card svg` rule (line 94):

```css
.chart-card svg { width: 100%; display: block; }
```

with:

```css
.chart-card .uplot { width: 100% !important; }
.chart-card canvas { display: block; }
.chart-tooltip {
  position: absolute; z-index: 50; pointer-events: none;
  background: var(--surface); border: 1px solid var(--border);
  border-radius: 6px; padding: 6px 10px; font-size: 10px;
  color: var(--text); white-space: nowrap; display: none;
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
}
.chart-tooltip .ct-label { color: var(--muted); font-size: 9px; }
.chart-tooltip .ct-value { font-weight: 700; font-size: 12px; }
.chart-tooltip .ct-meta { color: var(--muted); font-size: 9px; margin-top: 2px; }
```

- [ ] **Step 3: Add tooltip element to HTML body**

Before the closing `</body>` tag, add:

```html
<div class="chart-tooltip" id="chart-tooltip"></div>
```

- [ ] **Step 4: Delete old SVG helper functions**

Remove `svgEl()` (line 269) and `lineChart()` (lines 271-285):

```javascript
// DELETE these two functions entirely:
function svgEl(tag,a={}){...}
function lineChart(el,data,opts={}){...}
```

- [ ] **Step 5: Write the chart factory function and helpers**

Replace the deleted SVG functions with the uPlot chart system. Insert at
the same location (after the `shortDate` function, before the event log
section):

```javascript
// ── uPlot chart system ───────────────────────────────────────
const chartInstances = [];
const CHART_THEME = {
  axes: { stroke: '#484f58', grid: '#1c2128', font: '9px SF Mono,Cascadia Code,Fira Code,monospace' },
  cursor: '#7d8590'
};

function createChart(container, runs, opts) {
  if (!runs.length) return null;
  const timestamps = runs.map(r => Math.floor(new Date(r.started).getTime() / 1000));
  const values = runs.map(opts.valueFn);
  const runIds = runs.map(r => r.run_id);

  const fillColors = opts.dotColorFn
    ? runs.map((r, i) => opts.dotColorFn(r, values[i]))
    : null;

  const uOpts = {
    width: container.clientWidth || 280,
    height: 120,
    cursor: { drag: { x: true, y: false }, points: { size: 6, fill: opts.color } },
    scales: { x: { time: true }, y: { range: (u, min, max) => [0, Math.max(max * 1.1, 1)] } },
    axes: [
      { stroke: CHART_THEME.axes.stroke, grid: { stroke: CHART_THEME.axes.grid, width: 1 },
        font: CHART_THEME.axes.font, ticks: { stroke: CHART_THEME.axes.grid, width: 1 },
        gap: 4, size: 28 },
      { stroke: CHART_THEME.axes.stroke, grid: { stroke: CHART_THEME.axes.grid, width: 1 },
        font: CHART_THEME.axes.font, ticks: { stroke: CHART_THEME.axes.grid, width: 1 },
        gap: 4, size: 40,
        values: (u, vals) => vals.map(v => opts.yFormat ? opts.yFormat(v) : String(Math.round(v))) }
    ],
    series: [
      {},
      {
        stroke: opts.color, width: 1.5,
        fill: opts.color + '1a',
        points: {
          size: 4,
          fill: fillColors
            ? (u, seriesIdx) => fillColors
            : opts.color,
          stroke: 'transparent'
        }
      }
    ],
    hooks: {
      setCursor: [(u) => {
        const idx = u.cursor.idx;
        const tt = document.getElementById('chart-tooltip');
        if (idx == null || idx < 0 || idx >= runs.length) {
          tt.style.display = 'none';
          return;
        }
        const r = runs[idx];
        const val = values[idx];
        const left = u.rect.left + u.valToPos(timestamps[idx], 'x');
        const top = u.rect.top + u.valToPos(val, 'y');
        tt.innerHTML =
          `<div class="ct-label">Run #${r.run_id} · ${(r.commit || '').slice(0, 7)}</div>` +
          `<div class="ct-value" style="color:${opts.dotColorFn ? opts.dotColorFn(r, val) : opts.color}">${opts.tooltipFormat ? opts.tooltipFormat(val) : val}</div>` +
          `<div class="ct-meta">${r.test_mode && r.test_mode !== 'run' ? r.test_mode + ' · ' : ''}${fmt(r.duration_s)}</div>`;
        tt.style.display = 'block';
        tt.style.left = Math.min(left + 10, window.innerWidth - 180) + 'px';
        tt.style.top = (top - 60 + window.scrollY) + 'px';
      }],
      setSelect: [(u) => {
        if (u.select.width < 2) return;
      }]
    }
  };

  if (fillColors) {
    uOpts.series[1].points = {
      size: 4,
      stroke: 'transparent',
      fill: (u, seriesIdx, idx0, idx1) => fillColors[idx0]
    };
  }

  container.innerHTML = '';
  const inst = new uPlot(uOpts, [timestamps, values], container);

  inst._runs = runs;
  inst._runIds = runIds;
  container.addEventListener('click', (e) => {
    const idx = inst.cursor.idx;
    if (idx == null || idx < 0 || idx >= runs.length) return;
    const runId = runIds[idx];
    const histIdx = (window._orderedHistory || []).findIndex(h => h && h.run_id === runId);
    if (histIdx >= 0) {
      toggleHist(histIdx);
      const el = document.getElementById('hd-' + histIdx);
      if (el) el.closest('.history-item')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }
  });

  chartInstances.push({ inst, container });
  return inst;
}

function destroyCharts() {
  chartInstances.forEach(c => { try { c.inst.destroy(); } catch(e) {} });
  chartInstances.length = 0;
  document.getElementById('chart-tooltip').style.display = 'none';
}
```

- [ ] **Step 6: Rewrite `renderCharts()` to create 5 uPlot charts**

Replace the existing `renderCharts()` function (around line 446) with:

```javascript
function renderCharts(hist) {
  const el = document.getElementById('charts');
  if (!hist || hist.length < 2) { el.innerHTML = ''; return; }
  destroyCharts();
  const runs = hist.filter(h => h.conclusion === 'success' || h.conclusion === 'failure')
    .slice(0, 50).reverse();
  if (runs.length < 2) { el.innerHTML = ''; return; }

  el.innerHTML =
    '<div class="chart-card"><h3>Build Duration</h3><div id="ch-dur"></div></div>' +
    '<div class="chart-card"><h3>Test Count</h3><div id="ch-tests"></div></div>' +
    '<div class="chart-card"><h3>Healing Activity</h3><div id="ch-heal"></div></div>' +
    '<div class="chart-card"><h3>Flaky Tests</h3><div id="ch-flaky"></div></div>' +
    '<div class="chart-card"><h3>Test Failures</h3><div id="ch-fail"></div></div>';

  createChart(document.getElementById('ch-dur'), runs, {
    valueFn: r => Math.round((r.duration_s || 0) / 60),
    color: '#3b82f6',
    yFormat: v => v + 'm',
    tooltipFormat: v => v + ' min',
    dotColorFn: (r) => r.conclusion === 'success' ? '#22c55e' : '#ef4444'
  });

  createChart(document.getElementById('ch-tests'), runs, {
    valueFn: r => r.total_tests || 0,
    color: '#a855f7',
    yFormat: v => v >= 1000 ? (v / 1000).toFixed(1) + 'k' : String(v),
    tooltipFormat: v => v.toLocaleString() + ' tests'
  });

  createChart(document.getElementById('ch-heal'), runs, {
    valueFn: r => {
      const sh = r.self_healing || {};
      return (sh.corrupt_jars_deleted || 0) + (sh.corrupt_jandex_deleted || 0) + (sh.retries || 0);
    },
    color: '#f59e0b',
    tooltipFormat: v => v + ' healing events',
    dotColorFn: (r, v) => v > 0 ? '#f59e0b' : '#484f58'
  });

  createChart(document.getElementById('ch-flaky'), runs, {
    valueFn: r => r.total_flaky || 0,
    color: '#f59e0b',
    tooltipFormat: v => v + ' flaky tests',
    dotColorFn: (r, v) => v > 0 ? '#f59e0b' : '#484f58'
  });

  createChart(document.getElementById('ch-fail'), runs, {
    valueFn: r => {
      return (r.phases || []).reduce((sum, p) => sum + (p.tests_failed || 0), 0);
    },
    color: '#ef4444',
    tooltipFormat: v => v + ' failures',
    dotColorFn: (r, v) => v > 0 ? '#ef4444' : '#484f58'
  });
}
```

- [ ] **Step 7: Add ResizeObserver for responsive charts**

After the `destroyCharts()` function, add:

```javascript
if (typeof ResizeObserver !== 'undefined') {
  new ResizeObserver(() => {
    chartInstances.forEach(c => {
      const w = c.container.clientWidth;
      if (w > 0 && Math.abs(w - c.inst.width) > 10) {
        c.inst.setSize({ width: w, height: 120 });
      }
    });
  }).observe(document.getElementById('charts'));
}
```

- [ ] **Step 8: Hide tooltip on mouse leave**

Add after the ResizeObserver block:

```javascript
document.addEventListener('mouseleave', () => {
  document.getElementById('chart-tooltip').style.display = 'none';
}, true);
```

- [ ] **Step 9: Verify in browser**

Open `index.html` in a browser with the Worker URL set. Verify:
- uPlot loads without console errors
- 5 chart cards render in the Trends section
- X-axis shows dates, Y-axis shows units
- Hover shows tooltip with run details
- Click on a data point scrolls to and expands that history entry
- Drag horizontally to zoom into a time range
- Double-click resets zoom
- Resize the browser window — charts resize smoothly
- Mobile viewport (< 768px) — charts stack vertically

- [ ] **Step 10: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat(dashboard): replace SVG charts with 5 uPlot time-series charts

Add uPlot CDN dependency. Create chart factory with dark theme, tooltips,
click-to-history navigation, drag-to-zoom, and ResizeObserver. Five charts:
build duration, test count, healing activity, flaky tests, test failures.
Remove old svgEl/lineChart SVG helpers.

Refs #23"
```

---

## Batch 2: Event Log Upgrade

After this batch: event log shows a unified stream of server + client
events with filter chips, search, color-coding, and expandable detail
rows. Filter preferences persist in localStorage.

### Task 2: Restructure event log HTML/CSS and add filter chips

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html`

**Interfaces:**
- Consumes: existing `logEvent(msg, cls)` callers (timedFetch, detectTransitions)
- Produces: `eventStore[]` array, `renderEvents()` function,
  `activeFilters` object, `loadFilters()`/`saveFilters()` functions

- [ ] **Step 1: Add event log CSS**

In the `<style>` block, replace the existing event log styles
(lines 142-146):

```css
#event-log-entries { max-height: 200px; overflow-y: auto; font-size: 10px; color: var(--muted); line-height: 1.6; }
#event-log-entries .ev-time { color: var(--dim); }
#event-log-entries .ev-fetch { color: var(--blue); }
#event-log-entries .ev-transition { color: var(--yellow); }
```

with:

```css
.event-controls { display: flex; gap: 8px; align-items: center; margin-bottom: 8px; flex-wrap: wrap; }
#event-search {
  flex: 1; min-width: 120px; padding: 4px 8px;
  background: var(--surface2); border: 1px solid var(--border);
  border-radius: 5px; color: var(--text); font-size: 11px;
  font-family: inherit; outline: none;
}
#event-search:focus { border-color: var(--blue); }
#event-search::placeholder { color: var(--dim); }
.event-filters { display: flex; gap: 4px; }
.ev-chip {
  padding: 2px 8px; border-radius: 10px; font-size: 10px;
  font-weight: 600; cursor: pointer; border: 1px solid var(--border);
  background: transparent; color: var(--muted); transition: all 0.15s;
  font-family: inherit;
}
.ev-chip:hover { border-color: var(--muted); }
.ev-chip.active[data-cat="build"] { background: rgba(34,197,94,0.15); color: var(--green); border-color: var(--green); }
.ev-chip.active[data-cat="phase"] { background: rgba(59,130,246,0.15); color: var(--blue); border-color: var(--blue); }
.ev-chip.active[data-cat="heal"]  { background: rgba(245,158,11,0.15); color: var(--yellow); border-color: var(--yellow); }
.ev-chip.active[data-cat="debug"] { background: rgba(107,114,128,0.15); color: var(--dim); border-color: var(--dim); }
#event-log-entries { max-height: 300px; overflow-y: auto; }
.ev-row { padding: 3px 0; font-size: 10px; display: flex; gap: 6px; align-items: flex-start; border-bottom: 1px solid rgba(48,54,61,0.3); }
.ev-icon { flex-shrink: 0; width: 12px; text-align: center; line-height: 1.6; }
.ev-ts { color: var(--dim); flex-shrink: 0; width: 55px; font-variant-numeric: tabular-nums; }
.ev-type { flex-shrink: 0; min-width: 95px; font-weight: 600; }
.ev-msg { flex: 1; color: var(--text); }
.ev-detail { padding: 4px 0 6px 73px; font-size: 9px; color: var(--muted); border-left: 2px solid var(--border); margin-left: 33px; display: none; }
.ev-detail.open { display: block; }
.ev-detail div { padding: 1px 0 1px 8px; }
.ev-row.expandable { cursor: pointer; }
.ev-row.expandable:hover { background: rgba(255,255,255,0.02); }
.ev-empty { color: var(--dim); text-align: center; padding: 12px; font-size: 11px; }
```

- [ ] **Step 2: Update Event Log HTML structure**

Replace the existing Event Log card (lines 209-211):

```html
<div class="card">
  <h2>Event Log</h2>
  <div id="event-log-entries"></div>
</div>
```

with:

```html
<div class="card">
  <h2>Event Log</h2>
  <div class="event-controls">
    <input type="text" id="event-search" placeholder="Search events...">
    <div class="event-filters">
      <button class="ev-chip active" data-cat="build" onclick="toggleFilter('build')">build</button>
      <button class="ev-chip active" data-cat="phase" onclick="toggleFilter('phase')">phase</button>
      <button class="ev-chip active" data-cat="heal" onclick="toggleFilter('heal')">heal</button>
      <button class="ev-chip" data-cat="debug" onclick="toggleFilter('debug')">debug</button>
    </div>
  </div>
  <div id="event-log-entries"></div>
</div>
```

- [ ] **Step 3: Rewrite the event store and logEvent function**

Replace the existing event log JS section (lines 236-244):

```javascript
const eventLog=[];
function logEvent(msg,cls=''){
  const now=new Date();
  const time=String(now.getHours()).padStart(2,'0')+':'+String(now.getMinutes()).padStart(2,'0')+':'+String(now.getSeconds()).padStart(2,'0');
  eventLog.unshift({time,msg,cls});
  if(eventLog.length>100)eventLog.length=100;
  const el=document.getElementById('event-log-entries');
  if(el)el.innerHTML=eventLog.map(e=>`<div><span class="ev-time">${e.time}</span> <span class="${e.cls||''}">${e.msg}</span></div>`).join('');
}
```

with:

```javascript
// ── Event store ──────────────────────────────────────────────
const eventStore = [];
const EVENT_MAX = 200;
let lastEventTs = Date.now() - 3600000;

const EVENT_ICONS = { build: '●', phase: '●', heal: '▲', debug: '○' };
const EVENT_COLORS = {
  'build.started': 'var(--blue)', 'build.success': 'var(--green)',
  'build.failure': 'var(--red)', 'build.cancelled': 'var(--dim)',
  'phase.started': 'var(--blue)', 'phase.success': 'var(--green)',
  'phase.failure': 'var(--red)',
  'heal.retry': 'var(--yellow)', 'heal.resume': 'var(--yellow)',
  'debug': 'var(--dim)'
};

function categorize(type) {
  if (type.startsWith('build.')) return 'build';
  if (type.startsWith('phase.')) return 'phase';
  if (type.startsWith('heal.')) return 'heal';
  return 'debug';
}

function formatEventMsg(ev) {
  if (ev.category === 'debug') return ev.msg || '';
  const parts = [ev.type];
  if (ev.phase) parts.push(ev.phase);
  if (ev.run_id) parts.push('Run #' + ev.run_id);
  if (ev.commit) parts.push(ev.commit.slice(0, 7));
  if (ev.duration_s != null) parts.push(fmt(ev.duration_s));
  if (ev.tests_run != null) parts.push(ev.tests_run + ' tests');
  if (ev.tests_failed) parts.push(ev.tests_failed + ' fail');
  if (ev.resume_from) parts.push('resume from ' + ev.resume_from);
  if (ev.test_mode && ev.test_mode !== 'run') parts.push(ev.test_mode);
  return parts.join(' · ');
}

function eventHasDetail(ev) {
  return ev.category === 'heal' ||
    (ev.type === 'phase.failure' && (ev.tests_failed || ev.error_class)) ||
    (ev.type === 'build.failure');
}

function eventDetail(ev) {
  const lines = [];
  if (ev.error_class) lines.push('Class: ' + ev.error_class);
  if (ev.error) lines.push('Error: ' + ev.error);
  if (ev.remedy) lines.push('Remedy: ' + ev.remedy);
  if (ev.outcome) lines.push('Outcome: ' + ev.outcome);
  if (ev.failed_modules) lines.push('Failed: ' + ev.failed_modules.join(', '));
  if (ev.tests_failed && !ev.error_class) lines.push(ev.tests_failed + ' test failure(s)');
  return lines;
}

function addEvent(ev) {
  eventStore.unshift(ev);
  if (eventStore.length > EVENT_MAX) eventStore.length = EVENT_MAX;
}

function logEvent(msg, cls = '') {
  const now = Date.now();
  addEvent({
    ts: now, type: 'debug', category: 'debug',
    msg: msg, detail: null, status: null
  });
  renderEvents();
}

function ingestServerEvents(events) {
  if (!events || !events.length) return;
  events.forEach(ev => {
    if (ev.ts <= lastEventTs) return;
    const category = categorize(ev.type);
    addEvent({
      ts: ev.ts, type: ev.type, category: category,
      msg: null, detail: ev, status: ev.type.split('.').pop(),
      phase: ev.phase, run_id: ev.run_id, commit: ev.commit,
      duration_s: ev.duration_s, tests_run: ev.tests_run,
      tests_failed: ev.tests_failed, resume_from: ev.resume_from,
      test_mode: ev.test_mode, error_class: ev.error_class,
      error: ev.error, remedy: ev.remedy, outcome: ev.outcome,
      failed_modules: ev.failed_modules
    });
  });
  const maxTs = Math.max(...events.map(e => e.ts));
  if (maxTs > lastEventTs) lastEventTs = maxTs;
  eventStore.sort((a, b) => b.ts - a.ts);
  if (eventStore.length > EVENT_MAX) eventStore.length = EVENT_MAX;
}
```

- [ ] **Step 4: Write filter persistence and rendering functions**

Add immediately after the event store code:

```javascript
// ── Event filters ────────────────────────────────────────────
let activeFilters = { build: true, phase: true, heal: true, debug: false };
let searchText = '';
let searchTimer = null;

function loadFilters() {
  try {
    const saved = localStorage.getItem('overunity-event-filters');
    if (saved) activeFilters = JSON.parse(saved);
  } catch (e) {}
  document.querySelectorAll('.ev-chip').forEach(chip => {
    const cat = chip.dataset.cat;
    chip.classList.toggle('active', !!activeFilters[cat]);
  });
}

function saveFilters() {
  try { localStorage.setItem('overunity-event-filters', JSON.stringify(activeFilters)); }
  catch (e) {}
}

function toggleFilter(cat) {
  activeFilters[cat] = !activeFilters[cat];
  saveFilters();
  document.querySelector(`.ev-chip[data-cat="${cat}"]`)?.classList.toggle('active', activeFilters[cat]);
  renderEvents();
}

function renderEvents() {
  const el = document.getElementById('event-log-entries');
  if (!el) return;
  const lowerSearch = searchText.toLowerCase();
  const visible = eventStore.filter(ev => {
    if (!activeFilters[ev.category]) return false;
    if (lowerSearch) {
      const text = (formatEventMsg(ev) + ' ' + (ev.msg || '')).toLowerCase();
      if (!text.includes(lowerSearch)) return false;
    }
    return true;
  });

  if (!visible.length) {
    el.innerHTML = '<div class="ev-empty">No events match filters</div>';
    return;
  }

  el.innerHTML = visible.map((ev, i) => {
    const time = new Date(ev.ts);
    const ts = String(time.getHours()).padStart(2, '0') + ':' +
      String(time.getMinutes()).padStart(2, '0') + ':' +
      String(time.getSeconds()).padStart(2, '0');
    const color = EVENT_COLORS[ev.type] || EVENT_COLORS[ev.category] || 'var(--muted)';
    const icon = EVENT_ICONS[ev.category] || '·';
    const msg = ev.msg || formatEventMsg(ev);
    const hasDetail = eventHasDetail(ev);
    const detailId = 'evd-' + i;

    let html = `<div class="ev-row${hasDetail ? ' expandable' : ''}"${hasDetail ? ` onclick="toggleEvDetail('${detailId}')"` : ''}>` +
      `<span class="ev-icon" style="color:${color}">${icon}</span>` +
      `<span class="ev-ts">${ts}</span>` +
      `<span class="ev-type" style="color:${color}">${ev.type}</span>` +
      `<span class="ev-msg">${msg}</span>` +
      `</div>`;

    if (hasDetail) {
      const lines = eventDetail(ev);
      html += `<div class="ev-detail" id="${detailId}">` +
        lines.map(l => `<div>${l}</div>`).join('') + '</div>';
    }
    return html;
  }).join('');
}

function toggleEvDetail(id) {
  document.getElementById(id)?.classList.toggle('open');
}

// Initialize filters from localStorage on load
document.addEventListener('DOMContentLoaded', loadFilters);
```

- [ ] **Step 5: Wire up search box with debounce**

Add after the filter code:

```javascript
document.addEventListener('DOMContentLoaded', () => {
  const searchInput = document.getElementById('event-search');
  if (searchInput) {
    searchInput.addEventListener('input', () => {
      clearTimeout(searchTimer);
      searchTimer = setTimeout(() => {
        searchText = searchInput.value.trim();
        renderEvents();
      }, 200);
    });
  }
});
```

- [ ] **Step 6: Verify filter chips and search**

Open in browser. Verify:
- Filter chips toggle on click (visual state changes)
- Toggling a chip hides/shows events of that category
- Debug chip is off by default — debug events hidden
- Search box filters events by text content with ~200ms debounce
- Reload page — filter preferences are preserved
- Empty state shows "No events match filters" when all chips are off

- [ ] **Step 7: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat(dashboard): structured event log with filter chips, search, expandable details

Replace raw text event log with unified event store. Add toggleable
category chips (build/phase/heal/debug) with localStorage persistence.
Add search box with 200ms debounce. Color-coded events by type/status.
Expandable detail rows for heal events and phase failures.

Refs #29"
```

---

### Task 3: Integrate server-side /events into poll cycle

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html`

**Interfaces:**
- Consumes: `ingestServerEvents(events)` from Task 2;
  `renderEvents()` from Task 2;
  `/events?since=<ms>&filter=*` endpoint (existing Worker)
- Produces: server events flowing into unified event store on each poll

- [ ] **Step 1: Modify `refresh()` to fetch /events in parallel**

In the `refresh()` function (around line 514), change the fetch call.

Replace:

```javascript
const r=await timedFetch(WORKER_URL+'/progress');if(!r.ok)throw new Error('HTTP '+r.status);
```

with:

```javascript
const [r, evResp] = await Promise.all([
  timedFetch(WORKER_URL+'/progress'),
  timedFetch(WORKER_URL+'/events?since='+lastEventTs+'&filter=*').catch(()=>null)
]);
if(!r.ok)throw new Error('HTTP '+r.status);
```

- [ ] **Step 2: Ingest server events after progress handling**

After the existing `renderHistory(data.history);` line in `refresh()`,
add:

```javascript
if (evResp && evResp.ok) {
  try {
    const serverEvents = await evResp.json();
    ingestServerEvents(serverEvents);
  } catch (e) {}
}
renderEvents();
```

- [ ] **Step 3: Verify server event integration**

Open in browser with a Worker URL that has event data. Verify:
- Server events (build.started, phase.success, etc.) appear in the log
- Events have proper icons and colors
- Heal events are expandable with detail rows
- Client debug events (FETCH timings) still appear when debug chip is on
- Events are sorted newest-first
- No duplicate events across poll cycles

- [ ] **Step 4: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat(dashboard): integrate server /events into poll cycle

Fetch /events in parallel with /progress on 30s poll. Ingest server
events into unified event store. Server events show build lifecycle,
phase transitions, and healing activity with full metadata.

Refs #29"
```

---

### Task 4: Mobile responsive polish

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html`

**Interfaces:**
- Consumes: all chart and event log code from Tasks 1-3
- Produces: responsive layout adjustments for < 768px viewports

- [ ] **Step 1: Add mobile styles for event controls**

In the existing `@media (max-width: 768px)` block, add:

```css
.event-controls { flex-direction: column; align-items: stretch; }
#event-search { min-width: 100%; }
.event-filters { justify-content: flex-start; }
.ev-type { min-width: 70px; font-size: 9px; }
.ev-ts { width: 48px; font-size: 9px; }
```

- [ ] **Step 2: Verify mobile layout**

Open in browser, resize to < 768px. Verify:
- Charts stack in single column (existing CSS handles this via `.charts` grid)
- Event log search box goes full width
- Filter chips wrap naturally
- Event rows are readable without horizontal scroll
- Pipeline renderer still works (existing mobile CSS)

- [ ] **Step 3: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat(dashboard): mobile responsive polish for event log

Add responsive styles for event controls and filter chips on viewports
under 768px. Search box goes full width, filter chips wrap, event rows
are compact.

Refs #23 #29"
```

---

## References

- [2026-11-28-dashboard-charts-events-design.md] — design spec
- `scripts/backends/dashboard/cloudflare/index.html` — the single file being modified
- `scripts/backends/dashboard/cloudflare/worker/src/index.js:166-178` — /events endpoint
- `scripts/backends/events/INTERFACE.md` — event types and filter patterns
- GitHub #23 — interactive charts requirements
- GitHub #29 — event log upgrade requirements
