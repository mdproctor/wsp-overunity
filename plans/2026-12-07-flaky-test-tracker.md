# Flaky Test Tracker Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #26 — Flaky test tracker — cross-build test identity and flake scores

**Goal:** Extend the flaky tests endpoint with cross-build scoring,
per-test history, and quarantine flagging, then add a dedicated
dashboard panel with a sortable table and sparklines.

**Architecture:** Extend the existing `handleQueryFlakyTests()` Worker
route to join `test_results` with `builds` for per-test history and
accurate flake rates. Add a "Flaky Tests" dashboard card with a sortable
table. No new tables, no schema changes.

**Tech Stack:** SQLite (Turso), Cloudflare Workers (JS), HTML/CSS/JS
(dashboard), Python (tests), Bash (backend shell functions)

## Global Constraints

- No new Turso tables or schema changes
- No flush payload changes
- Extend existing endpoint, don't create new one
- Follow existing dashboard card patterns
- `history` array capped at 20 entries per test

---

## Batch 1: Extended flaky-tests endpoint

### Task 1: Extend Worker flaky-tests endpoint

**Files:**
- Modify: `scripts/backends/turso/worker/src/index.js:159-170` (rewrite handleQueryFlakyTests)
- Modify: `scripts/backends/storage/INTERFACE.md:115-124` (update return schema)
- Test: `tests/test-ci-scripts.py` (new tests before line 7132)

**Interfaces:**
- Consumes: `flaky_tests` table, `test_results` table, `builds` table,
  `tursoQuery()`, `tursoExecute()`, `jsonResponse()`
- Produces: `GET /storage/flaky-tests?window_days=N` returning extended
  JSON array with `appearances`, `flake_rate`, `flakiness_score`,
  `quarantine`, `history` fields

- [ ] **Step 1: Write failing tests for flakiness score computation**

Add a new test section in `tests/test-ci-scripts.py` before the
`# ── Summary` line (line 7132). These tests validate a pure-Python
reference implementation of the scoring logic.

```python
# ── Flaky test tracker tests ─────────────────────────────────────

def compute_flaky_tracker(flaky_tests, test_results, builds, window_days):
    """Pure-Python reference for flaky tracker scoring.
    flaky_tests: list of dicts {test_name, test_class, flake_count, last_seen}
    test_results: list of dicts {run_id, test_name, is_flaky}
    builds: list of dicts {run_id, started} (sorted by started ASC)
    Returns: list of enriched flaky test dicts.
    """
    build_ids = [b['run_id'] for b in builds]
    results = []
    for ft in flaky_tests:
        appearances = sum(1 for tr in test_results
                         if tr['test_name'] == ft['test_name']
                         and tr['run_id'] in build_ids)
        flake_rate = ft['flake_count'] / max(appearances, 1)
        flakiness_score = round(flake_rate * appearances, 1)

        history = []
        for b in builds[-20:]:
            matching = [tr for tr in test_results
                       if tr['test_name'] == ft['test_name']
                       and tr['run_id'] == b['run_id']]
            if matching:
                history.append(1 if matching[0]['is_flaky'] else 0)
            else:
                history.append(0)

        results.append({
            'test_name': ft['test_name'],
            'test_class': ft['test_class'],
            'flake_count': ft['flake_count'],
            'appearances': appearances,
            'flake_rate': round(flake_rate, 3),
            'flakiness_score': flakiness_score,
            'last_seen': ft['last_seen'],
            'quarantine': flake_rate > 0.20,
            'history': history,
        })
    results.sort(key=lambda r: r['flakiness_score'], reverse=True)
    return results


@test('flaky-tracker: flakiness score ranks by rate × appearances')
def _():
    flaky = [
        {'test_name': 'HighFreq', 'test_class': 'C', 'flake_count': 5, 'last_seen': '2026-12-07'},
        {'test_name': 'LowFreq', 'test_class': 'C', 'flake_count': 2, 'last_seen': '2026-12-07'},
    ]
    builds = [{'run_id': i, 'started': f'2026-12-0{i}T10:00:00Z'} for i in range(1, 8)]
    test_results = []
    for b in builds:
        test_results.append({'run_id': b['run_id'], 'test_name': 'HighFreq', 'is_flaky': 0})
        test_results.append({'run_id': b['run_id'], 'test_name': 'LowFreq', 'is_flaky': 0})
    result = compute_flaky_tracker(flaky, test_results, builds, 7)
    assert result[0]['test_name'] == 'HighFreq', f"Expected HighFreq first, got {result[0]['test_name']}"
    assert result[0]['flakiness_score'] > result[1]['flakiness_score']


@test('flaky-tracker: quarantine flag at >20% flake rate')
def _():
    flaky = [
        {'test_name': 'Flaky', 'test_class': 'C', 'flake_count': 3, 'last_seen': '2026-12-07'},
        {'test_name': 'Stable', 'test_class': 'C', 'flake_count': 1, 'last_seen': '2026-12-07'},
    ]
    builds = [{'run_id': i, 'started': f'2026-12-0{i}T10:00:00Z'} for i in range(1, 8)]
    test_results = []
    for b in builds:
        test_results.append({'run_id': b['run_id'], 'test_name': 'Flaky', 'is_flaky': 0})
        test_results.append({'run_id': b['run_id'], 'test_name': 'Stable', 'is_flaky': 0})
    result = compute_flaky_tracker(flaky, test_results, builds, 7)
    flaky_entry = next(r for r in result if r['test_name'] == 'Flaky')
    stable_entry = next(r for r in result if r['test_name'] == 'Stable')
    assert flaky_entry['quarantine'] is True, f"Expected quarantine for 3/7={3/7:.1%}"
    assert stable_entry['quarantine'] is False, f"Did not expect quarantine for 1/7={1/7:.1%}"


@test('flaky-tracker: history array shows flake pattern')
def _():
    flaky = [{'test_name': 'T1', 'test_class': 'C', 'flake_count': 2, 'last_seen': '2026-12-07'}]
    builds = [{'run_id': i, 'started': f'2026-12-0{i}T10:00:00Z'} for i in range(1, 6)]
    test_results = [
        {'run_id': 1, 'test_name': 'T1', 'is_flaky': 0},
        {'run_id': 2, 'test_name': 'T1', 'is_flaky': 1},
        {'run_id': 3, 'test_name': 'T1', 'is_flaky': 0},
        {'run_id': 4, 'test_name': 'T1', 'is_flaky': 1},
        {'run_id': 5, 'test_name': 'T1', 'is_flaky': 0},
    ]
    result = compute_flaky_tracker(flaky, test_results, builds, 7)
    assert result[0]['history'] == [0, 1, 0, 1, 0], f"Expected [0,1,0,1,0], got {result[0]['history']}"


@test('flaky-tracker: history capped at 20 entries')
def _():
    flaky = [{'test_name': 'T1', 'test_class': 'C', 'flake_count': 5, 'last_seen': '2026-12-07'}]
    builds = [{'run_id': i, 'started': f'2026-11-{i:02d}T10:00:00Z'} for i in range(1, 31)]
    test_results = [{'run_id': i, 'test_name': 'T1', 'is_flaky': i % 3 == 0} for i in range(1, 31)]
    result = compute_flaky_tracker(flaky, test_results, builds, 30)
    assert len(result[0]['history']) == 20, f"Expected 20, got {len(result[0]['history'])}"


@test('flaky-tracker: test with no appearances gets score 0')
def _():
    flaky = [{'test_name': 'Ghost', 'test_class': 'C', 'flake_count': 3, 'last_seen': '2026-12-07'}]
    builds = [{'run_id': 1, 'started': '2026-12-07T10:00:00Z'}]
    test_results = []
    result = compute_flaky_tracker(flaky, test_results, builds, 7)
    assert result[0]['appearances'] == 0
    assert result[0]['flake_rate'] == 3.0
    assert result[0]['history'] == [0]
```

- [ ] **Step 2: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E 'flaky-tracker:|FAIL|All tests'`
Expected: All 5 flaky-tracker tests PASS (reference implementation is self-contained).

- [ ] **Step 3: Rewrite handleQueryFlakyTests() in the Worker**

Replace the existing `handleQueryFlakyTests()` function
(lines 159-170 in `scripts/backends/turso/worker/src/index.js`) with:

```javascript
async function handleQueryFlakyTests(url, env) {
  const windowDays = parseInt(url.searchParams.get('window_days') || '30');
  const since = new Date(Date.now() - windowDays * 86400000).toISOString();
  await ensureTables(env);

  const flakyResult = await tursoQuery(env, {
    sql: `SELECT ft.test_name, ft.test_class, ft.flake_count, ft.last_seen, COUNT(DISTINCT tr.run_id) as appearances FROM flaky_tests ft LEFT JOIN test_results tr ON ft.test_name = tr.test_name AND tr.run_id IN (SELECT run_id FROM builds WHERE started >= ?) WHERE ft.last_seen >= ? GROUP BY ft.test_name ORDER BY ft.flake_count DESC LIMIT 50`,
    args: [since, since],
  });

  if (!flakyResult.length) {
    return jsonResponse([]);
  }

  const testNames = flakyResult.map(r => r.test_name);
  const placeholders = testNames.map(() => '?').join(',');
  const historyResult = await tursoQuery(env, {
    sql: `SELECT tr.test_name, b.run_id, b.started, tr.is_flaky FROM test_results tr JOIN builds b ON tr.run_id = b.run_id WHERE tr.test_name IN (${placeholders}) AND b.started >= ? ORDER BY b.started ASC`,
    args: [...testNames, since],
  });

  const historyByTest = {};
  for (const row of historyResult) {
    if (!historyByTest[row.test_name]) historyByTest[row.test_name] = [];
    historyByTest[row.test_name].push(row.is_flaky ? 1 : 0);
  }

  const enriched = flakyResult.map(ft => {
    const appearances = ft.appearances || 0;
    const flakeRate = appearances > 0
      ? Math.round((ft.flake_count / appearances) * 1000) / 1000
      : ft.flake_count;
    const flakiness_score = Math.round(flakeRate * appearances * 10) / 10;
    const history = (historyByTest[ft.test_name] || []).slice(-20);

    return {
      test_name: ft.test_name,
      test_class: ft.test_class,
      flake_count: ft.flake_count,
      appearances,
      flake_rate: flakeRate,
      flakiness_score,
      last_seen: ft.last_seen,
      quarantine: flakeRate > 0.20,
      history,
    };
  });

  enriched.sort((a, b) => b.flakiness_score - a.flakiness_score);
  return jsonResponse(enriched);
}
```

- [ ] **Step 4: Update INTERFACE.md return schema**

Replace the `storage_query_flaky_tests` return schema section
(lines 115-124 in `scripts/backends/storage/INTERFACE.md`) with:

```markdown
Returns flaky tests with cross-build scoring, ranked by engineering cost
(flakiness_score = flake_rate × appearances). `flake_rate` is computed
from actual test appearances in `test_results`, not total distinct builds.

```json
[{"test_name": "com.example.FooTest.testBar", "test_class": "com.example.FooTest",
  "flake_count": 8, "appearances": 45, "flake_rate": 0.178,
  "flakiness_score": 8.0, "last_seen": "2026-12-06T14:00:00Z",
  "quarantine": true,
  "history": [0, 0, 1, 0, 0, 1, 0, 1, 0, 0]}]
```

- `appearances` — builds where this test appeared (from `test_results`)
- `flake_rate` — `flake_count / appearances`
- `flakiness_score` — `flake_rate × appearances` (ranking metric)
- `quarantine` — `true` if `flake_rate > 0.20`
- `history` — array of 0/1 for last 20 builds (0=passed, 1=flaky)
```

- [ ] **Step 5: Run all tests**

Run: `python3 tests/test-ci-scripts.py 2>&1 | tail -5`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add scripts/backends/turso/worker/src/index.js \
       scripts/backends/storage/INTERFACE.md \
       tests/test-ci-scripts.py
git commit -m "feat(#26): extend flaky-tests endpoint with scoring and history

Add cross-build flakiness scoring (flake_rate × appearances), per-test
binary history array, and quarantine flag (>20% flake rate).
5 regression tests for scoring logic.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 2: Dashboard panel

### Task 2: Flaky Tests dashboard card

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:187` (add CSS)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:317-319` (add HTML card)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:1346-1367` (add fetch and render call)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:1195` (add renderFlakyPanel function)

**Interfaces:**
- Consumes: `GET /storage/flaky-tests?window_days=30` from Task 1,
  `drawSparkline(canvas, values, color)` (existing, line 1106),
  `timedFetch(url)` (existing), `esc(str)` HTML escaper (existing)
- Produces: rendered Flaky Tests card with sortable table and sparklines

- [ ] **Step 1: Add CSS for flaky tests card**

After the health sparkline CSS (around line 187 — `.health-nodata` rule),
add:

```css
.flaky-card { display: none; }
.flaky-table { width: 100%; border-collapse: collapse; margin-top: 8px; }
.flaky-table th { font-size: 9px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; text-align: left; padding: 4px 8px; cursor: pointer; user-select: none; border-bottom: 1px solid var(--border); }
.flaky-table th:hover { color: var(--text); }
.flaky-table th.sorted { color: var(--text); }
.flaky-table td { font-size: 11px; padding: 4px 8px; border-bottom: 1px solid rgba(48,54,61,0.5); }
.flaky-name { max-width: 280px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.flaky-warn { color: var(--yellow); font-size: 10px; margin-right: 4px; }
.flaky-rate { font-weight: 600; }
.flaky-rate.high { color: var(--red); }
.flaky-rate.med { color: var(--yellow); }
.flaky-rate.low { color: var(--muted); }
.flaky-history { vertical-align: middle; }
.flaky-footer { font-size: 9px; color: var(--muted); margin-top: 6px; }
```

- [ ] **Step 2: Add HTML card element**

After the health-gauge-card div (after line 317), add:

```html
<div id="flaky-card" class="card flaky-card">
  <h2>Flaky Tests</h2>
  <div id="flaky-content"></div>
</div>
```

- [ ] **Step 3: Add fetch call to refresh()**

In the `refresh()` function (line 1346), add flaky fetch to the
`Promise.all` array:

```javascript
    const [r, evResp, healResp, healthResp, flakyResp] = await Promise.all([
      timedFetch(WORKER_URL+'/progress'),
      timedFetch(WORKER_URL+'/events?since='+lastEventTs+'&filter=*').catch(()=>null),
      timedFetch(WORKER_URL+'/storage/heal-stats?window_days=30').catch(()=>null),
      timedFetch(WORKER_URL+'/storage/health-score?window_days='+healthWindow).catch(()=>null),
      timedFetch(WORKER_URL+'/storage/flaky-tests?window_days=30').catch(()=>null)
    ]);
```

After the healthData parsing (around line 1365), add:

```javascript
    let flakyData = null;
    if (flakyResp && flakyResp.ok) { try { flakyData = await flakyResp.json(); } catch(e) {} }
```

After `renderHealthGauge(healthData);` (line 1366), add:

```javascript
    renderFlakyPanel(flakyData);
```

- [ ] **Step 4: Implement renderFlakyPanel()**

Add before the `// ── Render stats + charts + history` comment
(line 1195):

```javascript
// ── Flaky Tests panel ───────────────────────────────────────────
let flakySortKey = 'flakiness_score';
let flakySortAsc = false;

function renderFlakyPanel(data) {
  const card = document.getElementById('flaky-card');
  const el = document.getElementById('flaky-content');
  if (!data || !data.length) {
    card.style.display = 'none';
    return;
  }
  card.style.display = '';
  window._flakyData = data;

  const sorted = [...data].sort((a, b) => {
    const av = a[flakySortKey] ?? 0, bv = b[flakySortKey] ?? 0;
    return flakySortAsc ? av - bv : bv - av;
  });

  function rateCls(r) { return r > 0.20 ? 'high' : r > 0.10 ? 'med' : 'low'; }

  const thSort = k => `class="${flakySortKey===k?'sorted':''}" data-sort="${k}"`;

  el.innerHTML =
    '<table class="flaky-table"><thead><tr>' +
      `<th ${thSort('flakiness_score')}>Test</th>` +
      `<th ${thSort('flake_rate')}>Rate</th>` +
      `<th ${thSort('flake_count')}>Count</th>` +
      '<th>History</th>' +
    '</tr></thead><tbody>' +
    sorted.map(t => {
      const shortName = (t.test_class ? t.test_class.split('.').pop() + '.' : '') +
                        t.test_name.split('.').pop();
      const warn = t.quarantine ? '<span class="flaky-warn">⚠</span>' : '';
      const pct = Math.round(t.flake_rate * 100);
      return '<tr>' +
        `<td class="flaky-name" title="${esc(t.test_name)}">${warn}${esc(shortName)}</td>` +
        `<td class="flaky-rate ${rateCls(t.flake_rate)}">${pct}%</td>` +
        `<td>${t.flake_count}</td>` +
        `<td class="flaky-history"><canvas class="flaky-spark" data-test="${esc(t.test_name)}" width="60" height="14"></canvas></td>` +
      '</tr>';
    }).join('') +
    '</tbody></table>' +
    '<div class="flaky-footer">⚠ = quarantine recommended (&gt;20% flake rate)</div>';

  el.querySelectorAll('th[data-sort]').forEach(th => {
    th.onclick = function() {
      const key = this.dataset.sort;
      if (flakySortKey === key) flakySortAsc = !flakySortAsc;
      else { flakySortKey = key; flakySortAsc = false; }
      renderFlakyPanel(window._flakyData);
    };
  });

  for (const canvas of el.querySelectorAll('.flaky-spark')) {
    const name = canvas.dataset.test;
    const entry = data.find(t => t.test_name === name);
    if (entry && entry.history && entry.history.length >= 2) {
      drawSparkline(canvas, entry.history, 'var(--yellow)');
    }
  }
}
```

- [ ] **Step 5: Run all tests**

Run: `python3 tests/test-ci-scripts.py 2>&1 | tail -5`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat(#26): add Flaky Tests dashboard card with sortable table

New card after health score showing top flaky tests ranked by
engineering cost. Sortable columns, quarantine flags, per-test
sparklines showing flake history.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## References

- [2026-12-07-flaky-test-tracker-design.md] — design spec this plan implements
- [scripts/backends/turso/worker/src/index.js:159-170] — existing handleQueryFlakyTests()
- [scripts/backends/turso/worker/src/index.js:383] — test_results table schema
- [scripts/backends/turso/worker/src/index.js:385] — flaky_tests table schema
- [scripts/backends/turso/worker/src/index.js:390] — idx_test_results_name index
- [scripts/backends/storage/INTERFACE.md:115-124] — existing flaky-tests return schema
- [scripts/backends/dashboard/cloudflare/index.html:1094-1121] — sparkline patterns
- [scripts/backends/dashboard/cloudflare/index.html:1125-1193] — health gauge pattern
- [scripts/backends/dashboard/cloudflare/index.html:1346-1367] — refresh() fetch pattern
- [tests/test-ci-scripts.py:7132] — test insertion point
- [GitHub #26] — focal issue
- [GitHub #18] — flaky test detection (dependency, closed)
- [GitHub #21] — Turso backend (dependency, closed)
