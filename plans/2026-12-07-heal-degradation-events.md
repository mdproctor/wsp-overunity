# heal.degradation Event Emission Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #108 — heal.degradation event emission
**Issue group:** #108

**Goal:** Emit `heal.degradation` events during build finalize when
healing effectiveness drops below threshold, across all events backends.

**Architecture:** Shell-side emission via `events_emit` in
`update-progress.sh` finalize flow (webhook, github-artifacts). Worker-side
embedding via internal heal-stats query during finalize KV write
(cloudflare-kv). One event per degraded error class.

**Tech Stack:** Bash, Python (inline), Cloudflare Worker (JavaScript)

## Global Constraints

- Curl timeouts: 3s connect, 10s max (advisory — must not block builds)
- Degradation events are advisory — failures suppressed silently
- OTel attributes follow existing build-level event patterns

---

## Batch 1: Event registration + shell emission

### Task 1: Register heal.degradation event type and add shell emission

**Files:**
- Modify: `docs/events.md`
- Modify: `scripts/backends/events/INTERFACE.md:19-27`
- Modify: `scripts/update-progress.sh:412-421`
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `events_emit` shell function (from sourced events backend),
  `/storage/heal-stats` endpoint response with `warning` field
- Produces: `heal.degradation` events emitted via `events_emit` during
  finalize; event type registered in docs

- [ ] **Step 1: Write failing test for event type registration**

Add a test to `tests/test-ci-scripts.py` after the existing "heal-stats:
Worker" test (around line 2100) that verifies docs and interface list
the event type:

```python
@test('events: heal.degradation registered in docs and interface')
def _():
    events_md = os.path.join(REPO_ROOT, 'docs', 'events.md')
    with open(events_md) as f:
        assert 'heal.degradation' in f.read(), \
            'heal.degradation must be registered in docs/events.md'
    interface_md = os.path.join(REPO_ROOT, 'scripts', 'backends', 'events', 'INTERFACE.md')
    with open(interface_md) as f:
        assert 'heal.degradation' in f.read(), \
            'heal.degradation must be registered in events/INTERFACE.md'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'heal.degradation registered'`
Expected: FAIL — `heal.degradation must be registered in docs/events.md`

- [ ] **Step 3: Register event type in docs/events.md**

In `docs/events.md`, find the event types table (after `phase.failure`
row). Add a new row:

```
| `heal.degradation` | Build finalize (per degraded class) | error_class, repair_rate, trigger, suggestion, run_id |
```

- [ ] **Step 4: Register event type in events/INTERFACE.md**

In `scripts/backends/events/INTERFACE.md`, find the Event Types table
(line 19-27, after `phase.failure` row). Add a new row:

```
| `heal.degradation` | Build finalize (per degraded class) | error_class, repair_rate, trigger, suggestion, run_id |
```

- [ ] **Step 5: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'heal.degradation registered'`
Expected: PASS

- [ ] **Step 6: Write failing test for shell emission**

Add a test verifying that `update-progress.sh` contains the
heal-stats query and degradation emission in the finalize flow:

```python
@test('events: update-progress.sh emits heal.degradation in finalize')
def _():
    up_path = os.path.join(REPO_ROOT, 'scripts', 'update-progress.sh')
    with open(up_path) as f:
        content = f.read()
    assert 'heal.degradation' in content, \
        'update-progress.sh finalize should emit heal.degradation events'
    assert 'heal-stats' in content, \
        'update-progress.sh finalize should query heal-stats endpoint'
```

- [ ] **Step 7: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'emits heal.degradation'`
Expected: FAIL

- [ ] **Step 8: Add heal-stats query and degradation emission to finalize**

In `scripts/update-progress.sh`, after the existing `events_emit` call
for the build conclusion event (line 416: `events_emit "$BUILD_EVENT_TYPE"
"$(cat "$TMPDIR/event.json")" 2>/dev/null || true`), add:

```bash
    # Emit heal.degradation events for degraded healing classes
    if [ -n "${OVERUNITY_STORAGE_URL:-}" ]; then
      heal_response=$(curl -sf --connect-timeout 3 --max-time 10 "${OVERUNITY_STORAGE_URL}/storage/heal-stats?window_days=${OVERUNITY_HEALTH_WINDOW:-7}&threshold=${OVERUNITY_HEAL_WARN_THRESHOLD:-0.7}&consec=${OVERUNITY_HEAL_CONSEC_FAILURES:-3}" 2>/dev/null || echo '[]')
      python3 -c "
import json, sys, os, time
data = json.loads(sys.stdin.read())
run_id = os.environ.get('GITHUB_RUN_ID', '0')
for r in data:
    if r.get('warning'):
        event = {
            'type': 'heal.degradation',
            'error_class': r['error_class'],
            'repair_rate': r.get('repair_rate', 0),
            'trigger': r['warning'].get('trigger', ''),
            'suggestion': r['warning'].get('suggestion', ''),
            'run_id': int(run_id),
            'ts': int(time.time() * 1000),
            'cicd.pipeline.name': os.environ.get('GITHUB_WORKFLOW', ''),
            'cicd.pipeline.run.id': str(run_id),
            'vcs.repository.url.full': os.environ.get('GITHUB_SERVER_URL', '') + '/' + os.environ.get('GITHUB_REPOSITORY', ''),
            'vcs.ref.head.revision': os.environ.get('GITHUB_SHA', ''),
            'vcs.ref.head.name': os.environ.get('GITHUB_REF_NAME', ''),
        }
        print(json.dumps(event))
" <<< "$heal_response" | while IFS= read -r event_json; do
        events_emit "heal.degradation" "$event_json" 2>/dev/null || true
      done
    fi
```

This must go between the existing `events_emit` call (line 416) and the
`rm -rf "$TMPDIR"` (line 419).

- [ ] **Step 9: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'emits heal.degradation'`
Expected: PASS

- [ ] **Step 10: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 11: Commit**

```bash
git add docs/events.md scripts/backends/events/INTERFACE.md \
       scripts/update-progress.sh tests/test-ci-scripts.py
git commit -m "feat(#108): register heal.degradation event + shell emission

Register heal.degradation as a new event type in docs and
interface. Add heal-stats query to update-progress.sh finalize
flow — emits one event per degraded class via events_emit.
Works with webhook and github-artifacts backends. Refs #108"
```

## Batch 2: Worker-side embedding (cloudflare-kv)

### Task 2: Extract handleQueryHealStatsInternal and embed degradation events in Worker finalize

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/worker/src/index.js:186-249`
  (extract internal function)
- Modify: `scripts/backends/dashboard/cloudflare/worker/src/index.js:257-271`
  (embed events in finalize)
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `handleQueryHealStats()` (existing), `tursoQuery()`,
  finalize KV write path
- Produces: `handleQueryHealStatsInternal(url, env)` returning results
  array; `heal.degradation` events embedded in `existing.events[]`

- [ ] **Step 1: Write failing test for Worker embedding**

Add a test verifying the Worker source contains the internal function
and degradation embedding:

```python
@test('events: Worker embeds heal.degradation in finalize KV write')
def _():
    worker_path = os.path.join(REPO_ROOT, 'scripts', 'backends',
        'dashboard', 'cloudflare', 'worker', 'src', 'index.js')
    with open(worker_path) as f:
        content = f.read()
    assert 'handleQueryHealStatsInternal' in content, \
        'Worker should have handleQueryHealStatsInternal function'
    assert "heal.degradation" in content, \
        'Worker finalize should embed heal.degradation events'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'Worker embeds heal.degradation'`
Expected: FAIL

- [ ] **Step 3: Extract handleQueryHealStatsInternal**

In `scripts/backends/dashboard/cloudflare/worker/src/index.js`, rename
the existing `handleQueryHealStats` function to
`handleQueryHealStatsInternal`. Then create a new `handleQueryHealStats`
that calls the internal function and wraps the result:

The current function (line 186) is:
```javascript
async function handleQueryHealStats(url, env) {
  // ... all existing logic ...
  return jsonResponse(results);
}
```

Change to:

```javascript
async function handleQueryHealStatsInternal(url, env) {
  // ... all existing logic, but return results instead of jsonResponse ...
  return results;
}

async function handleQueryHealStats(url, env) {
  const results = await handleQueryHealStatsInternal(url, env);
  return jsonResponse(results);
}
```

Specifically: in the existing function body, change `return jsonResponse(results);`
to `return results;`, rename the function to `handleQueryHealStatsInternal`,
and add the new thin wrapper.

- [ ] **Step 4: Embed heal.degradation events in Worker finalize**

In the finalize write path (around line 262-266), after the build
conclusion event is pushed to `existing.events` and before the KV PUT:

Current code:
```javascript
          if (!existing.events) existing.events = [];
            existing.events.push({
              type: conclusion === 'success' ? 'build.success' : conclusion === 'cancelled' ? 'build.cancelled' : 'build.failure',
              run_id: existing.run_id, ts: Date.now()
            });
            await env.KV.put(prefix + 'current', JSON.stringify(existing));
```

Add between the `events.push` call and the `KV.put` call:

```javascript
            try {
              const healUrl = new URL(url);
              healUrl.pathname = '/storage/heal-stats';
              healUrl.searchParams.set('window_days', '7');
              healUrl.searchParams.set('threshold', '0.7');
              healUrl.searchParams.set('consec', '3');
              const healStats = await handleQueryHealStatsInternal(healUrl, env);
              for (const r of healStats) {
                if (r.warning) {
                  existing.events.push({
                    type: 'heal.degradation',
                    error_class: r.error_class,
                    repair_rate: r.repair_rate,
                    trigger: r.warning.trigger,
                    suggestion: r.warning.suggestion,
                    run_id: existing.run_id,
                    ts: Date.now(),
                  });
                }
              }
            } catch (_) {}
```

The `try/catch` ensures heal-stats failures (Turso unavailable, etc.)
don't block the finalize KV write.

- [ ] **Step 5: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'Worker embeds heal.degradation'`
Expected: PASS

- [ ] **Step 6: Verify heal-stats endpoint still works**

Run the existing heal-stats structural test to confirm the refactor
didn't break anything:

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A2 'daily series'`
Expected: PASS

- [ ] **Step 7: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 8: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/worker/src/index.js \
       tests/test-ci-scripts.py
git commit -m "feat(#108): Worker-side heal.degradation event embedding

Extract handleQueryHealStatsInternal() from handleQueryHealStats().
Embed heal.degradation events in the Worker finalize KV write path
by querying heal-stats internally. One event per degraded class.
Failure-safe — heal-stats errors don't block finalize. Refs #108"
```

## References

- [2026-12-07-heal-degradation-events-design.md] — design spec
- [scripts/update-progress.sh:412-421] — existing finalize event emission
- [scripts/backends/dashboard/cloudflare/worker/src/index.js:257-271] — Worker finalize KV write
- [scripts/backends/dashboard/cloudflare/worker/src/index.js:186-249] — handleQueryHealStats
- [scripts/backends/events/INTERFACE.md:19-27] — event types table
- [docs/events.md] — event registry
- [scripts/run-with-progress.sh:509-523] — build-time heal-stats curl pattern
- [GitHub #108] — focal issue
- [GitHub #19] — parent issue
