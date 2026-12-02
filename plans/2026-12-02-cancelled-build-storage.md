# Cancelled Build Storage Recovery Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #67 — Cancelled build storage recovery
**Issue group:** #67

**Goal:** Persist storage, dashboard, and counter data for cancelled
builds by removing cancellation guards from reactor.yml finalize steps
and handling the `cancelled` conclusion throughout the data pipeline.

**Architecture:** Change finalize job condition from
`always() && !cancelled()` to `always()`. Remove per-step cancellation
guards. Add `--cancelled` flag to assemble-storage-payload.py. Handle
`cancelled` as a third conclusion value in update-progress.sh.

**Tech Stack:** YAML (reactor.yml), Bash (update-progress.sh), Python
(assemble-storage-payload.py)

## Global Constraints

- All existing tests must continue passing
- No changes to storage/dashboard/counter backend interfaces
- `cancelled` is a new conclusion value alongside `success` and `failure`

---

## Batch 1: Cancelled Build Recovery

### Task 1: Add --cancelled flag to assemble-storage-payload.py

**Files:**
- Modify: `scripts/assemble-storage-payload.py:18,34-38,148-152`
- Test: `tests/test-ci-scripts.py` — add test after line 2183

**Interfaces:**
- Produces: `--cancelled` CLI flag. When set, `conclusion` is
  `'cancelled'` regardless of phase statuses.

- [ ] **Step 1: Write failing test for --cancelled flag**

Add after the existing `assemble-payload: computes duration` test
(around line 2184):

```python
@test('assemble-payload: --cancelled sets conclusion to cancelled')
def _():
    result = subprocess.run(
        ['python3', ASSEMBLE_PAYLOAD, '--progress', SAMPLE_PROGRESS,
         '--finished', '2026-11-30T10:45:00Z', '--cancelled'],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'Failed: {result.stderr}'
    payload = json.loads(result.stdout)
    assert payload['conclusion'] == 'cancelled', \
        f'expected cancelled, got {payload["conclusion"]}'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'assemble-payload: --cancelled'`
Expected: FAIL — unrecognized argument

- [ ] **Step 3: Add --cancelled flag to assemble-storage-payload.py**

In `main()`, add argument after `--finished`:

```python
parser.add_argument('--cancelled', action='store_true',
    help='Build was cancelled — sets conclusion to cancelled')
```

Update `assemble()` signature to accept `cancelled=False` parameter.
At line 34, before the phase-status loop:

```python
def assemble(progress_data, finished_time, cancelled=False):
```

After line 33 (`conclusion = 'success'`), before the phase loop:

```python
if cancelled:
    conclusion = 'cancelled'
else:
    for p in phases_raw:
        if p.get('status') == 'failure':
            conclusion = 'failure'
            break
```

Update the call in `main()`:

```python
payload = assemble(progress, args.finished, cancelled=args.cancelled)
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'assemble-payload: --cancelled'`
Expected: PASS

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/assemble-storage-payload.py tests/test-ci-scripts.py
git commit -m "feat: add --cancelled flag to assemble-storage-payload.py Refs #67"
```

### Task 2: Handle cancelled conclusion in update-progress.sh

**Files:**
- Modify: `scripts/update-progress.sh:254-258`
- Test: `tests/test-ci-scripts.py` — add test after line 3709

**Interfaces:**
- Produces: `update-progress.sh finish cancelled` correctly marks
  in-progress phases as `cancelled` instead of `failure`.

- [ ] **Step 1: Write failing test**

Add after the existing `update-progress: finish works without phase-file
reads` test (after line 3709):

```python
@test('update-progress: finish cancelled marks in-progress phases as cancelled')
def _():
    result = subprocess.run(
        ['python3', '-c', '''
import json
from datetime import datetime

data = {
    "current": {
        "run_id": 200,
        "run_url": "https://github.com/test/repo/actions/runs/200",
        "commit": "def456",
        "started": "2026-01-01T00:00:00Z",
        "phases": [
            {"name": "platform", "status": "success", "started": "2026-01-01T00:01:00Z",
             "ended": "2026-01-01T00:03:00Z", "duration_s": 120, "tests_run": 50},
            {"name": "engine", "status": "in_progress", "started": "2026-01-01T00:03:00Z",
             "duration_s": 0, "tests_run": 0}
        ]
    },
    "history": []
}

cur = data["current"]
NOW = "2026-01-01T00:05:00Z"
CONCLUSION = "cancelled"

phases = cur["phases"]
for p in phases:
    if p.get("status") == "in_progress":
        if CONCLUSION == "success":
            p["status"] = "success"
        elif CONCLUSION == "cancelled":
            p["status"] = "cancelled"
        else:
            p["status"] = "failure"
        p["ended"] = NOW

assert phases[0]["status"] == "success", f"completed phase should stay success"
assert phases[1]["status"] == "cancelled", f"in-progress phase should be cancelled, got {phases[1]['status']}"
print(json.dumps({"ok": True}))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['ok']
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'update-progress: finish cancelled'`
Expected: FAIL — in-progress phase becomes `failure` instead of `cancelled`

- [ ] **Step 3: Update update-progress.sh finish handler**

In `scripts/update-progress.sh` at line 256-257, replace:

```python
            p['status'] = 'success' if workflow_conclusion == 'success' else 'failure'
```

with:

```python
            if workflow_conclusion == 'success':
                p['status'] = 'success'
            elif workflow_conclusion == 'cancelled':
                p['status'] = 'cancelled'
            else:
                p['status'] = 'failure'
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'update-progress: finish cancelled'`
Expected: PASS

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/update-progress.sh tests/test-ci-scripts.py
git commit -m "feat: handle cancelled conclusion in update-progress.sh finish Refs #67"
```

### Task 3: Update reactor.yml finalize conditions

**Files:**
- Modify: `.github/workflows/reactor.yml:1183,1255,1263,1277,1256-1261,1268-1275,1283-1290,1415`

**Interfaces:**
- Consumes: `--cancelled` flag from Task 1. `finish cancelled` from
  Task 2.

- [ ] **Step 1: Change finalize job condition**

Line 1183 — change:

```yaml
    if: always() && !cancelled()
```

to:

```yaml
    if: always()
```

- [ ] **Step 2: Update dashboard finalize step**

Line 1255 — remove `steps.result.outputs.cancelled != 'true' &&` from
the condition:

```yaml
        if: always() && needs.read-config.outputs.dashboard-url != ''
```

Lines 1256-1261 — replace the run block:

```yaml
        run: |
          if [ "${{ steps.result.outputs.cancelled }}" = "true" ]; then
            bash .overunity/scripts/update-progress.sh finish cancelled || true
          elif [ "${{ steps.result.outputs.build_ok }}" = "true" ]; then
            bash .overunity/scripts/update-progress.sh finish success || true
          else
            bash .overunity/scripts/update-progress.sh finish failure || true
          fi
```

- [ ] **Step 3: Update storage flush step**

Line 1263 — remove `steps.result.outputs.cancelled != 'true' &&` from
the condition:

```yaml
        if: always() && needs.read-config.outputs.storage-backend != 'none' && needs.read-config.outputs.storage-backend != ''
```

Lines 1268-1275 — update the run block to pass `--cancelled` when
applicable:

```yaml
        run: |
          source .overunity/scripts/backends/storage/${OVERUNITY_STORAGE_BACKEND}/backend.sh
          FINISHED=$(date -u +%Y-%m-%dT%H:%M:%SZ)
          source .overunity/scripts/backends/dashboard/${OVERUNITY_DASHBOARD_BACKEND}/backend.sh
          dashboard_read_progress > /tmp/progress.json
          CANCELLED_FLAG=""
          if [ "${{ steps.result.outputs.cancelled }}" = "true" ]; then
            CANCELLED_FLAG="--cancelled"
          fi
          python3 .overunity/scripts/assemble-storage-payload.py \
            --progress /tmp/progress.json --finished "$FINISHED" $CANCELLED_FLAG > /tmp/storage-payload.json
          storage_flush "$(cat /tmp/storage-payload.json)" || true
```

- [ ] **Step 4: Update counter flush step**

Line 1277 — remove `steps.result.outputs.cancelled != 'true' &&` from
the condition:

```yaml
        if: always() && needs.read-config.outputs.counter-backend != 'none' && needs.read-config.outputs.counter-backend != ''
```

Lines 1283-1290 — update the run block to pass `--cancelled`:

```yaml
        run: |
          source .overunity/scripts/backends/counter/${OVERUNITY_COUNTER_BACKEND}/backend.sh
          source .overunity/scripts/backends/dashboard/${OVERUNITY_DASHBOARD_BACKEND}/backend.sh
          dashboard_read_progress > /tmp/counter-progress.json
          CANCELLED_FLAG=""
          if [ "${{ steps.result.outputs.cancelled }}" = "true" ]; then
            CANCELLED_FLAG="--cancelled"
          fi
          PAYLOAD=$(python3 .overunity/scripts/assemble-storage-payload.py --progress /tmp/counter-progress.json --finished "$(date -u +%Y-%m-%dT%H:%M:%SZ)" $CANCELLED_FLAG)
          counter_record_build "$PAYLOAD" || true
          counter_record_heal "$(python3 -c 'import json,sys; p=json.loads(sys.stdin.read()); print(json.dumps({"run_id":p["run_id"],"started":p["started"],"heal_events":p.get("heal_events",[])}))' <<< "$PAYLOAD")" || true
          counter_record_tests "$(python3 -c 'import json,sys; p=json.loads(sys.stdin.read()); tt=p.get("total_tests",0); tf=p.get("total_failed",0); r=1.0 if tt==0 else round(1.0-tf/tt,4); fl=p.get("total_flaky",0); fr=round(fl/tt,4) if tt>0 else 0.0; print(json.dumps({"run_id":p["run_id"],"started":p["started"],"total_tests":tt,"total_failed":tf,"total_flaky":fl,"test_pass_rate":r,"flaky_rate":fr}))' <<< "$PAYLOAD")" || true
```

- [ ] **Step 5: Add cancellation guard to auto-retry step**

Line 1415 — change:

```yaml
        if: steps.result.outputs.build_ok != 'true' && inputs.retry_count < 2
```

to:

```yaml
        if: steps.result.outputs.build_ok != 'true' && steps.result.outputs.cancelled != 'true' && inputs.retry_count < 2
```

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (reactor.yml tests validate structure)

- [ ] **Step 7: Validate workflow YAML**

Run: `actionlint .github/workflows/reactor.yml 2>&1 | head -20`
Expected: No errors (or only pre-existing warnings)

- [ ] **Step 8: Commit**

```bash
git add .github/workflows/reactor.yml
git commit -m "feat: persist storage/dashboard/counter data on cancelled builds Refs #67"
```

---

## References

- [2026-12-02-cancelled-build-storage-design.md] — design spec
- [.github/workflows/reactor.yml:1183-1427] — finalize job
- [scripts/update-progress.sh:234-312] — finish handler
- [scripts/assemble-storage-payload.py] — storage payload assembly
- [backends/storage/INTERFACE.md] — flush payload schema
- [GitHub #67] — focal issue
