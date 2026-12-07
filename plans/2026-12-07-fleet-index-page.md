# Fleet Index Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #87 — Pipeline fleet: single dashboard for N independent repos
**Issue group:** #87

**Goal:** Extend the federated sources landing with fleet health
monitoring — health card, per-topology health badges, alert banner,
and rankings table health column.

**Architecture:** All changes are client-side in `index-pages.html`.
Fetch health scores from the existing `/storage/health-score` endpoint
per source Worker. Compute fleet breakdown client-side. Render a fleet
health card above source filter pills, enrich topology cards with health
badges, and add a health column to the rankings table.

**Tech Stack:** Vanilla JS, HTML, CSS (inline in index-pages.html)

## Global Constraints

- Single file: `scripts/backends/dashboard/cloudflare/index-pages.html`
- Reuse existing health score endpoint (`/storage/health-score`) — no
  new server-side code
- Thresholds from endpoint response: green >= 80, yellow >= 60
- Fleet health card only renders when federated (multiple sources)
- Graceful degradation when health endpoint unavailable (show "—")

---

## Batch 1: Health data fetching and fleet computation

### Task 1: fetchSourcesHealth() and computeFleetBreakdown()

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index-pages.html`
  - Insert `fetchSourcesHealth()` after `fetchSourcesSummary()` (~line 200)
  - Insert `computeFleetBreakdown()` after `fetchSourcesHealth()`

**Interfaces:**
- Consumes: `_sources` (array of `{id, url, org, label}`),
  `_sourceData` (populated by `fetchSourcesSummary()`),
  `_sourceFilters` (source visibility state)
- Produces:
  - `_sourceHealth` — global `{}` keyed by source ID, value is health
    response `{score, components, weights, build_count, daily, thresholds}`
    or `null`
  - `computeFleetBreakdown()` — returns
    `{healthy, warning, critical, noData, total, worst, alerts}`

- [ ] **Step 1: Add `_sourceHealth` state variable**

Insert after `var _sourceData = {};` (line 164):

```javascript
var _sourceHealth = {};
```

- [ ] **Step 2: Write `fetchSourcesHealth()`**

Insert after the `fetchSourcesSummary()` function (after line 201):

```javascript
async function fetchSourcesHealth() {
  if (!_sources) return;
  var results = await Promise.allSettled(
    _sources.map(function(s) {
      return fetch(s.url + '/storage/health-score?window_days=7')
        .then(function(r) { return r.ok ? r.json() : null; });
    })
  );
  _sources.forEach(function(s, i) {
    _sourceHealth[s.id] = results[i].status === 'fulfilled' ? results[i].value : null;
  });
}
```

- [ ] **Step 3: Write `computeFleetBreakdown()`**

Insert immediately after `fetchSourcesHealth()`:

```javascript
function computeFleetBreakdown() {
  var healthy = 0, warning = 0, critical = 0, noData = 0;
  var alerts = [];
  var worst = null;

  _sources.forEach(function(s) {
    if (_sourceFilters[s.id] === false) return;
    var data = _sourceData[s.id];
    var health = _sourceHealth[s.id];
    if (!data) return;

    (data.topologies || []).forEach(function(t) {
      if (!health || health.score === null || health.score === undefined) {
        noData++;
        return;
      }
      var thresholds = health.thresholds || { green: 80, yellow: 60 };
      var score = health.score;
      if (score >= thresholds.green) {
        healthy++;
      } else if (score >= thresholds.yellow) {
        warning++;
        alerts.push({ sourceId: s.id, topologyId: t.id, score: score, tier: 'warning', label: s.label });
      } else {
        critical++;
        alerts.push({ sourceId: s.id, topologyId: t.id, score: score, tier: 'critical', label: s.label });
      }
      if (!worst || score < worst.score) {
        worst = { sourceId: s.id, topologyId: t.id, score: score, label: s.label };
      }
    });
  });

  alerts.sort(function(a, b) {
    if (a.tier === 'critical' && b.tier !== 'critical') return -1;
    if (b.tier === 'critical' && a.tier !== 'critical') return 1;
    return a.score - b.score;
  });

  return { healthy: healthy, warning: warning, critical: critical, noData: noData, total: healthy + warning + critical + noData, worst: worst, alerts: alerts };
}
```

- [ ] **Step 4: Wire into the sources view load sequence**

In the `viewMode === 'sources'` block (line 484-498), add
`fetchSourcesHealth()` call after `fetchSourcesSummary()`:

Change:
```javascript
    await fetchSourcesSummary();
    await renderSourcesLanding();
```

To:
```javascript
    await fetchSourcesSummary();
    await fetchSourcesHealth();
    await renderSourcesLanding();
```

Also update the refresh interval to re-fetch health:

Change:
```javascript
    setInterval(async function() {
      await fetchSourcesSummary();
      renderSourcesLanding();
    }, 30000);
```

To:
```javascript
    setInterval(async function() {
      await fetchSourcesSummary();
      await fetchSourcesHealth();
      renderSourcesLanding();
    }, 30000);
```

- [ ] **Step 5: Manual test — verify health fetch**

Open the dashboard with a `dashboard-sources.json` pointing to a Worker
with Turso storage. Open browser DevTools Network tab. Confirm:
- `/storage/health-score?window_days=7` is fetched per source
- `_sourceHealth` is populated (inspect via console)
- No errors for sources without the endpoint

- [ ] **Step 6: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index-pages.html
git commit -m "feat(#87): add fleet health data fetching and breakdown computation"
```

---

## Batch 2: Fleet health card and alert banner

### Task 2: Fleet health card rendering

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index-pages.html`
  - Add CSS for fleet health card and alert banner (~line 69, in `<style>`)
  - Add `#fleet-health` DOM section (in `<body>`, before `#sources-landing`)
  - Add `renderFleetHealthCard()` function
  - Call it from `renderSourcesLanding()`

**Interfaces:**
- Consumes: `computeFleetBreakdown()` from Task 1
- Produces: `renderFleetHealthCard(breakdown)` — renders the fleet
  health card, alert banner, and breakdown row into `#fleet-health`

- [ ] **Step 1: Add CSS for fleet health card**

Insert after the `.rankings-table td.right` rule (line 69, before
`</style>`):

```css
.fleet-health { margin-bottom: 16px; }
.fleet-alert { border: 2px solid var(--yellow); border-radius: 8px; padding: 12px 16px; margin-bottom: 12px; background: rgba(245,158,11,0.05); }
.fleet-alert.has-critical { border-color: var(--red); background: rgba(239,68,68,0.05); }
.fleet-alert .alert-row { display: flex; align-items: center; gap: 8px; padding: 3px 0; font-size: 12px; }
.fleet-breakdown { display: flex; gap: 16px; align-items: center; font-size: 12px; padding: 8px 0; }
.fleet-breakdown .seg { display: flex; align-items: center; gap: 4px; }
.fleet-breakdown .dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; }
.fleet-breakdown .dot.green { background: var(--green); }
.fleet-breakdown .dot.yellow { background: var(--yellow); }
.fleet-breakdown .dot.red { background: var(--red); }
.fleet-breakdown .dot.grey { background: var(--grey); border: 1px solid var(--dim); }
.fleet-worst { font-size: 11px; color: var(--muted); padding: 4px 0; }
.health-badge { padding: 2px 6px; border-radius: 8px; font-size: 10px; font-weight: 700; display: inline-block; min-width: 28px; text-align: center; }
.health-badge.green { background: rgba(34,197,94,0.15); color: var(--green); }
.health-badge.yellow { background: rgba(245,158,11,0.15); color: var(--yellow); }
.health-badge.red { background: rgba(239,68,68,0.15); color: var(--red); }
.health-badge.grey { background: rgba(107,114,128,0.1); color: var(--muted); }
```

- [ ] **Step 2: Add fleet health DOM section**

Insert before `<div id="sources-landing" style="display:none">` (line 143):

```html
<div id="fleet-health" class="fleet-health" style="display:none"></div>
```

- [ ] **Step 3: Write `renderFleetHealthCard()`**

Insert after `computeFleetBreakdown()` (from Task 1):

```javascript
function renderFleetHealthCard(breakdown) {
  var el = document.getElementById('fleet-health');
  if (!isFederated() || breakdown.total === 0 || (breakdown.noData === breakdown.total)) {
    el.style.display = 'none';
    return;
  }
  el.style.display = '';

  var html = '';

  if (breakdown.alerts.length > 0) {
    var hasCritical = breakdown.critical > 0;
    html += '<div class="fleet-alert' + (hasCritical ? ' has-critical' : '') + '">';
    breakdown.alerts.forEach(function(a) {
      var badgeClass = a.tier === 'critical' ? 'red' : 'yellow';
      html += '<div class="alert-row">' +
        '<span class="hdot ' + (a.tier === 'critical' ? 'failure' : '') + '" style="' + (a.tier === 'warning' ? 'background:var(--yellow)' : '') + '"></span>' +
        '<strong>' + a.topologyId + '</strong>' +
        '<span class="source-tag">' + a.label + '</span>' +
        '<span class="health-badge ' + badgeClass + '">' + a.score + '</span>' +
        '</div>';
    });
    html += '</div>';
  }

  if (breakdown.total === breakdown.healthy && breakdown.noData === 0) {
    html += '<div class="fleet-breakdown"><span class="seg"><span class="dot green"></span> All ' + breakdown.total + ' pipelines healthy</span></div>';
  } else {
    html += '<div class="fleet-breakdown">';
    if (breakdown.healthy > 0) html += '<span class="seg"><span class="dot green"></span> ' + breakdown.healthy + ' healthy</span>';
    if (breakdown.warning > 0) html += '<span class="seg"><span class="dot yellow"></span> ' + breakdown.warning + ' warning</span>';
    if (breakdown.critical > 0) html += '<span class="seg"><span class="dot red"></span> ' + breakdown.critical + ' critical</span>';
    if (breakdown.noData > 0) html += '<span class="seg"><span class="dot grey"></span> ' + breakdown.noData + ' no data</span>';
    html += '</div>';
  }

  if (breakdown.worst && breakdown.worst.score < 80) {
    html += '<div class="fleet-worst">Worst: ' + breakdown.worst.topologyId + ' (' + breakdown.worst.label + ') — <span class="health-badge ' + healthTierClass(breakdown.worst.score) + '">' + breakdown.worst.score + '</span></div>';
  }

  el.innerHTML = html;
}

function healthTierClass(score) {
  if (score === null || score === undefined) return 'grey';
  if (score >= 80) return 'green';
  if (score >= 60) return 'yellow';
  return 'red';
}
```

- [ ] **Step 4: Call `renderFleetHealthCard()` from `renderSourcesLanding()`**

In `renderSourcesLanding()` (around line 294), after the existing
`document.getElementById('sources-landing').style.display = '';` line,
add:

```javascript
    var breakdown = computeFleetBreakdown();
    renderFleetHealthCard(breakdown);
```

- [ ] **Step 5: Manual test — verify fleet health card**

Open the dashboard with multiple sources configured. Verify:
- Fleet health card appears above source pills
- All-green fleet shows "All N pipelines healthy"
- Sources without Turso show "no data" count
- Alert banner appears when pipeline health < 80
- Critical alerts (< 60) show red border, warning shows yellow
- Single source: fleet health card is hidden

- [ ] **Step 6: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index-pages.html
git commit -m "feat(#87): fleet health card with alert banner and breakdown"
```

---

## Batch 3: Topology card enrichment and rankings health column

### Task 3: Topology card health badges and rankings table column

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index-pages.html`
  - Update topology card rendering in `renderSourcesLanding()` (~line 334)
  - Update `renderRankingsTable()` (~line 377) to add health column

**Interfaces:**
- Consumes: `_sourceHealth`, `healthTierClass()` from Tasks 1-2
- Produces: enriched topology cards with health badge + left border;
  rankings table with health score column

- [ ] **Step 1: Enrich topology cards with health badge and left border**

In `renderSourcesLanding()`, find the topology card rendering (the
`allTopos.map(function(item) {` block, around line 334). Replace the
card HTML template to add health badge and color-coded left border.

The existing card HTML starts with:
```javascript
return '<div class="card' + ...
```

Replace the full card return statement with:

```javascript
      var healthScore = health ? health.score : null;
      var hTier = healthTierClass(healthScore);
      var borderColor = { green: 'var(--green)', yellow: 'var(--yellow)', red: 'var(--red)', grey: 'var(--border)' }[hTier];

      return '<div class="card' + (stale ? ' source-card-unreachable' : '') + '" style="cursor:pointer;border-left:3px solid ' + borderColor + '" onclick="setHash({source:\'' + s.id + '\',topology:\'' + t.id + '\'})">' +
        '<div style="display:flex;align-items:center;gap:8px;margin-bottom:4px">' +
        '<span class="hdot ' + dotClass + '"></span>' +
        '<strong>' + t.id + '</strong>' +
        (stale ? '<span style="font-size:9px;color:var(--muted)">stale</span>' : '') +
        '<span class="health-badge ' + hTier + '" style="margin-left:auto">' + (healthScore !== null ? healthScore : '—') + '</span>' +
        '</div>' +
        '<div class="source-tag">' + s.label + '</div>' +
        (t.current ? '<div style="font-size:11px;color:var(--muted);margin-top:4px">Run #' + t.current.run_id + ' · ' + (total ? (ps.success || 0) + '/' + total + ' passed' : 'pending') + '</div>' : '<div style="font-size:11px;color:var(--muted);margin-top:4px">No builds</div>') +
        (t.current && t.current.started ? '<div style="font-size:9px;color:var(--dim);margin-top:2px">' + fmtAgoShort(t.current.started) + '</div>' : '') +
        '</div>';
```

This requires access to `health` (the source's health data) in the map
callback. Add at the start of the `allTopos.map` callback:

```javascript
var health = _sourceHealth[s.id] || null;
```

Also add a `fmtAgoShort()` helper (insert near `healthTierClass()`):

```javascript
function fmtAgoShort(iso) {
  if (!iso) return '';
  var s = Math.floor((Date.now() - new Date(iso).getTime()) / 1000);
  if (s < 60) return s + 's ago';
  if (s < 3600) return Math.floor(s / 60) + 'm ago';
  if (s < 86400) return Math.floor(s / 3600) + 'h ago';
  return Math.floor(s / 86400) + 'd ago';
}
```

- [ ] **Step 2: Add health column to rankings table**

In `renderRankingsTable()` (around line 377), add health score data
to each row and a Health column header.

In the rows computation, add health score lookup. Inside the
`_sources.forEach` → `data.topologies.forEach` callback, add:

```javascript
var sourceHealth = _sourceHealth[s.id];
var healthScore = sourceHealth ? sourceHealth.score : null;
```

Add `healthScore` to the row object:
```javascript
rows.push({ topology: t.id, source: s.label, passRate: passRate, avgDur: avgDur, flakyRate: flakyRate, trend: trend, healthScore: healthScore });
```

Change default sort to health score (worst first):
```javascript
rows.sort(function(a, b) { return (a.healthScore === null ? -1 : b.healthScore === null ? 1 : a.healthScore - b.healthScore); });
```

Update the table header — add Health after Source:
```javascript
var html = '<table class="rankings-table"><tr><th>Topology</th><th>Source</th><th class="right">Health</th><th class="right">Pass Rate</th><th class="right">Avg Duration</th><th class="right">Flaky/Build</th><th class="right">Trend</th></tr>';
```

Update each row — add health cell after source:
```javascript
var hColor = r.healthScore === null ? '' : healthTierClass(r.healthScore);
// Add after the source <td>:
'<td class="right"><span class="health-badge ' + hColor + '">' + (r.healthScore !== null ? r.healthScore : '—') + '</span></td>' +
```

- [ ] **Step 3: Manual test — verify enriched cards and rankings**

Open the dashboard with multiple sources. Verify:
- Topology cards show health badge in top-right corner
- Color-coded left border matches health tier
- "Last built" relative timestamp appears below run info
- Rankings table has Health column, sorted worst-first
- Sources without Turso show "—" in both cards and rankings

- [ ] **Step 4: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index-pages.html
git commit -m "feat(#87): topology card health badges and rankings health column"
```

---

## References

- [2026-12-07-fleet-index-page-design.md] — design spec this plan implements
- [scripts/backends/dashboard/cloudflare/index-pages.html] — sole file being modified
- [scripts/backends/turso/worker/src/index.js:251-364] — existing health score endpoint
- [scripts/backends/dashboard/cloudflare/dashboard-sources.example.json] — federation config
- [GitHub #87] — Pipeline fleet index page
- [GitHub #25] — Build health score (existing health system)
- [GitHub #95] — Multi-topology dashboard
- [GitHub #101] — Federated dashboard views
