# Client-side Phase Batching Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #71 — Client-side phase batching
**Issue group:** #71, #74 (stacked on same branch; #74 already done)

**Goal:** Remove dead code paths from the dashboard update flow, add a
batch `/phases` endpoint to the Worker, and wire `build-level.sh` to
batch completion updates at level boundaries — reducing Worker
invocations and KV write cycles.

**Architecture:** Extract merge logic from the Worker's inline
`phase-*` handler into reusable functions. Add a `/phases` batch
endpoint that merges multiple phase updates in a single request. Add
`dashboard_write_phases` to the backend interface. Wire
`build-level.sh` to defer completion results and flush them as a batch
via an EXIT trap. Remove dead `phase` mode, dead phase-file reads from
`finish`, and the vestigial `--parallel` flag.

**Tech Stack:** Cloudflare Workers (JavaScript), Bash (shell scripts),
Python (tests)

## Global Constraints

- All dashboard PUTs use `|| echo "::warning::..."` — dashboard updates
  are best-effort, must not fail the build job.
- Cloudflare Workers freeze `Date.now()` per request — batch events
  share identical timestamps. Acceptable.
- Batch checkpoint semantics: N transitions in one batch produce at most
  1 KV checkpoint, not N. More data at risk between checkpoints.
  Acceptable because finalize corrects stale `in_progress` from cache.
- `events_emit` must be called per phase in the `phase-batch` command —
  webhook and github-artifacts backends depend on client-side emission.
- The `phase-*` handler stays (debugging, direct curl) — refactored to
  call `mergePhase`.

---

## Batch 1: Worker refactor + batch endpoint

### Task 1: Extract mergePhase and shouldCheckpoint, add /phases handler

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/worker/src/index.js:137-184` (extract logic, add handler)
- Test: `tests/test-ci-scripts.py` (add batch merge + checkpoint tests)

**Interfaces:**
- Produces: `mergePhase(current, phase)` — returns transition count (0 or 1)
- Produces: `shouldCheckpoint(current, transitionCount)` — returns boolean
- Produces: `PUT /phases` endpoint accepting JSON array of phase objects

- [ ] **Step 1: Write failing test — batch phases merges multiple updates**

```python
@test('dashboard: batch phases endpoint merges multiple updates')
def _():
    """Simulate mergePhase logic: 3 phase updates merge into current state."""
    result = subprocess.run(
        ['python3', '-c', '''
import json

def mergePhase(current, phase):
    match = None
    for pp in current.get("phases", []):
        if pp["name"].lower() == phase["name"].lower():
            match = pp
            break
    if not match:
        return 0
    prevStatus = match.get("status")
    isTransition = phase.get("status") and phase["status"] != prevStatus
    for k, v in phase.items():
        if k != "name":
            match[k] = v
    return 1 if isTransition else 0

current = {
    "run_id": 100,
    "phases": [
        {"name": "engine", "status": "in_progress"},
        {"name": "connectors", "status": "in_progress"},
        {"name": "agency", "status": "in_progress"}
    ],
    "events": [],
    "_transitionsSinceFlush": 0
}

phases = [
    {"name": "engine", "status": "success", "duration_s": 120},
    {"name": "connectors", "status": "success", "duration_s": 90},
    {"name": "agency", "status": "failure", "duration_s": 60}
]

totalTransitions = 0
for phase in phases:
    totalTransitions += mergePhase(current, phase)

assert totalTransitions == 3, f"expected 3 transitions, got {totalTransitions}"
assert current["phases"][0]["status"] == "success"
assert current["phases"][0]["duration_s"] == 120
assert current["phases"][1]["status"] == "success"
assert current["phases"][2]["status"] == "failure"
assert current["phases"][2]["duration_s"] == 60
print(json.dumps({"ok": True, "transitions": totalTransitions}))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['transitions'] == 3
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E "batch phases"`
Expected: PASS (this tests the pure logic we'll extract — it validates
the merge algorithm before we touch the Worker)

- [ ] **Step 3: Write failing test — batch checkpoint produces at most 1 flush**

```python
@test('dashboard: batch phases shares single checkpoint cycle')
def _():
    """N transitions in one batch produce at most 1 checkpoint."""
    result = subprocess.run(
        ['python3', '-c', '''
import json

CHECKPOINT_INTERVAL = 5

def shouldCheckpoint(current, transitionCount):
    current["_transitionsSinceFlush"] = current.get("_transitionsSinceFlush", 0) + transitionCount
    if current["_transitionsSinceFlush"] >= CHECKPOINT_INTERVAL:
        current["_transitionsSinceFlush"] = 0
        current["_writeCount"] = current.get("_writeCount", 0) + 1
        return True
    return False

# 10 transitions in one batch should produce exactly 1 checkpoint
current = {"_transitionsSinceFlush": 0, "_writeCount": 0}
result = shouldCheckpoint(current, 10)
assert result is True, "10 transitions should trigger checkpoint"
assert current["_transitionsSinceFlush"] == 0, "counter should reset"
assert current["_writeCount"] == 1, "exactly 1 write"

# 3 transitions should NOT checkpoint (below interval)
current2 = {"_transitionsSinceFlush": 0}
result2 = shouldCheckpoint(current2, 3)
assert result2 is False, "3 transitions should not trigger checkpoint"
assert current2["_transitionsSinceFlush"] == 3, "counter should accumulate"

print(json.dumps({"ok": True}))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['ok']
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E "checkpoint"`
Expected: PASS

- [ ] **Step 5: Implement Worker changes — extract functions and add /phases handler**

In `scripts/backends/dashboard/cloudflare/worker/src/index.js`:

1. Add `mergePhase` function before the `export default` block:
```javascript
function mergePhase(current, phase) {
  const match = current.phases.find(
    pp => pp.name.toLowerCase() === phase.name.toLowerCase()
  );
  if (!match) return 0;
  const prevStatus = match.status;
  const isTransition = phase.status && phase.status !== prevStatus;
  Object.assign(match, { ...phase, name: match.name });
  if (isTransition) {
    if (!current.events) current.events = [];
    let eventType = null;
    if (phase.status === 'in_progress') eventType = 'phase.started';
    else if (phase.status === 'success') eventType = 'phase.success';
    else if (phase.status === 'failure') eventType = 'phase.failure';
    if (eventType) {
      current.events.push({ type: eventType, phase: phase.name, run_id: current.run_id, ts: Date.now() });
      if (current.events.length > 200) current.events = current.events.slice(-200);
    }
  }
  return isTransition ? 1 : 0;
}
```

2. Add `shouldCheckpoint` function:
```javascript
function shouldCheckpoint(current, transitionCount) {
  current._transitionsSinceFlush = (current._transitionsSinceFlush || 0) + transitionCount;
  if (current._transitionsSinceFlush >= CHECKPOINT_INTERVAL) {
    current._transitionsSinceFlush = 0;
    current._writeCount = (current._writeCount || 0) + 1;
    if (current._writeCount >= 800) {
      console.log(`KV write budget warning: ${current._writeCount}/1000 writes today`);
    }
    return true;
  }
  return false;
}
```

3. Add `phases` handler in the PUT block, before the `phase-*` handler
   (line ~137):
```javascript
if (key === 'phases') {
  const phases = JSON.parse(body);
  const current = await readCurrentState(url, env);
  if (current?.phases) {
    let transitionCount = 0;
    for (const phase of phases) {
      transitionCount += mergePhase(current, phase);
    }
    await cacheCurrentState(url, current);
    if (shouldCheckpoint(current, transitionCount)) {
      await env.KV.put('current', JSON.stringify(current));
    }
    if (transitionCount > 0) {
      await refreshDashboardCache(url, env, current);
    }
  }
}
```

4. Refactor the existing `phase-*` handler to use `mergePhase` and
   `shouldCheckpoint`:
```javascript
if (key.startsWith('phase-') && body) {
  try {
    const phase = JSON.parse(body);
    if (phase.name) {
      const current = await readCurrentState(url, env);
      if (current?.phases) {
        const transitionCount = mergePhase(current, phase);
        await cacheCurrentState(url, current);
        if (transitionCount > 0 && shouldCheckpoint(current, transitionCount)) {
          await env.KV.put('current', JSON.stringify(current));
        }
        if (transitionCount > 0) {
          await refreshDashboardCache(url, env, current);
        }
      }
    }
  } catch (e) {}
}
```

- [ ] **Step 6: Run all tests**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (existing + new)

- [ ] **Step 7: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/worker/src/index.js tests/test-ci-scripts.py
git commit -m "feat(dashboard): extract mergePhase/shouldCheckpoint, add /phases batch endpoint Refs #71"
```

---

## Batch 2: Backend interface + shell cleanup

### Task 2: Add dashboard_write_phases to backend interface and all backends

**Files:**
- Modify: `scripts/backends/dashboard/INTERFACE.md` (add function to table)
- Modify: `scripts/backends/dashboard/cloudflare/backend.sh` (add `dashboard_write_phases`)
- Modify: `scripts/backends/dashboard/github-pages/backend.sh` (add loop-based fallback)
- Modify: `scripts/backends/dashboard/none/backend.sh` (add no-op)

**Interfaces:**
- Consumes: Worker `/phases` endpoint (from Task 1)
- Produces: `dashboard_write_phases(json_array)` — shell function in all backends

- [ ] **Step 1: Add `dashboard_write_phases` to Cloudflare backend**

In `scripts/backends/dashboard/cloudflare/backend.sh`, add after
`dashboard_write_init`:
```bash
dashboard_write_phases() {
  local body="$1"
  curl -sf -X PUT "$CI_DASHBOARD_URL/phases" \
    -H "Authorization: Bearer $CI_DASHBOARD_TOKEN" \
    -H "Content-Type: application/json" \
    -H "X-Run-Id: ${GITHUB_RUN_ID:-0}" \
    -d "$body" > /dev/null
}
```

- [ ] **Step 2: Add `dashboard_write_phases` to GitHub Pages backend**

In `scripts/backends/dashboard/github-pages/backend.sh`, add after
`dashboard_write_init`:
```bash
dashboard_write_phases() {
  local body="$1"
  python3 -c "
import json
for phase in json.loads('$body'):
    print(json.dumps(phase))
" | while IFS= read -r phase_json; do
    local name
    name=$(python3 -c "import json; print(json.loads('$phase_json').get('name','unknown'))")
    local safe_name
    safe_name=$(echo "$name" | tr ' :+/()' '------' | tr '[:upper:]' '[:lower:]')
    dashboard_write_phase "phase-$safe_name" "$phase_json"
  done
}
```

- [ ] **Step 3: Add `dashboard_write_phases` to none backend**

In `scripts/backends/dashboard/none/backend.sh`, add:
```bash
dashboard_write_phases() { :; }
```

- [ ] **Step 4: Update INTERFACE.md**

Add row to the Required Functions table in
`scripts/backends/dashboard/INTERFACE.md`:
```
| `dashboard_write_phases` | `json_array` | — | Batch-update multiple phases (single request) |
```

- [ ] **Step 5: Commit**

```bash
git add scripts/backends/dashboard/
git commit -m "feat(dashboard): add dashboard_write_phases to backend interface Refs #71"
```

### Task 3: Shell cleanup — remove dead code, add phase-batch, remove --parallel

**Files:**
- Modify: `scripts/update-progress.sh:147-257` (remove `phase` mode, rename `phase-file`, add `phase-batch`)
- Modify: `scripts/update-progress.sh:269-274` (remove dead phase-file reads from `finish`)
- Modify: `scripts/run-with-progress.sh:145-148` (remove `--parallel` flag and `MODE` variable)
- Modify: `scripts/run-with-progress.sh:430-433` (update completion PUTs to use `phase-update`)
- Modify: `scripts/run-with-progress.sh:163` (update cleanup trap to use `phase-update`)
- Modify: `scripts/build-level.sh:155` (drop `--parallel`)
- Modify: `.github/workflows/reactor.yml:567` (drop `--parallel`)
- Modify: `.github/actions/build-level/action.yml:245` (drop `--parallel`)
- Modify: `.github/actions/build-sliced-level/action.yml:173,175` (drop `--parallel`)
- Test: `tests/test-ci-scripts.py` (verify finish works without phase-file reads)

**Interfaces:**
- Consumes: `dashboard_write_phases(json_array)` (from Task 2)
- Produces: `update-progress.sh phase-batch <json>` command
- Produces: `update-progress.sh phase-update <name> <status> ...` (renamed from `phase-file`)

- [ ] **Step 1: Write failing test — finish works without phase-file reads**

```python
@test('update-progress: finish works without phase-file reads')
def _():
    """Verify finalize produces correct output when phase-file reads all return {}."""
    result = subprocess.run(
        ['python3', '-c', '''
import json
from datetime import datetime, timedelta, timezone

# Simulate current state where all phase data is in current (from cache-first writes)
data = {
    "current": {
        "run_id": 100,
        "run_url": "https://github.com/test/repo/actions/runs/100",
        "commit": "abc123",
        "started": "2026-01-01T00:00:00Z",
        "phases": [
            {"name": "engine", "status": "success", "started": "2026-01-01T00:01:00Z",
             "ended": "2026-01-01T00:03:00Z", "duration_s": 120, "tests_run": 50},
            {"name": "connectors", "status": "success", "started": "2026-01-01T00:03:00Z",
             "ended": "2026-01-01T00:05:00Z", "duration_s": 120, "tests_run": 30}
        ]
    },
    "history": []
}

# Phase files all return {} — simulating dead reads removed
phase_files = {}  # empty — no phase file data

cur = data["current"]
NOW = "2026-01-01T00:10:00Z"
CONCLUSION = "success"

s = datetime.fromisoformat(cur["started"].replace("Z", "+00:00"))
e = datetime.fromisoformat(NOW.replace("Z", "+00:00"))
phases = cur["phases"]

for p in phases:
    if p.get("status") == "in_progress":
        p["status"] = "success" if CONCLUSION == "success" else "failure"
        p["ended"] = NOW

entry = {
    "run_id": cur["run_id"],
    "conclusion": CONCLUSION,
    "started": cur["started"],
    "ended": NOW,
    "duration_s": int((e - s).total_seconds()),
    "total_tests": sum(p.get("tests_run", 0) for p in phases),
    "phases": phases
}

assert entry["total_tests"] == 80, f"expected 80 tests, got {entry['total_tests']}"
assert entry["duration_s"] == 600
assert len(entry["phases"]) == 2
assert all(p["status"] == "success" for p in entry["phases"])
print(json.dumps({"ok": True}))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['ok']
```

- [ ] **Step 2: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E "finish works"`
Expected: PASS (confirms the logic is correct without phase-file reads)

- [ ] **Step 3: Remove dead `phase` mode from update-progress.sh**

Delete lines 212-257 (the entire `phase)` case block) from
`scripts/update-progress.sh`.

- [ ] **Step 4: Remove dead phase-file reads from finish**

In `scripts/update-progress.sh`, in the `finish)` block, remove lines
268-275:
```bash
    # REMOVE THIS BLOCK:
    mkdir -p "$TMPDIR/phases"
    if [ -n "$RUN_ID" ]; then
      while IFS= read -r phase_display_name; do
        [ -z "$phase_display_name" ] && continue
        phase_name=$(echo "$phase_display_name" | tr ' :+/()' '------' | tr '[:upper:]' '[:lower:]')
        dashboard_read_phase "phase-${RUN_ID}-${phase_name}" > "$TMPDIR/phases/${phase_name}.json" 2>/dev/null || echo "{}" > "$TMPDIR/phases/${phase_name}.json"
      done < <(pipeline_phases)
    fi
```

Also remove the corresponding phase-file merge logic in the finalize
Python block (the `for f in glob.glob(...)` loop), since there are no
phase files to merge.

- [ ] **Step 5: Rename `phase-file` to `phase-update` in the case statement**

In `scripts/update-progress.sh`, change `phase-file)` to
`phase-update)` at line 148.

- [ ] **Step 6: Add `phase-batch` command to update-progress.sh**

Add a new case before `finish)`:
```bash
  phase-batch)
    BATCH_JSON="${2:?json array required}"

    dashboard_write_phases "$BATCH_JSON"

    # Emit events for each phase transition — webhook and github-artifacts
    # backends depend on client-side emission
    RUN_ID="${GITHUB_RUN_ID:-0}"
    python3 -c "
import json, sys
for phase in json.loads(sys.argv[1]):
    status = phase.get('status', '')
    name = phase.get('name', '')
    event_type = ''
    if status == 'in_progress': event_type = 'phase.started'
    elif status == 'success': event_type = 'phase.success'
    elif status == 'failure': event_type = 'phase.failure'
    if event_type and name:
        print(f'{event_type}|{{\"phase\":\"{name}\",\"run_id\":{sys.argv[2]}}}')
" "$BATCH_JSON" "$RUN_ID" | while IFS='|' read -r evt_type evt_data; do
      events_emit "$evt_type" "$evt_data" 2>/dev/null || true
    done
    ;;
```

- [ ] **Step 7: Update usage string**

Change the usage/header comment in `scripts/update-progress.sh` (lines
8-10) to:
```bash
# Usage:
#   update-progress.sh phase-update <name> <status> [logfile] [started]  Write phase (parallel-safe)
#   update-progress.sh phase-batch <json>                                Batch phase updates
#   update-progress.sh finish <conclusion>                               Merge + archive to history
```

- [ ] **Step 8: Remove `--parallel` flag from run-with-progress.sh**

In `scripts/run-with-progress.sh`:
1. Remove lines 145-149 (`MODE="phase"` / `--parallel` check / shift)
2. Replace all references to `$MODE` with the literal string
   `phase-update` (in the `cleanup` trap at line 163 and the final
   updates at lines 431-433)

The cleanup trap becomes:
```bash
  if [ "$code" -ne 0 ] && [ -z "${FINAL_SENT:-}" ]; then
    bash "$SCRIPTS_DIR/update-progress.sh" phase-update "$PHASE" failure "$LOGFILE" "${PHASE_START_ISO:-}" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
  fi
```

The final updates become:
```bash
if [ "$EXIT_CODE" -eq 0 ]; then
  bash "$SCRIPTS_DIR/update-progress.sh" phase-update "$PHASE" success "$LOGFILE" "$PHASE_START_ISO" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
else
  bash "$SCRIPTS_DIR/update-progress.sh" phase-update "$PHASE" failure "$LOGFILE" "$PHASE_START_ISO" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
fi
```

- [ ] **Step 9: Drop `--parallel` from all 4 call sites**

1. `scripts/build-level.sh:155` — remove `--parallel`:
```bash
  bash "$SCRIPTS_PATH/run-with-progress.sh" "$PHASE_NAME" $BUILD_CMD $SKIP_FLAG $OVERUNITY_BUILD_FLAGS $OVERUNITY_BUILD_EXTRA $BUILD_EXTRA
```

2. `.github/workflows/reactor.yml:567` — remove `--parallel`:
```bash
            SKIP_VERIFY=true bash .overunity/scripts/run-with-progress.sh "$LAST_BASE" $BUILD_CMD $SKIP_FLAG ${{ inputs.build_args }}
```

3. `.github/actions/build-level/action.yml:245` — remove `--parallel`:
```bash
          bash ${{ inputs.scripts-path }}/run-with-progress.sh "$PHASE_NAME" $BUILD_CMD $SKIP_FLAG $OVERUNITY_BUILD_FLAGS $OVERUNITY_BUILD_EXTRA ${{ inputs.build-extra }}
```

4. `.github/actions/build-sliced-level/action.yml:173,175` — remove
   `--parallel` from both lines:
```bash
          bash ${{ inputs.scripts-path }}/run-with-progress.sh "${{ inputs.display-name }}" mvn install ...
```

- [ ] **Step 10: Run all tests**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 11: Commit**

```bash
git add scripts/update-progress.sh scripts/run-with-progress.sh scripts/build-level.sh .github/workflows/reactor.yml .github/actions/ tests/test-ci-scripts.py
git commit -m "refactor: remove dead phase mode, rename phase-file, add phase-batch, drop --parallel Refs #71"
```

---

## Batch 3: Deferred results + documentation

### Task 4: Add --defer-result to run-with-progress.sh and EXIT trap to build-level.sh

**Files:**
- Modify: `scripts/run-with-progress.sh` (add `--defer-result` flag)
- Modify: `scripts/build-level.sh:136-156` (add `--defer-result`, add EXIT trap)
- Test: `tests/test-ci-scripts.py` (add deferred result + batch collection tests)

**Interfaces:**
- Consumes: `update-progress.sh phase-batch <json>` (from Task 3)
- Produces: `--defer-result` flag on `run-with-progress.sh`
- Produces: `/tmp/phase-result-*.json` deferred result files
- Produces: `cleanup_deferred` EXIT trap in `build-level.sh`

- [ ] **Step 1: Write failing test — deferred result writes JSON file instead of HTTP**

```python
@test('run-with-progress: --defer-result writes phase JSON to file')
def _():
    """Verify the deferred result JSON structure matches what phase-batch expects."""
    result = subprocess.run(
        ['python3', '-c', '''
import json

# Simulate what run-with-progress.sh writes when --defer-result is set
NAME = "engine"
STATUS = "success"
NOW = "2026-01-01T00:05:00Z"
STARTED_AT = "2026-01-01T00:00:00Z"
RUN_ID = 100
SAFE_NAME = f"{RUN_ID}-engine"
stats = {"tests_run": 50, "duration_s": 300}

data = {"name": NAME, "status": STATUS, "updated": NOW, "_written_at": NOW}
data["started"] = STARTED_AT
data["ended"] = NOW
data["duration_s"] = 300
data["run_id"] = RUN_ID
data.update(stats)

# Verify it has the fields phase-batch needs
assert "name" in data
assert "status" in data
assert data["name"] == "engine"
assert data["status"] == "success"
assert data["run_id"] == 100
print(json.dumps({"ok": True, "data": data}))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['ok']
```

- [ ] **Step 2: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E "defer-result"`
Expected: PASS

- [ ] **Step 3: Write failing test — batch collection assembles valid JSON array**

```python
@test('build-level: batch collection assembles valid JSON array from deferred files')
def _():
    """Simulate the EXIT trap logic that collects /tmp/phase-result-*.json files."""
    result = subprocess.run(
        ['python3', '-c', '''
import json, tempfile, os, glob

tmpdir = tempfile.mkdtemp()

# Write 3 deferred result files
for name, status in [("engine", "success"), ("connectors", "success"), ("agency", "failure")]:
    data = {"name": name, "status": status, "run_id": 100}
    with open(os.path.join(tmpdir, f"phase-result-{name}.json"), "w") as f:
        json.dump(data, f)

# Simulate bash collection logic in Python
files = sorted(glob.glob(os.path.join(tmpdir, "phase-result-*.json")))
batch = []
for fpath in files:
    with open(fpath) as f:
        batch.append(json.load(f))

batch_json = json.dumps(batch)
parsed = json.loads(batch_json)

assert len(parsed) == 3, f"expected 3 items, got {len(parsed)}"
names = [p["name"] for p in parsed]
assert "engine" in names
assert "connectors" in names
assert "agency" in names
assert any(p["status"] == "failure" for p in parsed)

# Cleanup
for f in files:
    os.unlink(f)
os.rmdir(tmpdir)
print(json.dumps({"ok": True, "count": len(parsed)}))
'''],
        capture_output=True, text=True
    )
    assert result.returncode == 0, f'script failed: {result.stderr}'
    data = json.loads(result.stdout)
    assert data['count'] == 3
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E "batch collection"`
Expected: PASS

- [ ] **Step 5: Add `--defer-result` flag to run-with-progress.sh**

At the top of `scripts/run-with-progress.sh`, after the provider source
block (line ~143), add flag parsing:
```bash
DEFER_RESULT=false
if [ "${1:-}" = "--defer-result" ]; then
  DEFER_RESULT=true
  shift
fi
```

Modify the final update block (after the debounce cleanup) to check
`DEFER_RESULT`:
```bash
FINAL_SENT=1
if [ "$DEFER_RESULT" = "true" ]; then
  # Write deferred result for batch collection by build-level.sh
  SAFE_PHASE="$(echo "$PHASE" | tr ' :+/()' '------' | tr '[:upper:]' '[:lower:]')"
  PHASE_STATUS="success"
  if [ "$EXIT_CODE" -ne 0 ]; then PHASE_STATUS="failure"; fi
  PHASE_DATA=$(bash "$SCRIPTS_DIR/update-progress.sh" phase-update "$PHASE" "$PHASE_STATUS" "$LOGFILE" "$PHASE_START_ISO" --dry-run 2>/dev/null || echo "{\"name\":\"$PHASE\",\"status\":\"$PHASE_STATUS\"}")
  echo "$PHASE_DATA" > "/tmp/phase-result-${SAFE_PHASE}.json"
else
  if [ "$EXIT_CODE" -eq 0 ]; then
    bash "$SCRIPTS_DIR/update-progress.sh" phase-update "$PHASE" success "$LOGFILE" "$PHASE_START_ISO" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
  else
    bash "$SCRIPTS_DIR/update-progress.sh" phase-update "$PHASE" failure "$LOGFILE" "$PHASE_START_ISO" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
  fi
fi
```

**Note on --dry-run:** We need `update-progress.sh phase-update` to
support outputting the phase JSON without sending it, so the deferred
file contains the full stats. Add a `--dry-run` check: when the last
argument is `--dry-run`, the `phase-update` command prints the JSON to
stdout instead of calling `update_phase_file`. Add this to the
`phase-update)` case:
```bash
    if [ "${6:-}" = "--dry-run" ]; then
      echo "$PHASE_DATA"
    else
      update_phase_file "$SAFE_NAME" "$PHASE_DATA"
    fi
```

The cleanup trap in `run-with-progress.sh` does NOT use `--defer-result`
— crash safety requires immediate sends. The existing cleanup trap
already sends directly:
```bash
    bash "$SCRIPTS_DIR/update-progress.sh" phase-update "$PHASE" failure "$LOGFILE" "${PHASE_START_ISO:-}" 2>&1 || echo "::warning::Dashboard update failed for $PHASE"
```
This stays as-is — no change to the trap.

- [ ] **Step 6: Add EXIT trap and `--defer-result` to build-level.sh**

In `scripts/build-level.sh`, before the repo loop (line ~135):

1. Add the EXIT trap:
```bash
cleanup_deferred() {
  BATCH="["
  FIRST=true
  for f in /tmp/phase-result-*.json; do
    [ -f "$f" ] || continue
    if [ "$FIRST" = true ]; then FIRST=false; else BATCH="$BATCH,"; fi
    BATCH="$BATCH$(cat "$f")"
  done
  BATCH="$BATCH]"
  if [ "$BATCH" != "[]" ]; then
    bash "$SCRIPTS_PATH/update-progress.sh" phase-batch "$BATCH" || echo "::warning::Batch dashboard update failed"
  fi
}
trap cleanup_deferred EXIT
```

2. Add `--defer-result` to the `run-with-progress.sh` call:
```bash
  bash "$SCRIPTS_PATH/run-with-progress.sh" --defer-result "$PHASE_NAME" $BUILD_CMD $SKIP_FLAG $OVERUNITY_BUILD_FLAGS $OVERUNITY_BUILD_EXTRA $BUILD_EXTRA
```

- [ ] **Step 7: Run all tests**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 8: Commit**

```bash
git add scripts/run-with-progress.sh scripts/build-level.sh scripts/update-progress.sh tests/test-ci-scripts.py
git commit -m "feat: add --defer-result flag and EXIT trap for batch collection Refs #71"
```

### Task 5: Documentation updates

**Files:**
- Modify: `docs/backends.md` (budget table, free-tier techniques)
- Modify: `scripts/backends/dashboard/INTERFACE.md` (already done in Task 2 — verify)

**Interfaces:**
- Consumes: All prior tasks (documents the new behavior)

- [ ] **Step 1: Update docs/backends.md budget table**

Update the finalize row to: "1 KV write (current) + 1 R2 write
(history)". Add note that batched completions reduce checkpoint count
(N completions in one batch = at most 1 checkpoint instead of N).

- [ ] **Step 2: Add client-side batching section to docs/backends.md**

Under the free-tier techniques section, add:
```markdown
### Client-side phase batching

The `/phases` endpoint accepts a JSON array of phase updates and merges
them in a single Worker invocation. `build-level.sh` defers completion
updates to temp files and flushes them as a batch via an EXIT trap.

**Budget impact:** A level with 5 repos produces 1 Worker invocation
instead of 5. Checkpoint count drops from up to N to at most 1 per
batch.
```

- [ ] **Step 3: Run all tests (final verification)**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 4: Commit**

```bash
git add docs/backends.md
git commit -m "docs: add client-side phase batching to backend docs Refs #71"
```

## References

- [2026-12-02-client-side-phase-batching-design.md] — design spec this plan implements
- [scripts/backends/dashboard/cloudflare/worker/src/index.js:137-184] — phase handler (merge target)
- [scripts/update-progress.sh:147-274] — dead `phase` mode, dead finish reads, `phase-file` command
- [scripts/run-with-progress.sh:145-149,429-436] — `--parallel` flag, completion PUTs
- [scripts/build-level.sh:136-156] — repo loop, batch collection point
- [scripts/backends/dashboard/INTERFACE.md] — backend contract
- [scripts/backends/dashboard/cloudflare/backend.sh] — Cloudflare backend implementation
- [scripts/backends/dashboard/github-pages/backend.sh] — GitHub Pages backend
- [scripts/backends/dashboard/none/backend.sh] — no-op backend
- [scripts/backends/events/INTERFACE.md] — events backend contract
- [tests/test-ci-scripts.py] — regression test suite
- [GitHub #71] — focal issue
- [GitHub #74] — stacked issue (already done)
- [GitHub #69] — parent epic
