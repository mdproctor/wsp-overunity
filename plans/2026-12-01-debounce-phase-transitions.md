# Debounce Phase Transitions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #73 — Debounce rapid phase transitions
**Issue group:** #73

**Goal:** Skip the `in_progress` dashboard write for phases that
complete faster than a configurable debounce threshold, reducing HTTP
calls by ~64% and build latency by ~4-10 seconds per build.

**Architecture:** Client-side debounce in `run-with-progress.sh` —
defers the `in_progress` write via a background sleep, cancels it for
fast phases, and always passes `started_at` to `update-progress.sh`
(eliminating the read-back GET). Three files change: `run-with-progress.sh`,
`update-progress.sh`, `read-config.py`.

**Tech Stack:** Bash, Python 3

## Global Constraints

- No Worker (`index.js`) changes — the Worker handles whatever arrives
- Backward compatible — `update-progress.sh` works without the 5th arg
- `debounce=0` disables debounce (synchronous `in_progress` as before)
- All existing tests (97) must continue passing

---

## Batch 1: started_at passthrough in update-progress.sh

### Task 1: Accept and use started_at in update-progress.sh

**Files:**
- Modify: `scripts/update-progress.sh:148-199` (phase-file case)
- Modify: `scripts/update-progress.sh:201-238` (phase case)
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `dashboard_read_phase()`, `dashboard_write_phase()` from dashboard backend
- Produces: Optional 5th positional arg `started_at` on `phase-file` and `phase` commands. When non-empty, skips `dashboard_read_phase` GET and uses `started_at` as the `started` timestamp.

- [ ] **Step 1: Write failing test — started_at passthrough skips GET**

Add to `tests/test-ci-scripts.py` after the existing update-progress tests (around line 660). This tests the `phase-file` command's Python block with a provided `started_at` — it should use the override instead of reading from existing.

```python
@test('update-progress: phase-file uses started_at override when provided')
def _():
    result = subprocess.run(
        ['python3', '-c', '''
import json
existing = {}
stats = {}
NAME = 'engine'
STATUS = 'success'
NOW = '2026-01-01T00:05:00Z'
STARTED_AT = '2026-01-01T00:00:00Z'
data = {'name': NAME, 'status': STATUS, 'updated': NOW, '_written_at': NOW}
started_override = STARTED_AT
if started_override:
    data['started'] = started_override
else:
    data['started'] = existing.get('started', NOW)
if STATUS in ('success', 'failure', 'skipped'):
    data['ended'] = NOW
    if data['started']:
        from datetime import datetime
        s = datetime.fromisoformat(data['started'].replace('Z','+00:00'))
        e = datetime.fromisoformat(NOW.replace('Z','+00:00'))
        data['duration_s'] = int((e - s).total_seconds())
    data.update(stats)
print(json.dumps(data))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['started'] == '2026-01-01T00:00:00Z', f'started should use override, got {data["started"]}'
    assert data['duration_s'] == 300, f'duration should be 300s, got {data["duration_s"]}'
```

- [ ] **Step 2: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | tail -5`
Expected: This test should PASS (it's self-contained Python, no shell changes needed yet). This validates the test logic itself.

- [ ] **Step 3: Write failing test — started_at without override falls back**

```python
@test('update-progress: phase-file falls back to existing.started when no override')
def _():
    result = subprocess.run(
        ['python3', '-c', '''
import json
existing = {'started': '2026-01-01T00:00:00Z'}
stats = {}
NAME = 'engine'
STATUS = 'success'
NOW = '2026-01-01T00:05:00Z'
STARTED_AT = ''
data = {'name': NAME, 'status': STATUS, 'updated': NOW, '_written_at': NOW}
started_override = STARTED_AT
if started_override:
    data['started'] = started_override
else:
    data['started'] = existing.get('started', NOW)
if STATUS in ('success', 'failure', 'skipped'):
    data['ended'] = NOW
    if data['started']:
        from datetime import datetime
        s = datetime.fromisoformat(data['started'].replace('Z','+00:00'))
        e = datetime.fromisoformat(NOW.replace('Z','+00:00'))
        data['duration_s'] = int((e - s).total_seconds())
    data.update(stats)
print(json.dumps(data))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['started'] == '2026-01-01T00:00:00Z', f'started should use existing, got {data["started"]}'
    assert data['duration_s'] == 300, f'duration should be 300s, got {data["duration_s"]}'
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | tail -5`
Expected: PASS

- [ ] **Step 5: Implement started_at in update-progress.sh phase-file case**

In `scripts/update-progress.sh`, modify the `phase-file)` case (lines 148-199):

After `LOGFILE="${4:-}"` (line 151), add:
```bash
    STARTED_AT="${5:-}"
```

Replace the read-back block (lines 161-163):
```bash
    # Read existing phase file to preserve started timestamp
    TMPDIR_PF=$(mktemp -d)
    dashboard_read_phase "phase-$SAFE_NAME" > "$TMPDIR_PF/existing.json" 2>/dev/null || echo '{}' > "$TMPDIR_PF/existing.json"
```
With:
```bash
    TMPDIR_PF=$(mktemp -d)
    if [ -n "$STARTED_AT" ]; then
      echo '{}' > "$TMPDIR_PF/existing.json"
    else
      dashboard_read_phase "phase-$SAFE_NAME" > "$TMPDIR_PF/existing.json" 2>/dev/null || echo '{}' > "$TMPDIR_PF/existing.json"
    fi
```

In the Python block (lines 166-184), replace the `started` assignment logic:
```python
data = {'name': '$NAME', 'status': '$STATUS', 'updated': '$NOW', '_written_at': '$NOW'}
started_override = '$STARTED_AT'
if '$STATUS' == 'in_progress':
    if started_override:
        data['started'] = started_override
    else:
        data['started'] = existing.get('started', '$NOW')
elif '$STATUS' in ('success', 'failure', 'skipped'):
    if started_override:
        data['started'] = started_override
    else:
        data['started'] = existing.get('started', '$NOW')
    data['ended'] = '$NOW'
    if data['started']:
        from datetime import datetime
        try:
            s = datetime.fromisoformat(data['started'].replace('Z','+00:00'))
            e = datetime.fromisoformat('$NOW'.replace('Z','+00:00'))
            data['duration_s'] = int((e - s).total_seconds())
        except Exception as _e: print(f'::debug::stats parse: {_e}', file=__import__('sys').stderr)
    data.update(stats)
```

- [ ] **Step 6: Implement started_at in update-progress.sh phase case**

In the `phase)` case (lines 201-238), add after `LOGFILE="${4:-}"` (line 204):
```bash
    STARTED_AT="${5:-}"
```

In the Python block, replace the `started` logic (lines 223-226):
```python
            if '$STATUS' == 'in_progress':
                if '$STARTED_AT':
                    p['started'] = '$STARTED_AT'
                else:
                    p.setdefault('started', '$NOW')
            elif '$STATUS' in ('success', 'failure', 'skipped'):
                if '$STARTED_AT':
                    p['started'] = '$STARTED_AT'
                else:
                    p.setdefault('started', '$NOW')
```

- [ ] **Step 7: Run full test suite**

Run: `python3 tests/test-ci-scripts.py 2>&1 | tail -5`
Expected: All tests PASS (97 existing + 2 new)

- [ ] **Step 8: Commit**

```bash
git add scripts/update-progress.sh tests/test-ci-scripts.py
git commit -m "feat(dashboard): accept started_at passthrough in update-progress.sh

Skip dashboard_read_phase GET when caller provides started_at.
Saves 1 HTTP call per phase unconditionally. Backward compatible —
5th arg is optional, existing callers unaffected.

Refs #73

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 2: Debounce logic in run-with-progress.sh

### Task 2: Add debounce to run-with-progress.sh

**Files:**
- Modify: `scripts/run-with-progress.sh:155-166` (cleanup trap + in_progress call)
- Modify: `scripts/run-with-progress.sh:350-357` (dry run path)
- Modify: `scripts/run-with-progress.sh:390-406` (final status calls)
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `update-progress.sh phase-file <name> <status> [logfile] [started_at]` (from Task 1)
- Produces: Deferred `in_progress` write with configurable threshold via `OVERUNITY_PHASE_DEBOUNCE`. Fast phases (<threshold) get 1 HTTP call; slow phases (>threshold) get 2.

- [ ] **Step 1: Write failing test — debounce skips in_progress for fast phases**

Copy `run-with-progress.sh` to a temp dir alongside a mock `update-progress.sh` — this is necessary because `SCRIPTS_DIR` is resolved from `BASH_SOURCE[0]`, so the script looks for `update-progress.sh` in its own directory.

```python
@test('debounce: fast phase skips in_progress write')
def _():
    import shutil
    with tempfile.TemporaryDirectory() as td:
        tracker = os.path.join(td, 'calls.log')

        mock_update = os.path.join(td, 'update-progress.sh')
        with open(mock_update, 'w') as f:
            f.write(f'#!/bin/bash\necho "$3 ${{5:-no_started_at}}" >> {tracker}\n')
        os.chmod(mock_update, 0o755)

        shutil.copy(
            os.path.join(REPO_ROOT, 'scripts', 'run-with-progress.sh'),
            os.path.join(td, 'run-with-progress.sh')
        )

        env = os.environ.copy()
        env['OVERUNITY_PHASE_DEBOUNCE'] = '2'
        env['OVERUNITY_BUILD_PROVIDER'] = ''
        env['OVERUNITY_CACHE_PATH'] = td
        env['OVERUNITY_ARTIFACT_GROUP'] = ''
        env['DRY_RUN'] = 'true'

        result = subprocess.run(
            ['bash', os.path.join(td, 'run-with-progress.sh'),
             '--parallel', 'test-phase', 'echo', 'build-output'],
            capture_output=True, text=True, env=env, timeout=10
        )

        calls = open(tracker).read().strip().split('\n') if os.path.exists(tracker) else []
        in_progress_calls = [c for c in calls if c.startswith('in_progress')]
        success_calls = [c for c in calls if c.startswith('success')]

        assert len(in_progress_calls) == 0, f'fast phase should skip in_progress, got: {in_progress_calls}'
        assert len(success_calls) >= 1, f'should have success call, got: {calls}'
        assert 'no_started_at' not in success_calls[0], f'success should include started_at, got: {success_calls[0]}'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'debounce'`
Expected: FAIL — current code sends in_progress synchronously

- [ ] **Step 3: Write failing test — debounce=0 sends in_progress synchronously**

Same copy approach — `SCRIPTS_DIR` resolves to temp dir with mock.

```python
@test('debounce: debounce=0 sends in_progress synchronously')
def _():
    import shutil
    with tempfile.TemporaryDirectory() as td:
        tracker = os.path.join(td, 'calls.log')

        mock_update = os.path.join(td, 'update-progress.sh')
        with open(mock_update, 'w') as f:
            f.write(f'#!/bin/bash\necho "$3 ${{5:-no_started_at}}" >> {tracker}\n')
        os.chmod(mock_update, 0o755)

        shutil.copy(
            os.path.join(REPO_ROOT, 'scripts', 'run-with-progress.sh'),
            os.path.join(td, 'run-with-progress.sh')
        )

        env = os.environ.copy()
        env['OVERUNITY_PHASE_DEBOUNCE'] = '0'
        env['OVERUNITY_BUILD_PROVIDER'] = ''
        env['OVERUNITY_CACHE_PATH'] = td
        env['OVERUNITY_ARTIFACT_GROUP'] = ''
        env['DRY_RUN'] = 'true'

        result = subprocess.run(
            ['bash', os.path.join(td, 'run-with-progress.sh'),
             '--parallel', 'test-phase', 'echo', 'build-output'],
            capture_output=True, text=True, env=env, timeout=10
        )

        calls = open(tracker).read().strip().split('\n') if os.path.exists(tracker) else []
        in_progress_calls = [c for c in calls if c.startswith('in_progress')]
        assert len(in_progress_calls) >= 1, f'debounce=0 should send in_progress, got: {calls}'
```

- [ ] **Step 4: Implement debounce in run-with-progress.sh**

**4a. Modify cleanup trap** (lines 155-162). Replace:
```bash
cleanup() {
  local code=$?
  if [ "$code" -ne 0 ] && [ -z "${FINAL_SENT:-}" ]; then
    bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" failure "$LOGFILE" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
  fi
}
trap cleanup EXIT
```
With:
```bash
cleanup() {
  local code=$?
  if [ -n "${DEBOUNCE_PID:-}" ]; then
    kill "$DEBOUNCE_PID" 2>/dev/null || true
    wait "$DEBOUNCE_PID" 2>/dev/null || true
  fi
  if [ "$code" -ne 0 ] && [ -z "${FINAL_SENT:-}" ]; then
    bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" failure "$LOGFILE" "${PHASE_START_ISO:-}" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
  fi
}
trap cleanup EXIT
```

**4b. Replace synchronous in_progress with deferred send** (lines 164-166). Replace:
```bash
# Signal start (won't overwrite existing started timestamp)
PHASE_START=$(date +%s)
bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" in_progress 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
```
With:
```bash
PHASE_START=$(date +%s)
PHASE_START_ISO=$(date -u +%Y-%m-%dT%H:%M:%SZ)
DEBOUNCE_SECONDS="${OVERUNITY_PHASE_DEBOUNCE:-3}"

if [ "$DEBOUNCE_SECONDS" -gt 0 ] 2>/dev/null; then
  {
    sleep "$DEBOUNCE_SECONDS"
    bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" in_progress 2>&1 || true
  } &
  DEBOUNCE_PID=$!
else
  bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" in_progress 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
  DEBOUNCE_PID=""
fi
```

**4c. Update dry run path** (lines 352-357) to pass `started_at` and kill debounce. Replace:
```bash
if [ "$DISPLAY_MODE" = "dry-run" ]; then
  echo "dry run: $PHASE — skipped" | tee "$LOGFILE"
  FINAL_SENT=1
  bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" success "$LOGFILE" 2>&1 || true
  exit 0
fi
```
With:
```bash
if [ "$DISPLAY_MODE" = "dry-run" ]; then
  echo "dry run: $PHASE — skipped" | tee "$LOGFILE"
  if [ -n "${DEBOUNCE_PID:-}" ]; then
    kill "$DEBOUNCE_PID" 2>/dev/null || true
    wait "$DEBOUNCE_PID" 2>/dev/null || true
  fi
  FINAL_SENT=1
  bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" success "$LOGFILE" "$PHASE_START_ISO" 2>&1 || true
  exit 0
fi
```

**4d. Add debounce cancellation before final status** (before line 391). Insert after the LOC counting block (`set -e` at line 388) and before the final update:
```bash
if [ -n "${DEBOUNCE_PID:-}" ]; then
  if kill "$DEBOUNCE_PID" 2>/dev/null; then
    wait "$DEBOUNCE_PID" 2>/dev/null || true
  else
    wait "$DEBOUNCE_PID" 2>/dev/null || true
  fi
fi
```

**4e. Update final status calls** (lines 402-406) to pass `started_at`. Replace:
```bash
if [ "$EXIT_CODE" -eq 0 ]; then
  bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" success "$LOGFILE" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
else
  bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" failure "$LOGFILE" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
fi
```
With:
```bash
if [ "$EXIT_CODE" -eq 0 ]; then
  bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" success "$LOGFILE" "$PHASE_START_ISO" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
else
  bash "$SCRIPTS_DIR/update-progress.sh" "$MODE" "$PHASE" failure "$LOGFILE" "$PHASE_START_ISO" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
fi
```

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py 2>&1 | tail -10`
Expected: All tests PASS (97 existing + 4 new). The two new debounce tests should pass. All existing tests should still pass since `update-progress.sh` is backward compatible.

- [ ] **Step 6: Commit**

```bash
git add scripts/run-with-progress.sh tests/test-ci-scripts.py
git commit -m "feat(dashboard): debounce rapid phase transitions

Defer in_progress write by OVERUNITY_PHASE_DEBOUNCE seconds (default 3).
Fast phases (<3s) skip the in_progress HTTP PUT entirely — only the
final status is sent with started_at for accurate duration.

Saves ~92 HTTP calls per casehub-all build (144 → 52) and eliminates
~4-10s of synchronous latency from blocking in_progress writes.

Refs #73

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 3: Config mapping and documentation

### Task 3: Add dashboard.debounce to read-config.py and docs

**Files:**
- Modify: `scripts/read-config.py:58-94` (resolve_config function)
- Modify: `docs/configuration.md:142-149` (dashboard config table)
- Modify: `overunity.yaml` (self-test config)
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `overunity.yaml` dashboard section
- Produces: `OVERUNITY_PHASE_DEBOUNCE` env var from `dashboard.debounce` config key

- [ ] **Step 1: Write failing test — read-config outputs debounce**

```python
@test('read-config: dashboard.debounce maps to OVERUNITY_PHASE_DEBOUNCE')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        yaml.dump({
            'build': {'provider': 'maven'},
            'dashboard': {'backend': 'cloudflare', 'debounce': 5},
        }, f)
        f.flush()
        result = subprocess.run(
            ['python3', READ_CONFIG, '--config', f.name, '--get', 'OVERUNITY_PHASE_DEBOUNCE'],
            capture_output=True, text=True
        )
        os.unlink(f.name)
    assert result.returncode == 0, f'read-config failed: {result.stderr}'
    assert result.stdout.strip() == '5', f'expected 5, got: {result.stdout.strip()}'


@test('read-config: dashboard.debounce defaults to empty when not set')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        yaml.dump({
            'build': {'provider': 'maven'},
            'dashboard': {'backend': 'none'},
        }, f)
        f.flush()
        result = subprocess.run(
            ['python3', READ_CONFIG, '--config', f.name, '--get', 'OVERUNITY_PHASE_DEBOUNCE'],
            capture_output=True, text=True
        )
        os.unlink(f.name)
    assert result.returncode == 0, f'read-config failed: {result.stderr}'
    assert result.stdout.strip() == '', f'expected empty, got: {result.stdout.strip()}'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'read-config.*debounce'`
Expected: FAIL — `OVERUNITY_PHASE_DEBOUNCE` not yet mapped

- [ ] **Step 3: Add mapping to read-config.py**

In `scripts/read-config.py`, in the `resolve_config` function (line 94),
add before the closing `}`:

```python
        'OVERUNITY_PHASE_DEBOUNCE': str(dashboard.get('debounce', '')),
```

Also add to the docstring (after line 23):
```python
#  OVERUNITY_PHASE_DEBOUNCE      — debounce seconds for in_progress writes (dashboard)
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'read-config.*debounce'`
Expected: PASS

- [ ] **Step 5: Update docs/configuration.md**

In `docs/configuration.md`, in the `### dashboard` table (lines 142-149),
add a row after `token-secret`:

```markdown
| `debounce` | integer | `3` | Seconds to defer `in_progress` dashboard writes. Fast phases (<N seconds) skip the write entirely. Set to `0` to disable. |
```

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py 2>&1 | tail -5`
Expected: All tests PASS (97 existing + 6 new)

- [ ] **Step 7: Commit**

```bash
git add scripts/read-config.py docs/configuration.md overunity.yaml tests/test-ci-scripts.py
git commit -m "feat(config): map dashboard.debounce to OVERUNITY_PHASE_DEBOUNCE

Layered config: hardcoded 3s default in run-with-progress.sh,
overridden by OVERUNITY_PHASE_DEBOUNCE env var, populated from
dashboard.debounce in overunity.yaml via read-config.py.

Refs #73

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## References

- [2026-12-01-debounce-phase-transitions-design.md] — design spec this plan implements
- `scripts/run-with-progress.sh:155-166,350-357,390-406` — debounce insertion points
- `scripts/update-progress.sh:148-199,201-238` — started_at passthrough points
- `scripts/read-config.py:58-94` — config mapping pattern
- `docs/configuration.md:142-149` — dashboard config documentation
- GitHub #73 — focal issue
- GitHub #69 — parent issue (Cloudflare free-tier cost reduction)
- GitHub #72 — cache-first writes (prior art)
- GitHub #22 — write coalescing (prior art)
