# Heal Temporal Trends Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #107 — Heal effectiveness temporal trends
**Issue group:** #107

**Goal:** Add per-class daily repair_rate series to the heal-stats
endpoint and render inline sparklines on the dashboard.

**Architecture:** Extend `handleQueryHealStats()` in the Turso Worker
with a second SQL query that groups heal events by `(error_class, date)`.
Attach a `daily[]` array to each class entry in the response. Extract
the health-score sparkline drawing into a reusable `drawSparkline()`
function and add per-class sparklines + trend arrows to the heal panel.

**Tech Stack:** Cloudflare Worker (JavaScript), HTML/CSS/Canvas, Python
test harness

## Global Constraints

- Events-only days: the daily series omits days with zero events for a
  class (GROUP BY naturally excludes them)
- Sparkline threshold: 2+ data points required to render
- Trend arrow threshold: ±5% delta to show up/down (avoids noise)
- storage:none degradation: empty daily arrays, no sparklines

---

## Batch 1: Worker daily series + interface doc

### Task 1: Add daily series query to Worker heal-stats endpoint

**Files:**
- Modify: `scripts/backends/turso/worker/src/index.js:186-229`
- Modify: `scripts/backends/storage/INTERFACE.md:129-153`

**Interfaces:**
- Consumes: existing `handleQueryHealStats()` function, `tursoQuery()`,
  `builds` and `heal_events` tables
- Produces: extended heal-stats response with `daily[]` array per class
  entry: `{date: string, total: number, repaired: number,
  repair_rate: number}`

- [ ] **Step 1: Write failing test for daily series in response**

The Worker tests are manual (Cloudflare Worker, not in Python test suite).
Instead, write a structural test in `tests/test-ci-scripts.py` that
validates the response shape expectation. This test verifies the
interface contract — the Worker source must contain the daily series
query pattern.

Add this test after the existing "escalation suggestions cover all
remedy classes" test (around line 2088):

```python
@test('heal-stats: Worker heal-stats handler includes daily series query')
def _():
    worker_path = os.path.join(SCRIPTS, 'backends', 'turso', 'worker', 'src', 'index.js')
    content = open(worker_path).read()
    assert 'dailyMap' in content or 'daily_map' in content, \
        'handleQueryHealStats should build a dailyMap for per-class daily series'
    assert "SUBSTR(b.started, 1, 10)" in content or "slice(0, 10)" in content, \
        'daily series query should extract date from builds.started'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'heal-stats: Worker'`
Expected: FAIL — `dailyMap` not found in Worker source

- [ ] **Step 3: Implement daily series query in Worker**

In `scripts/backends/turso/worker/src/index.js`, inside
`handleQueryHealStats()`, after the existing `for (const row of
rateResult)` loop (line 226) and before `return jsonResponse(results)`,
add:

```javascript
  const dailyResult = await tursoQuery(env, {
    sql: `SELECT he.error_class, SUBSTR(b.started, 1, 10) as date, COUNT(*) as total, SUM(CASE WHEN he.remedy_succeeded = 1 THEN 1 ELSE 0 END) as repaired FROM heal_events he JOIN builds b ON he.run_id = b.run_id WHERE he.remedy_attempted = 1 AND b.started >= ? GROUP BY he.error_class, SUBSTR(b.started, 1, 10) ORDER BY he.error_class, date`,
    args: [since],
  });

  const dailyMap = {};
  for (const row of dailyResult) {
    if (!dailyMap[row.error_class]) dailyMap[row.error_class] = [];
    dailyMap[row.error_class].push({
      date: row.date,
      total: row.total,
      repaired: row.repaired,
      repair_rate: row.total > 0 ? Math.round((row.repaired / row.total) * 1000) / 1000 : 0,
    });
  }
```

Then modify the `results.push()` call inside the existing loop to add
the `daily` field. Change:

```javascript
    results.push({
      error_class: row.error_class,
      total: row.total,
      repaired: row.repaired,
      repair_rate: row.repair_rate,
      retry_success: row.retry_success,
      retry_success_rate: row.retry_success_rate,
      consecutive_failures: consecutiveFailures,
      warning,
    });
```

To:

```javascript
    results.push({
      error_class: row.error_class,
      total: row.total,
      repaired: row.repaired,
      repair_rate: row.repair_rate,
      retry_success: row.retry_success,
      retry_success_rate: row.retry_success_rate,
      consecutive_failures: consecutiveFailures,
      warning,
      daily: dailyMap[row.error_class] || [],
    });
```

**Important:** The `dailyResult` query and `dailyMap` construction must
be placed BEFORE the `for (const row of rateResult)` loop so `dailyMap`
is available when building results. Alternatively, place them after the
loop but before `return jsonResponse(results)`, then iterate `results`
to attach daily:

```javascript
  for (const r of results) {
    r.daily = dailyMap[r.error_class] || [];
  }
```

This second approach is cleaner — it doesn't modify the existing loop
structure.

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'heal-stats: Worker'`
Expected: PASS

- [ ] **Step 5: Update INTERFACE.md**

In `scripts/backends/storage/INTERFACE.md`, update the
`storage_query_heal_stats` response schema (around line 136-153).
Add `daily` to the example JSON and add a description after the
existing field documentation:

After the line `"suggestion": "Check GitHub Actions runner connectivity"}}]`
add `daily` to the first example object and add documentation:

Replace the first example object in the heal-stats schema:

```json
[{"error_class": "corrupt_jar", "total": 12, "repaired": 11,
  "repair_rate": 0.917, "retry_success": 10,
  "retry_success_rate": 0.909,
  "consecutive_failures": 0, "warning": null,
  "daily": [
    {"date": "2026-12-01", "total": 3, "repaired": 3, "repair_rate": 1.0},
    {"date": "2026-12-04", "total": 2, "repaired": 1, "repair_rate": 0.5}
  ]},
```

Add after the `suggestion` description line:

```
`daily` is a per-class array of `{date, total, repaired, repair_rate}`
entries for each day that had heal events for that class within the
window. Days with no events are omitted. Empty array if no events.
```

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (65+)

- [ ] **Step 7: Commit**

```bash
git add scripts/backends/turso/worker/src/index.js \
       scripts/backends/storage/INTERFACE.md \
       tests/test-ci-scripts.py
git commit -m "feat(#107): add daily series to heal-stats endpoint

Add per-class daily repair_rate series to the Worker's
handleQueryHealStats response. Groups heal events by
(error_class, date) via a JOIN query on builds.started.
Each class entry now includes a daily[] array with
events-only days. Refs #107"
```

## Batch 2: Dashboard sparklines + trend arrows

### Task 2: Extract drawSparkline helper and add heal sparklines

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:1140-1158`
  (extract sparkline helper)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:997-1071`
  (heal panel rendering)

**Interfaces:**
- Consumes: heal-stats response with `daily[]` per class (from Task 1)
- Produces: `drawSparkline(canvas, values, color)` reusable function;
  per-class sparkline canvases in heal panel

- [ ] **Step 1: Extract drawSparkline helper**

In `scripts/backends/dashboard/cloudflare/index.html`, find the
health-score sparkline drawing code (lines 1140-1158). Extract the
canvas drawing logic into a standalone function. Add it just before
the `renderHealthGauge` function (before line 1074):

```javascript
function drawSparkline(canvas, values, color) {
  if (!canvas || values.length < 2) return;
  const ctx = canvas.getContext('2d');
  const mn = Math.min(...values) - 0.05, mx = Math.max(...values) + 0.05;
  const w = canvas.width, h = canvas.height;
  ctx.clearRect(0, 0, w, h);
  ctx.beginPath();
  ctx.strokeStyle = color;
  ctx.lineWidth = 1.5;
  values.forEach((v, i) => {
    const x = (i / (values.length - 1)) * w;
    const y = h - ((v - mn) / (mx - mn)) * h;
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  });
  ctx.stroke();
}
```

Then replace the inline drawing in `renderHealthGauge` (lines 1140-1158)
with a call to the new helper:

Replace:
```javascript
  if (daily.length >= 5) {
    const canvas = document.getElementById('health-spark');
    if (canvas) {
      const ctx = canvas.getContext('2d');
      const scores = daily.map(d => d.score);
      const mn = Math.min(...scores)-5, mx = Math.max(...scores)+5;
      const w = canvas.width, h = canvas.height;
      ctx.clearRect(0,0,w,h);
      ctx.beginPath();
      ctx.strokeStyle = color;
      ctx.lineWidth = 1.5;
      scores.forEach((s,i) => {
        const x = (i/(scores.length-1))*w;
        const y = h-((s-mn)/(mx-mn))*h;
        i===0?ctx.moveTo(x,y):ctx.lineTo(x,y);
      });
      ctx.stroke();
    }
  }
```

With:
```javascript
  if (daily.length >= 5) {
    drawSparkline(document.getElementById('health-spark'), daily.map(d => d.score), color);
  }
```

Note: the health sparkline used `mn = min-5, mx = max+5` (integer score
padding) while the new helper uses `mn = min-0.05, mx = max+0.05`
(ratio padding). For the health sparkline, the padding is handled by
the value range (scores 0-100), so the smaller padding in the helper
still produces good visuals. If needed, add an optional `padding`
parameter to `drawSparkline`.

- [ ] **Step 2: Verify health sparkline still renders**

This is a manual check — load the dashboard and confirm the health-score
sparkline still draws correctly after the refactor.

- [ ] **Step 3: Add CSS for heal sparklines and trend indicators**

Find the existing `.heal-warn-badge` CSS rules in the `<style>` section
and add after them:

```css
.heal-sparkline { margin-left: 6px; vertical-align: middle; }
.heal-trend { font-size: 11px; margin-left: 4px; display: inline; }
.heal-trend .up { color: var(--green); }
.heal-trend .down { color: var(--red); }
.heal-trend .flat { color: var(--muted); }
```

- [ ] **Step 4: Add sparklines and trend arrows to heal bar rendering**

In `renderHealPanel()`, the bar rendering loop is at line 1038-1048.
Build a lookup map from the heal-stats response `daily` arrays, then
modify the bar HTML to include sparklines and trend arrows.

First, before the `for (const [cls, data] of sorted)` loop, build
the daily lookup from the heal-stats response. The `healStatsResp`
parameter already carries the full response. Add:

```javascript
  const dailyByClass = {};
  if (healStatsResp && Array.isArray(healStatsResp)) {
    for (const r of healStatsResp) {
      if (r.daily && r.daily.length > 0) dailyByClass[r.error_class] = r.daily;
    }
  }
```

Then modify the bar HTML construction (line 1048). After the existing
`${badge}` in the template literal, add sparkline canvas and trend
arrow:

```javascript
    const daily = dailyByClass[cls] || [];
    let sparkHtml = '';
    if (daily.length >= 2) {
      const recent = daily[daily.length - 1].repair_rate;
      const prev = daily[0].repair_rate;
      const delta = recent - prev;
      const arrow = delta > 0.05 ? '↑' : delta < -0.05 ? '↓' : '→';
      const trendCls = delta > 0.05 ? 'up' : delta < -0.05 ? 'down' : 'flat';
      sparkHtml = `<canvas class="heal-sparkline" data-class="${esc(cls)}" width="40" height="14"></canvas><span class="heal-trend"><span class="${trendCls}">${arrow}</span></span>`;
    }
    barsHtml += `<div class="heal-bar-row"><span class="heal-bar-label">${esc(cls)}</span><div class="heal-bar-track"><div class="heal-bar-fill" style="width:${barW}%;background:${barColor}"></div></div><span class="heal-bar-value">${data.total} · ${pct}%</span>${badge}${sparkHtml}</div>`;
```

Then after `el.innerHTML = ...` (line 1051), add sparkline drawing:

```javascript
  for (const canvas of el.querySelectorAll('.heal-sparkline')) {
    const cls = canvas.dataset.class;
    const daily = dailyByClass[cls];
    if (daily) {
      const rates = daily.map(d => d.repair_rate);
      const lastRate = rates[rates.length - 1];
      const sparkColor = lastRate >= 0.7 ? 'var(--green)' : lastRate >= 0.5 ? 'var(--yellow)' : 'var(--red)';
      drawSparkline(canvas, rates, sparkColor);
    }
  }
```

Place this code right after the `el.innerHTML = ...` assignment (after
line 1070 in the current source), before the closing `}` of
`renderHealPanel`.

- [ ] **Step 5: Verify dashboard rendering**

Manual check:
1. Load dashboard with heal-stats data containing daily arrays
2. Confirm sparklines appear next to bars with 2+ daily entries
3. Confirm no sparkline for bars with 0-1 daily entries
4. Confirm trend arrows show correct direction (up/down/flat)
5. Confirm health-score sparkline still renders correctly

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 7: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat(#107): per-class heal sparklines + trend arrows

Extract drawSparkline() helper from health-score sparkline.
Add per-class inline sparklines and trend direction arrows
to the heal effectiveness panel bar rows. Sparklines render
for classes with 2+ daily data points. Color follows rate
thresholds (green ≥70%, yellow ≥50%, red below). Refs #107"
```

## References

- [2026-12-07-heal-temporal-trends-design.md] — design spec this plan implements
- [scripts/backends/turso/worker/src/index.js:186-229] — existing handleQueryHealStats
- [scripts/backends/turso/worker/src/index.js:321-334] — health-score daily series pattern
- [scripts/backends/dashboard/cloudflare/index.html:997-1071] — existing heal panel rendering
- [scripts/backends/dashboard/cloudflare/index.html:1140-1158] — existing health sparkline drawing
- [scripts/backends/storage/INTERFACE.md:129-153] — existing heal-stats response schema
- [tests/test-ci-scripts.py:2048-2088] — existing escalation divergence test pattern
- [GitHub #107] — focal issue
- [GitHub #19] — parent issue (heal feedback loop)
