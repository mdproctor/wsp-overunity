# Healing Effectiveness Feedback Loop Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #19 — Healing effectiveness feedback loop
**Issue group:** #19

**Goal:** When a remedy is chronically ineffective, surface warnings
on the dashboard and optionally during builds, with actionable
escalation suggestions.

**Architecture:** Extend the existing heal-stats Worker endpoint
with threshold evaluation, consecutive-failure detection, and a
static escalation suggestion map. Fix the `remedy_succeeded` data
pipeline gap in `assemble-storage-payload.py`. Add warning badges
and banners to the dashboard heal panel. Add opt-in build-time
`::warning::` annotations via config.

**Tech Stack:** Python (assemble-storage-payload, read-config, tests),
JavaScript (Turso Worker), HTML/CSS/JS (dashboard), Bash
(run-with-progress, build-level), YAML (reactor, build-level, config)

## Global Constraints

- All changes must pass the existing 65+ test suite (`python3 tests/test-ci-scripts.py`)
- Worker changes must be backward-compatible (existing dashboard JS must still work with the extended response)
- Config changes must have defaults that maintain current behavior (no breaking change for existing consumers)
- Dashboard threshold defaults (0.7 rate, 3 consecutive) are hardcoded in the Worker; overunity.yaml config affects build-time only

---

## Batch 1: Data pipeline fix + config

Fixes the `remedy_succeeded` mapping gap so the Worker receives correct
heal outcomes. Adds config parsing for the new `healing` section.
After this batch, correct data flows to storage and the new env vars
are available.

### Task 1: Fix remedy_succeeded mapping in assemble-storage-payload.py

**Files:**
- Modify: `scripts/assemble-storage-payload.py:134-136`
- Modify: `tests/test-ci-scripts.py` (add test near line 2727)
- Create: `tests/fixtures/sample-progress-heal-events.json`

**Interfaces:**
- Consumes: phase progress JSON with `heal_events[].retry_outcome` field
- Produces: flush payload with correct `heal_events[].remedy_succeeded` (0 or 1)

- [ ] **Step 1: Create test fixture with structured heal_events**

Create a progress fixture where a phase has `heal_events` with
`retry_outcome` but no `remedy_succeeded` — the gap this fix addresses.

```bash
# Write to tests/fixtures/sample-progress-heal-events.json
```

```json
{
  "current": {
    "run_id": 99999,
    "repo": "myorg/myrepo",
    "commit": "def5678",
    "branch": "main",
    "started": "2026-12-01T10:00:00Z",
    "phases": [
      {
        "name": "engine",
        "status": "success",
        "duration_s": 120,
        "tests_run": 50,
        "tests_failed": 0,
        "tests_flaky": 0,
        "tests_skipped": 0,
        "heal_events": [
          {
            "error_class": "corrupt_jar",
            "detected": true,
            "pattern_matched": "invalid LOC header",
            "remedy": "clear_corrupt_jars",
            "remedy_attempted": true,
            "retry_outcome": "success"
          },
          {
            "error_class": "network",
            "detected": true,
            "pattern_matched": "Connection reset",
            "remedy": "clear_resolution_cache",
            "remedy_attempted": true,
            "retry_outcome": "failure"
          }
        ]
      }
    ]
  }
}
```

- [ ] **Step 2: Write the failing test**

Add to `tests/test-ci-scripts.py` after the existing
`assemble-payload: extracts heal events` test (near line 2728):

```python
SAMPLE_PROGRESS_HEAL = os.path.join(SCRIPT_DIR, 'fixtures', 'sample-progress-heal-events.json')

@test('assemble-payload: maps retry_outcome to remedy_succeeded')
def _():
    result = subprocess.run(
        ['python3', ASSEMBLE_PAYLOAD, '--progress', SAMPLE_PROGRESS_HEAL,
         '--finished', '2026-12-01T10:02:00Z'],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'Failed: {result.stderr}'
    payload = json.loads(result.stdout)
    events = payload['heal_events']
    assert len(events) == 2, f'expected 2 heal events, got {len(events)}'
    corrupt = [e for e in events if e['error_class'] == 'corrupt_jar'][0]
    network = [e for e in events if e['error_class'] == 'network'][0]
    assert corrupt['remedy_succeeded'] == 1, \
        f'corrupt_jar should map success to 1, got {corrupt.get("remedy_succeeded")}'
    assert network['remedy_succeeded'] == 0, \
        f'network should map failure to 0, got {network.get("remedy_succeeded")}'
```

- [ ] **Step 3: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'maps retry_outcome'`
Expected: FAIL — `remedy_succeeded` is not being mapped

- [ ] **Step 4: Implement the fix**

In `scripts/assemble-storage-payload.py`, replace the existing
`phase_heal_events` block (lines 134-136):

```python
        phase_heal_events = p.get('heal_events', [])
        if phase_heal_events:
            all_heal_events.extend(phase_heal_events)
```

With:

```python
        phase_heal_events = p.get('heal_events', [])
        if phase_heal_events:
            for evt in phase_heal_events:
                if 'remedy_succeeded' not in evt and 'retry_outcome' in evt:
                    evt['remedy_succeeded'] = 1 if evt['retry_outcome'] == 'success' else 0
            all_heal_events.extend(phase_heal_events)
```

- [ ] **Step 5: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'maps retry_outcome'`
Expected: PASS

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All existing tests pass (backward compatible)

- [ ] **Step 7: Commit**

```bash
git add scripts/assemble-storage-payload.py tests/test-ci-scripts.py tests/fixtures/sample-progress-heal-events.json
git commit -m "fix(#19): map retry_outcome to remedy_succeeded in storage payload

Structured heal events carried retry_outcome but not remedy_succeeded.
The Worker inserted remedy_succeeded ?? 0, making all events look like
failures. This fix maps the field in assemble-storage-payload.py.

Refs #19

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Add healing config to read-config.py and propagate through workflow

**Files:**
- Modify: `scripts/read-config.py:68` (add healing section parsing)
- Modify: `.github/workflows/build-level.yml:83-88` (propagate env vars)
- Modify: `tests/test-ci-scripts.py` (add config tests near line 5685)

**Interfaces:**
- Consumes: `overunity.yaml` with optional `healing:` section
- Produces: env vars `OVERUNITY_HEAL_BUILD_WARNINGS`, `OVERUNITY_HEAL_WARN_THRESHOLD`, `OVERUNITY_HEAL_CONSEC_FAILURES`

- [ ] **Step 1: Write failing tests for healing config defaults**

Add to `tests/test-ci-scripts.py` after the existing
`read-config: partial health config uses defaults` test (near line 5705):

```python
@test('read-config: healing defaults when section absent')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        f.write('org: testorg\nbuild:\n  provider: maven\n')
        path = f.name
    try:
        result = subprocess.run(
            [sys.executable, READ_CONFIG, '--config', path, '--json'],
            capture_output=True, text=True
        )
        assert result.returncode == 0, result.stderr
        config = json.loads(result.stdout)
        assert config['OVERUNITY_HEAL_BUILD_WARNINGS'] == 'false', \
            f'expected false, got {config.get("OVERUNITY_HEAL_BUILD_WARNINGS")}'
        assert config['OVERUNITY_HEAL_WARN_THRESHOLD'] == '0.7', \
            f'expected 0.7, got {config.get("OVERUNITY_HEAL_WARN_THRESHOLD")}'
        assert config['OVERUNITY_HEAL_CONSEC_FAILURES'] == '3', \
            f'expected 3, got {config.get("OVERUNITY_HEAL_CONSEC_FAILURES")}'
    finally:
        os.unlink(path)

@test('read-config: healing config parsed')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        f.write('org: testorg\nbuild:\n  provider: maven\nhealing:\n  build-time-warnings: true\n  warn-threshold: 0.5\n  consecutive-failures: 5\n')
        path = f.name
    try:
        result = subprocess.run(
            [sys.executable, READ_CONFIG, '--config', path, '--json'],
            capture_output=True, text=True
        )
        assert result.returncode == 0, result.stderr
        config = json.loads(result.stdout)
        assert config['OVERUNITY_HEAL_BUILD_WARNINGS'] == 'true', \
            f'expected true, got {config.get("OVERUNITY_HEAL_BUILD_WARNINGS")}'
        assert config['OVERUNITY_HEAL_WARN_THRESHOLD'] == '0.5', \
            f'expected 0.5, got {config.get("OVERUNITY_HEAL_WARN_THRESHOLD")}'
        assert config['OVERUNITY_HEAL_CONSEC_FAILURES'] == '5', \
            f'expected 5, got {config.get("OVERUNITY_HEAL_CONSEC_FAILURES")}'
    finally:
        os.unlink(path)
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'healing'`
Expected: FAIL — keys not in output

- [ ] **Step 3: Implement config parsing**

In `scripts/read-config.py`, add after line 68 (`health = raw.get('health', {})`):

```python
    healing = raw.get('healing', {})
```

Then add to the return dict (after the `OVERUNITY_HEALTH_THRESHOLDS` line,
~line 129):

```python
        'OVERUNITY_HEAL_BUILD_WARNINGS': str(healing.get('build-time-warnings', False)).lower(),
        'OVERUNITY_HEAL_WARN_THRESHOLD': str(healing.get('warn-threshold', 0.7)),
        'OVERUNITY_HEAL_CONSEC_FAILURES': str(healing.get('consecutive-failures', 3)),
```

- [ ] **Step 4: Propagate env vars in build-level.yml**

In `.github/workflows/build-level.yml`, in the `Unpack config` step's
Python block (lines 83-88), add after the `OVERUNITY_EVENTS_BACKEND` line:

```python
              f.write(f"OVERUNITY_STORAGE_URL={config.get('storage-url', '')}\n")
              f.write(f"OVERUNITY_HEAL_BUILD_WARNINGS={config.get('OVERUNITY_HEAL_BUILD_WARNINGS', 'false')}\n")
              f.write(f"OVERUNITY_HEAL_WARN_THRESHOLD={config.get('OVERUNITY_HEAL_WARN_THRESHOLD', '0.7')}\n")
              f.write(f"OVERUNITY_HEAL_CONSEC_FAILURES={config.get('OVERUNITY_HEAL_CONSEC_FAILURES', '3')}\n")
              f.write(f"OVERUNITY_HEALTH_WINDOW={config.get('OVERUNITY_HEALTH_WINDOW', '7')}\n")
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'healing'`
Expected: PASS

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 7: Commit**

```bash
git add scripts/read-config.py .github/workflows/build-level.yml tests/test-ci-scripts.py
git commit -m "feat(#19): add healing config section to read-config.py

New overunity.yaml keys: healing.build-time-warnings (default false),
healing.warn-threshold (default 0.7), healing.consecutive-failures
(default 3). Env vars propagated through build-level.yml.

Refs #19

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 2: Worker heal-stats extension

Extends the Turso Worker to evaluate thresholds, detect consecutive
failures, and return warnings with escalation suggestions. After this
batch, the Worker API is complete and ready for dashboard and build-time
consumers.

### Task 3: Extend handleQueryHealStats with threshold evaluation and warnings

**Files:**
- Modify: `scripts/backends/turso/worker/src/index.js:172-183`
- Modify: `scripts/backends/storage/INTERFACE.md:126-134`

**Interfaces:**
- Consumes: `heal_events` table with `error_class`, `remedy_attempted`, `remedy_succeeded`, `id`; `builds` table with `started`
- Produces: Extended JSON response array with `consecutive_failures`, `warning` fields per class

- [ ] **Step 1: Add ESCALATION_SUGGESTIONS constant**

Add before `handleQueryHealStats` in `scripts/backends/turso/worker/src/index.js`:

```javascript
const ESCALATION_SUGGESTIONS = {
  corrupt_jar: 'Consider clearing your local Maven/Gradle cache',
  cdn_resolution: 'CDN may be down — check Maven Central status',
  network: 'Check GitHub Actions runner connectivity',
  oom: 'Consider increasing runner memory or reducing parallel forks',
  disk_full: 'Consider clearing build output directories or using a larger runner',
  lock_contention: 'Check for concurrent builds sharing the same workspace',
  tls_certificate: 'Check corporate proxy or runner TLS configuration',
  rate_limited: 'Reduce build concurrency or add API token rotation',
  docker_failure: 'Check Docker daemon health and available disk space',
  git_corruption: 'Consider a fresh clone of the repository',
  corrupt_jandex: 'Consider clearing Jandex indexes from your local cache',
};
```

- [ ] **Step 2: Rewrite handleQueryHealStats**

Replace the existing `handleQueryHealStats` function (lines 172-183)
with the extended version. The key changes:
- Accept `threshold` and `consec` query params
- Filter to `remedy_attempted = 1` to exclude detect-only classes
- Run a consecutive failure subquery per class
- Attach warning object when threshold breached

```javascript
async function handleQueryHealStats(url, env) {
  const windowDays = parseInt(url.searchParams.get('window_days') || '30');
  const threshold = parseFloat(url.searchParams.get('threshold') || '0.7');
  const consec = parseInt(url.searchParams.get('consec') || '3');
  const since = new Date(Date.now() - windowDays * 86400000).toISOString();
  await ensureTables(env);

  const rateResult = await tursoQuery(env, {
    sql: `SELECT error_class,
      COUNT(*) as total,
      SUM(CASE WHEN remedy_succeeded = 1 THEN 1 ELSE 0 END) as repaired,
      CAST(SUM(CASE WHEN remedy_succeeded = 1 THEN 1 ELSE 0 END) AS REAL) / COUNT(*) as repair_rate,
      SUM(CASE WHEN remedy_succeeded = 1 THEN 1 ELSE 0 END) as retry_success,
      CASE WHEN SUM(CASE WHEN remedy_attempted = 1 THEN 1 ELSE 0 END) > 0
        THEN CAST(SUM(CASE WHEN remedy_succeeded = 1 THEN 1 ELSE 0 END) AS REAL) / SUM(CASE WHEN remedy_attempted = 1 THEN 1 ELSE 0 END)
        ELSE 0 END as retry_success_rate
    FROM heal_events
    WHERE remedy_attempted = 1
      AND run_id IN (SELECT run_id FROM builds WHERE started >= ?)
    GROUP BY error_class
    ORDER BY total DESC`,
    args: [since],
  });

  const results = [];
  for (const row of rateResult) {
    let consecutiveFailures = 0;
    if (row.total > 0) {
      const streakResult = await tursoQuery(env, {
        sql: `SELECT COUNT(*) as streak FROM heal_events
          WHERE error_class = ?
            AND remedy_attempted = 1
            AND remedy_succeeded = 0
            AND run_id IN (SELECT run_id FROM builds WHERE started >= ?)
            AND id > COALESCE(
              (SELECT MAX(id) FROM heal_events
               WHERE error_class = ?
                 AND remedy_attempted = 1
                 AND remedy_succeeded = 1
                 AND run_id IN (SELECT run_id FROM builds WHERE started >= ?)),
              0
            )`,
        args: [row.error_class, since, row.error_class, since],
      });
      consecutiveFailures = streakResult[0]?.streak || 0;
    }

    let warning = null;
    if (row.repair_rate < threshold) {
      warning = {
        trigger: 'rate',
        suggestion: ESCALATION_SUGGESTIONS[row.error_class] || null,
      };
    } else if (consecutiveFailures >= consec) {
      warning = {
        trigger: 'consecutive',
        suggestion: ESCALATION_SUGGESTIONS[row.error_class] || null,
      };
    }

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
  }

  return jsonResponse(results);
}
```

- [ ] **Step 3: Update INTERFACE.md**

Update `scripts/backends/storage/INTERFACE.md` to document the new
query parameters and extended response format. Add after the existing
`storage_query_heal_stats` section:

Add `threshold` and `consec` params to the function signature doc.
Update the response schema to include `consecutive_failures` and
`warning` fields.

- [ ] **Step 4: Verify backward compatibility**

The existing dashboard JS calls `/storage/heal-stats?window_days=30`
without threshold or consec params. The new defaults (0.7, 3) must
produce the same `error_class`, `total`, `repaired`, `repair_rate`,
`retry_success`, `retry_success_rate` fields. The new
`consecutive_failures` and `warning` fields are additive.

Verify: existing `aggregateHealStats()` in `index.html:915` reads
only `error_class`, `total`, `repaired` from the Turso response —
the new fields won't break it.

- [ ] **Step 5: Commit**

```bash
git add scripts/backends/turso/worker/src/index.js scripts/backends/storage/INTERFACE.md
git commit -m "feat(#19): extend heal-stats with threshold evaluation and warnings

New query params: threshold (default 0.7), consec (default 3).
Response includes consecutive_failures and warning per class.
ESCALATION_SUGGESTIONS constant maps error classes to actionable text.
Filters to remedy_attempted=1 to exclude detect-only classes.

Refs #19

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 3: Dashboard warnings + build-time annotations

Adds the warning badges and banner to the dashboard heal panel.
Adds opt-in build-time annotations. After this batch, the full
feedback loop is functional.

### Task 4: Dashboard warning badges and banner

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:113-130` (CSS)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:989-1028` (renderHealPanel)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:915-957` (aggregateHealStats)

**Interfaces:**
- Consumes: `/storage/heal-stats` response with `warning` field per class
- Produces: Visual warning badges and banner in the heal panel

- [ ] **Step 1: Add CSS for warning badges and banner**

Add after the existing `.heal-stats` rule (~line 129) in the `<style>`
block:

```css
.heal-warn-banner { background: rgba(245,158,11,0.1); border: 1px solid var(--yellow); border-radius: 6px; padding: 10px 12px; margin-bottom: 10px; }
.heal-warn-banner.consec { border-color: var(--red); background: rgba(239,68,68,0.1); }
.heal-warn-item { display: flex; align-items: center; gap: 8px; font-size: 11px; margin-bottom: 4px; }
.heal-warn-item:last-child { margin-bottom: 0; }
.heal-warn-icon { font-size: 14px; }
.heal-warn-badge { padding: 1px 6px; border-radius: 8px; font-size: 9px; font-weight: 600; margin-left: 4px; }
.heal-warn-badge.rate { background: rgba(245,158,11,0.2); color: var(--yellow); }
.heal-warn-badge.consec { background: rgba(239,68,68,0.2); color: var(--red); }
```

- [ ] **Step 2: Update renderHealPanel to show warnings**

Modify the `renderHealPanel` function. The key changes:

a) Accept warnings from the heal-stats response:

```javascript
function renderHealPanel(healStatsResp, hist) {
  const panel = document.getElementById('heal-panel');
  const el = document.getElementById('heal-content');
  const stats = aggregateHealStats(healStatsResp, hist);
  const { byClass, totalHealed, totalFailed, totalUnknown, meanRepairMs } = stats;

  if (totalHealed + totalFailed === 0) { panel.style.display = 'none'; return; }
  panel.style.display = '';

  // Extract warnings from Turso response
  const warnings = [];
  if (healStatsResp && Array.isArray(healStatsResp)) {
    for (const r of healStatsResp) {
      if (r.warning) {
        warnings.push({ error_class: r.error_class, repair_rate: r.repair_rate, ...r.warning });
      }
    }
  } else {
    // storage:none fallback — compute rate-based warnings client-side
    for (const [cls, data] of Object.entries(byClass)) {
      const rate = data.total > 0 ? data.succeeded / data.total : 1;
      if (rate < 0.7) {
        warnings.push({ error_class: cls, repair_rate: rate, trigger: 'rate', suggestion: null });
      }
    }
  }
```

b) Build warning banner HTML before the donut:

```javascript
  let bannerHtml = '';
  if (warnings.length > 0) {
    const isConsec = warnings.some(w => w.trigger === 'consecutive');
    bannerHtml = `<div class="heal-warn-banner${isConsec ? ' consec' : ''}">`;
    for (const w of warnings) {
      const pct = w.repair_rate != null ? Math.round(w.repair_rate * 100) : '?';
      const trigLabel = w.trigger === 'consecutive' ? 'consecutive failures' : `${pct}% (threshold: 70%)`;
      const suggestion = w.suggestion ? ` — ${esc(w.suggestion)}` : '';
      bannerHtml += `<div class="heal-warn-item"><span class="heal-warn-icon">⚠</span><span><strong>${esc(w.error_class)}</strong> healing: ${trigLabel}${suggestion}</span></div>`;
    }
    bannerHtml += '</div>';
  }
```

c) Add badge to degraded bars:

```javascript
  const warningSet = new Set(warnings.map(w => w.error_class));
  const warningMap = Object.fromEntries(warnings.map(w => [w.error_class, w]));

  const sorted = Object.entries(byClass).sort((a, b) => b[1].total - a[1].total);
  const maxCount = sorted.length > 0 ? sorted[0][1].total : 1;

  let barsHtml = '';
  for (const [cls, data] of sorted) {
    const pct = data.total > 0 ? Math.round(data.succeeded / data.total * 100) : 0;
    const barW = Math.round(data.total / maxCount * 100);
    const barColor = pct >= 80 ? 'var(--green)' : pct >= 50 ? 'var(--yellow)' : 'var(--red)';
    let badge = '';
    if (warningSet.has(cls)) {
      const w = warningMap[cls];
      const badgeCls = w.trigger === 'consecutive' ? 'consec' : 'rate';
      badge = ` <span class="heal-warn-badge ${badgeCls}">⚠ ${pct}%</span>`;
    }
    barsHtml += `<div class="heal-bar-row"><span class="heal-bar-label">${esc(cls)}</span><div class="heal-bar-track"><div class="heal-bar-fill" style="width:${barW}%;background:${barColor}"></div></div><span class="heal-bar-value">${data.total} · ${pct}%${badge}</span></div>`;
  }
```

d) Insert banner before donut in the innerHTML:

```javascript
  el.innerHTML =
    bannerHtml +
    '<div class="heal-panel">' +
    // ... rest unchanged
```

- [ ] **Step 3: Verify the dashboard renders correctly**

Start a local server and load the dashboard with mock data. Verify:
- Warning banner appears when classes are below threshold
- Badge appears on degraded bars
- No visual regression when no warnings present
- storage:none fallback computes client-side warnings

- [ ] **Step 4: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat(#19): dashboard warning badges and banner for degraded healing

Shows ⚠ badge on per-class bars when heal rate is below threshold.
Banner at top of heal panel with escalation suggestion text.
Client-side fallback for storage:none (rate-based only, no suggestions).

Refs #19

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 5: Build-time annotations + divergence test + docs

**Files:**
- Modify: `scripts/run-with-progress.sh:507-509`
- Modify: `tests/test-ci-scripts.py` (add divergence test near line 2050)
- Modify: `docs/configuration.md:155-166` (add healing section)

**Interfaces:**
- Consumes: `OVERUNITY_HEAL_BUILD_WARNINGS`, `OVERUNITY_STORAGE_URL`,
  `OVERUNITY_HEALTH_WINDOW`, `OVERUNITY_HEAL_WARN_THRESHOLD`,
  `OVERUNITY_HEAL_CONSEC_FAILURES` env vars; `/storage/heal-stats` API
- Produces: `::warning::` GitHub Actions annotations

- [ ] **Step 1: Write divergence detection test**

Add to `tests/test-ci-scripts.py` after the existing healing-rules
tests (near line 2050):

```python
@test('healing-rules: escalation suggestions cover all remedy classes')
def _():
    result = subprocess.run(
        ['bash', '-c', RWP_FUNCTIONS + '\nuniversal_healing_rules'],
        capture_output=True, text=True
    )
    assert result.returncode == 0, result.stderr
    universal_classes = set()
    for line in result.stdout.strip().split('\n'):
        parts = line.split('\t')
        if len(parts) >= 3 and parts[2]:
            universal_classes.add(parts[0])

    provider_classes = set()
    for provider_dir in ['maven', 'npm', 'gradle', 'rust', 'dotnet', 'custom']:
        provider_sh = os.path.join(REPO_ROOT, 'scripts', 'providers', provider_dir, 'provider.sh')
        if not os.path.exists(provider_sh):
            continue
        result = subprocess.run(
            ['bash', '-c', f'source {provider_sh} && type -t provider_healing_rules >/dev/null 2>&1 && provider_healing_rules || true'],
            capture_output=True, text=True
        )
        for line in result.stdout.strip().split('\n'):
            if not line:
                continue
            parts = line.split('\t')
            if len(parts) >= 3 and parts[2]:
                provider_classes.add(parts[0])

    all_remedy_classes = universal_classes | provider_classes

    worker_src = os.path.join(REPO_ROOT, 'scripts', 'backends', 'turso', 'worker', 'src', 'index.js')
    with open(worker_src) as f:
        content = f.read()
    import re
    match = re.search(r'const ESCALATION_SUGGESTIONS\s*=\s*\{([^}]+)\}', content)
    assert match, 'ESCALATION_SUGGESTIONS constant not found in Worker source'
    suggestion_keys = set(re.findall(r"(\w+)\s*:", match.group(1)))

    missing = all_remedy_classes - suggestion_keys
    assert not missing, f'remedy classes missing from ESCALATION_SUGGESTIONS: {missing}'
```

- [ ] **Step 2: Run test to verify it passes (or identify missing classes)**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'escalation suggestions'`
Expected: PASS (all remedy classes should be covered by the constant
added in Task 3)

- [ ] **Step 3: Add build-time feedback to run-with-progress.sh**

In `scripts/run-with-progress.sh`, after line 508
(`emit_heal_attempt "failure" ...`), add:

```bash
    # Build-time healing feedback (opt-in)
    if [ "${OVERUNITY_HEAL_BUILD_WARNINGS:-false}" = "true" ] && [ -n "${OVERUNITY_STORAGE_URL:-}" ]; then
      heal_feedback_response=$(curl -sf --connect-timeout 3 --max-time 10 "${OVERUNITY_STORAGE_URL}/storage/heal-stats?window_days=${OVERUNITY_HEALTH_WINDOW:-7}&threshold=${OVERUNITY_HEAL_WARN_THRESHOLD:-0.7}&consec=${OVERUNITY_HEAL_CONSEC_FAILURES:-3}" 2>/dev/null || echo '[]')
      IFS_SAVE="$IFS"
      IFS=','
      for cls in $HEAL_CLASSES; do
        warning=$(echo "$heal_feedback_response" | python3 -c "
import json,sys
cls=sys.argv[1]
data=json.load(sys.stdin)
for r in data:
  if r.get('error_class')==cls and r.get('warning'):
    print(r['warning'].get('suggestion',''))
    break
" "$cls" 2>/dev/null)
        if [ -n "$warning" ]; then
          echo "::warning::[$PHASE] $cls healing effectiveness degraded — $warning"
        fi
      done
      IFS="$IFS_SAVE"
    fi
```

- [ ] **Step 4: Document the healing config section**

In `docs/configuration.md`, add after the `health` section reference
table (~line 303):

```markdown
### `healing`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `build-time-warnings` | boolean | `false` | Emit `::warning::` annotations when a heal remedy is chronically failing |
| `warn-threshold` | float | `0.7` | Heal success rate below which a warning is triggered (0.0-1.0) |
| `consecutive-failures` | integer | `3` | Number of consecutive remedy failures that trigger a warning |
```

Also add the env var mappings to the env var table (around line 379):

```markdown
| `OVERUNITY_HEAL_BUILD_WARNINGS` | `healing.build-time-warnings` |
| `OVERUNITY_HEAL_WARN_THRESHOLD` | `healing.warn-threshold` |
| `OVERUNITY_HEAL_CONSEC_FAILURES` | `healing.consecutive-failures` |
```

Also add `healing:` to the complete example YAML (~line 165):

```yaml
# Healing feedback — warnings when remedies are chronically failing
healing:
  build-time-warnings: false   # emit ::warning:: annotations (default: false)
  warn-threshold: 0.7          # rate threshold (default: 0.7)
  consecutive-failures: 3      # streak threshold (default: 3)
```

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/run-with-progress.sh tests/test-ci-scripts.py docs/configuration.md
git commit -m "feat(#19): build-time healing annotations + divergence test + docs

Opt-in build-time ::warning:: annotations when remedy effectiveness
drops below threshold. Divergence test ensures ESCALATION_SUGGESTIONS
in the Worker covers all remedy classes. Documents healing config.

Refs #19

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## References

- [2026-12-07-heal-feedback-loop-design.md] — design spec this plan implements
- `scripts/assemble-storage-payload.py:134-160` — heal_events assembly with remedy_succeeded gap
- `scripts/run-with-progress.sh:206-402` — heal telemetry, universal_healing_rules, evaluate_healing_rules
- `scripts/run-with-progress.sh:504-508` — emit_heal_attempt failure path (insertion point)
- `scripts/backends/turso/worker/src/index.js:172-183` — existing handleQueryHealStats
- `scripts/backends/dashboard/cloudflare/index.html:989-1028` — renderHealPanel
- `scripts/backends/dashboard/cloudflare/index.html:915-957` — aggregateHealStats
- `scripts/read-config.py:68-129` — config parsing with health section
- `.github/workflows/build-level.yml:83-88` — env var propagation
- `scripts/backends/storage/INTERFACE.md:126-134` — heal_stats query interface
- `docs/configuration.md:155-165,292-302` — health config docs
- `tests/test-ci-scripts.py:2673-2792` — existing assemble-payload tests
- `tests/test-ci-scripts.py:5632-5705` — existing read-config health tests
- GitHub #19 — focal issue
- GitHub #13 — healing telemetry (closed, data foundation)
- GitHub #22 — worker write-budget (closed, storage infrastructure)
- GitHub #24 — heal effectiveness panel (closed, dashboard foundation)
- GitHub #107 — temporal trends (deferred follow-up)
- GitHub #108 — event emission (deferred follow-up)
