# Backend TCK Suites Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #68 — Backend TCK suites
**Issue group:** #68

**Goal:** Conformance test suite validating every backend implementation
against its INTERFACE.md contract, at three levels (existence, shape,
semantics).

**Architecture:** One Python test file per backend type in `tests/tck/`,
sharing helpers from `tck_common.py`. Each test calls backend functions
via `subprocess.run()` — Python orchestrates, bash sources-and-calls.
Level 1-2 always run. Level 3 runs when infrastructure is reachable.

**Tech Stack:** Python 3 (stdlib only — json, subprocess, os, sys, unittest)

## Global Constraints

- No external Python dependencies (no pytest, no jsonschema)
- Use the same `@test()` decorator pattern as `test-ci-scripts.py`
- All test files must be runnable standalone: `python3 tests/tck/test_<type>.py`
- Backend paths resolved from `REPO_ROOT/scripts/backends/<type>/<name>/backend.sh`

---

## Batch 1: Foundation — shared helpers and storage TCK

### Task 1: `tck_common.py` — shared helpers

**Files:**
- Create: `tests/tck/__init__.py`
- Create: `tests/tck/tck_common.py`

**Interfaces:**
- Produces:
  - `discover_backends(backend_type: str) -> list[str]` — scans `scripts/backends/{type}/` for dirs containing `backend.sh`
  - `backend_path(backend_type: str, name: str) -> str` — returns absolute path to `backend.sh`
  - `run_bash(cmd: str, env: dict | None = None, timeout: int = 30) -> subprocess.CompletedProcess` — `subprocess.run` wrapper
  - `check_function_exists(backend_sh: str, func_name: str) -> bool` — `type -t` check
  - `is_reachable(backend_type: str, name: str) -> bool` — env var probe
  - `assert_json_array(stdout: str) -> list` — parse and type-check
  - `assert_json_object(stdout: str) -> dict` — parse and type-check
  - `assert_keys(obj: dict, schema: dict) -> None` — verify keys and types. `schema` maps key names to types or tuples of types (for unions like `int | None`)
  - `REPO_ROOT: str`, `BACKENDS_DIR: str` — path constants
  - `test(name: str)` — decorator (same pattern as test-ci-scripts.py)
  - `failures: list` — failure collector
  - `run_and_exit()` — print summary and sys.exit

- [ ] **Step 1: Write failing test for `discover_backends`**

Create `tests/tck/tck_common.py` with the test decorator and path constants,
then a self-test block at the bottom:

```python
#!/usr/bin/env python3
"""Shared helpers for backend TCK suites."""

import json
import os
import subprocess
import sys

SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
REPO_ROOT = os.path.dirname(os.path.dirname(SCRIPT_DIR))
BACKENDS_DIR = os.path.join(REPO_ROOT, 'scripts', 'backends')

failures = []

def test(name):
    def decorator(fn):
        try:
            fn()
            print(f'  PASS  {name}')
        except AssertionError as e:
            failures.append(f'{name}: {e}')
            print(f'  FAIL  {name}: {e}')
        except Exception as e:
            failures.append(f'{name}: {e}')
            print(f'  FAIL  {name}: {type(e).__name__}: {e}')
    return decorator

def run_and_exit():
    print()
    if failures:
        print(f'FAILED: {len(failures)} test(s)')
        for f in failures:
            print(f'  - {f}')
        sys.exit(1)
    else:
        print('All tests passed')


if __name__ == '__main__':
    @test('discover_backends: finds storage backends')
    def _():
        result = discover_backends('storage')
        assert 'none' in result, f'none not found: {result}'
        assert 'turso' in result, f'turso not found: {result}'

    @test('discover_backends: excludes dirs without backend.sh')
    def _():
        result = discover_backends('storage')
        for name in result:
            path = backend_path('storage', name)
            assert os.path.isfile(path), f'{path} not a file'

    run_and_exit()
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/tck/tck_common.py`
Expected: FAIL — `discover_backends` not defined

- [ ] **Step 3: Implement `discover_backends`, `backend_path`, `run_bash`**

Add above the self-test block:

```python
def discover_backends(backend_type):
    type_dir = os.path.join(BACKENDS_DIR, backend_type)
    backends = []
    for entry in sorted(os.listdir(type_dir)):
        candidate = os.path.join(type_dir, entry, 'backend.sh')
        if os.path.isfile(candidate):
            backends.append(entry)
    return backends

def backend_path(backend_type, name):
    return os.path.join(BACKENDS_DIR, backend_type, name, 'backend.sh')

def run_bash(cmd, env=None, timeout=30):
    run_env = {**os.environ, **(env or {})}
    return subprocess.run(
        ['bash', '-c', cmd],
        capture_output=True, text=True, timeout=timeout, env=run_env
    )
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/tck/tck_common.py`
Expected: PASS

- [ ] **Step 5: Add self-tests for remaining helpers and implement**

Add self-tests for `check_function_exists`, `is_reachable`, `assert_json_array`,
`assert_json_object`, `assert_keys`:

```python
def check_function_exists(backend_sh, func_name):
    result = run_bash(f'source {backend_sh} && type -t {func_name}')
    return result.returncode == 0 and result.stdout.strip() == 'function'

REACHABILITY_ENV = {
    'storage': 'OVERUNITY_STORAGE_URL',
    'dashboard': 'CI_DASHBOARD_URL',
    'events': 'CI_DASHBOARD_URL',
    'publish': 'OVERUNITY_PUBLISH_URL',
    'cache': None,  # uses cache_check function
    'counter': 'OVERUNITY_COUNTER_URL',
}

def is_reachable(backend_type, name):
    if name == 'none':
        return False
    env_var = REACHABILITY_ENV.get(backend_type)
    if env_var is None:
        # cache: use cache_check function
        path = backend_path(backend_type, name)
        result = run_bash(f'source {path} && cache_check')
        return result.returncode == 0
    return bool(os.environ.get(env_var))

def assert_json_array(stdout):
    data = json.loads(stdout.strip())
    assert isinstance(data, list), f'expected array, got {type(data).__name__}'
    return data

def assert_json_object(stdout):
    data = json.loads(stdout.strip())
    assert isinstance(data, dict), f'expected object, got {type(data).__name__}'
    return data

def assert_keys(obj, schema):
    for key, expected_type in schema.items():
        assert key in obj, f'missing key: {key}'
        if isinstance(expected_type, tuple):
            assert isinstance(obj[key], expected_type), \
                f'{key}: expected {expected_type}, got {type(obj[key]).__name__}'
        else:
            assert isinstance(obj[key], expected_type), \
                f'{key}: expected {expected_type.__name__}, got {type(obj[key]).__name__}'
```

Self-tests:

```python
    @test('check_function_exists: storage_flush in none')
    def _():
        path = backend_path('storage', 'none')
        assert check_function_exists(path, 'storage_flush')

    @test('check_function_exists: bogus function')
    def _():
        path = backend_path('storage', 'none')
        assert not check_function_exists(path, 'nonexistent_func')

    @test('assert_json_array: valid array')
    def _():
        result = assert_json_array('[1, 2, 3]')
        assert result == [1, 2, 3]

    @test('assert_json_object: valid object')
    def _():
        result = assert_json_object('{"a": 1}')
        assert result == {"a": 1}

    @test('assert_keys: validates types')
    def _():
        obj = {"name": "test", "count": 5, "rate": 0.5}
        assert_keys(obj, {"name": str, "count": int, "rate": (int, float)})

    @test('assert_keys: catches missing key')
    def _():
        try:
            assert_keys({"a": 1}, {"b": int})
            assert False, 'should have raised'
        except AssertionError as e:
            assert 'missing key' in str(e)
```

- [ ] **Step 6: Run all self-tests**

Run: `python3 tests/tck/tck_common.py`
Expected: All PASS

- [ ] **Step 7: Create empty `__init__.py`**

```python
# tests/tck/__init__.py — empty
```

- [ ] **Step 8: Commit**

```bash
git add tests/tck/__init__.py tests/tck/tck_common.py
git commit -m "feat(#68): add TCK common helpers — discover, run, assert Refs #68"
```

---

### Task 2: `test_storage.py` — storage TCK (template for all types)

**Files:**
- Create: `tests/tck/test_storage.py`

**Interfaces:**
- Consumes: `tck_common.discover_backends`, `tck_common.backend_path`, `tck_common.run_bash`, `tck_common.check_function_exists`, `tck_common.is_reachable`, `tck_common.assert_json_array`, `tck_common.assert_json_object`, `tck_common.assert_keys`, `tck_common.test`, `tck_common.failures`, `tck_common.run_and_exit`

- [ ] **Step 1: Write level 1 existence tests**

```python
#!/usr/bin/env python3
"""Storage backend TCK — conformance tests for scripts/backends/storage/*/backend.sh"""

import sys
import os

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from tck_common import (
    discover_backends, backend_path, run_bash, check_function_exists,
    is_reachable, assert_json_array, assert_json_object, assert_keys,
    test, failures, run_and_exit
)

STORAGE_FUNCTIONS = [
    'storage_flush',
    'storage_query_builds',
    'storage_query_flaky_tests',
    'storage_query_heal_stats',
    'storage_query_health_score',
]

BUILDS_SCHEMA = {
    'run_id': int,
    'repo': str,
    'commit': str,
    'branch': str,
    'started': str,
    'duration_s': int,
    'conclusion': str,
    'failure_class': (str, type(None)),
    'health_score': (int, float, type(None)),
    'total_tests': int,
    'total_failed': int,
    'total_flaky': int,
    'total_heals': int,
    'build_time': (int, type(None)),
    'test_time': (int, type(None)),
    'phase_count': int,
}

FLAKY_SCHEMA = {
    'test_name': str,
    'test_class': str,
    'flake_count': int,
    'last_seen': str,
    'flake_rate': (int, float),
}

HEAL_SCHEMA = {
    'error_class': str,
    'total': int,
    'repaired': int,
    'repair_rate': (int, float),
    'retry_success': int,
    'retry_success_rate': (int, float),
}

HEALTH_SCHEMA = {
    'score': (int, float, type(None)),
    'build_count': int,
    'daily': list,
}

# Determine which backends to test
backend_arg = sys.argv[1] if len(sys.argv) > 1 else None
backends = [backend_arg] if backend_arg else discover_backends('storage')

for name in backends:
    path = backend_path('storage', name)

    # Level 1: existence
    @test(f'storage/{name}: sources without error')
    def _(p=path):
        result = run_bash(f'source {p}')
        assert result.returncode == 0, f'source failed: {result.stderr}'

    for func in STORAGE_FUNCTIONS:
        @test(f'storage/{name}: {func} exists')
        def _(p=path, f=func):
            assert check_function_exists(p, f), f'{f} not declared as function'
```

- [ ] **Step 2: Run to verify level 1 passes against `none`**

Run: `python3 tests/tck/test_storage.py none`
Expected: All PASS (5 function existence checks + source check)

- [ ] **Step 3: Add level 2 shape tests**

Append to `test_storage.py` inside the `for name in backends:` loop:

```python
    # Level 2: shape
    @test(f'storage/{name}: flush accepts JSON')
    def _(p=path, n=name):
        env = {'OVERUNITY_STORAGE_URL': '', 'OVERUNITY_STORAGE_TOKEN': ''}
        result = run_bash(f'source {p} && storage_flush \'{{"run_id":1}}\'', env=env)
        assert result.returncode == 0, f'flush failed: {result.stderr}'

    @test(f'storage/{name}: query_builds returns array')
    def _(p=path, n=name):
        env = {'OVERUNITY_STORAGE_URL': '', 'OVERUNITY_STORAGE_TOKEN': ''}
        result = run_bash(f'source {p} && storage_query_builds "2026-01-01" 50', env=env)
        assert result.returncode == 0, f'query_builds failed: {result.stderr}'
        data = assert_json_array(result.stdout)
        for item in data:
            assert_keys(item, BUILDS_SCHEMA)

    @test(f'storage/{name}: query_flaky_tests returns array')
    def _(p=path, n=name):
        env = {'OVERUNITY_STORAGE_URL': '', 'OVERUNITY_STORAGE_TOKEN': ''}
        result = run_bash(f'source {p} && storage_query_flaky_tests 30', env=env)
        assert result.returncode == 0
        data = assert_json_array(result.stdout)
        for item in data:
            assert_keys(item, FLAKY_SCHEMA)

    @test(f'storage/{name}: query_heal_stats returns array')
    def _(p=path, n=name):
        env = {'OVERUNITY_STORAGE_URL': '', 'OVERUNITY_STORAGE_TOKEN': ''}
        result = run_bash(f'source {p} && storage_query_heal_stats 30', env=env)
        assert result.returncode == 0
        data = assert_json_array(result.stdout)
        for item in data:
            assert_keys(item, HEAL_SCHEMA)

    @test(f'storage/{name}: query_health_score returns object')
    def _(p=path, n=name):
        env = {'OVERUNITY_STORAGE_URL': '', 'OVERUNITY_STORAGE_TOKEN': ''}
        result = run_bash(f'source {p} && storage_query_health_score 7', env=env)
        assert result.returncode == 0
        data = assert_json_object(result.stdout)
        assert_keys(data, HEALTH_SCHEMA)
```

- [ ] **Step 4: Run level 2 against `none` and `turso` (without URL)**

Run: `python3 tests/tck/test_storage.py`
Expected: All PASS — `none` returns empty arrays/objects, `turso` returns
empty arrays/objects when `OVERUNITY_STORAGE_URL` is unset

- [ ] **Step 5: Add level 3 semantic tests (gated on reachability)**

Append inside the loop:

```python
    # Level 3: semantics (requires infrastructure)
    if is_reachable('storage', name):
        @test(f'storage/{name}: flush then query round-trip')
        def _(p=path, n=name):
            import time
            fixture = '{"run_id":99999,"repo":"tck/test","commit":"abc123","branch":"main","started":"2026-01-01T00:00:00Z","finished":"2026-01-01T00:01:00Z","duration_s":60,"conclusion":"success","build_mode":"full","failure_class":null,"total_tests":10,"total_failed":0,"total_flaky":0,"total_heals":0,"health_score":1.0,"queue_time":null,"setup_time":null,"build_time":30,"test_time":30,"artifact_time":null,"phases":[],"heal_events":[]}'
            result = run_bash(f"source {p} && storage_flush '{fixture}'")
            assert result.returncode == 0, f'flush failed: {result.stderr}'
            time.sleep(1)
            result = run_bash(f'source {p} && storage_query_builds "2025-01-01" 100')
            builds = assert_json_array(result.stdout)
            assert any(b.get('run_id') == 99999 for b in builds), \
                f'flushed run_id=99999 not found in query results'
    else:
        print(f'  SKIP  storage/{name}: level 3 — infrastructure not reachable')
```

- [ ] **Step 6: Add footer**

```python
run_and_exit()
```

- [ ] **Step 7: Run full storage TCK**

Run: `python3 tests/tck/test_storage.py`
Expected: Level 1-2 PASS for none and turso, level 3 SKIP for both
(no infrastructure locally)

- [ ] **Step 8: Commit**

```bash
git add tests/tck/test_storage.py
git commit -m "feat(#68): add storage TCK — levels 1-3 for all storage backends Refs #68"
```

---

## Batch 2: Remaining backend types

### Task 3: `test_dashboard.py` — dashboard TCK

**Files:**
- Create: `tests/tck/test_dashboard.py`

**Interfaces:**
- Consumes: all `tck_common` helpers

- [ ] **Step 1: Write dashboard TCK**

```python
#!/usr/bin/env python3
"""Dashboard backend TCK — conformance tests for scripts/backends/dashboard/*/backend.sh"""

import sys
import os

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from tck_common import (
    discover_backends, backend_path, run_bash, check_function_exists,
    is_reachable, assert_json_object, test, failures, run_and_exit
)

DASHBOARD_FUNCTIONS = [
    'dashboard_read_progress',
    'dashboard_write_progress',
    'dashboard_read_phase',
    'dashboard_write_phase',
    'dashboard_write_phases',
    'dashboard_write_init',
]

backend_arg = sys.argv[1] if len(sys.argv) > 1 else None
backends = [backend_arg] if backend_arg else discover_backends('dashboard')

for name in backends:
    path = backend_path('dashboard', name)

    # Level 1: existence
    @test(f'dashboard/{name}: sources without error')
    def _(p=path):
        result = run_bash(f'source {p}')
        assert result.returncode == 0, f'source failed: {result.stderr}'

    for func in DASHBOARD_FUNCTIONS:
        @test(f'dashboard/{name}: {func} exists')
        def _(p=path, f=func):
            assert check_function_exists(p, f), f'{f} not declared as function'

    # Level 2: shape
    @test(f'dashboard/{name}: read_progress returns object')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'CI_DASHBOARD_TOKEN': ''}
        result = run_bash(f'source {p} && dashboard_read_progress', env=env)
        assert result.returncode == 0
        assert_json_object(result.stdout)

    @test(f'dashboard/{name}: write_progress accepts JSON')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'CI_DASHBOARD_TOKEN': ''}
        result = run_bash(f'source {p} && dashboard_write_progress \'{{"status":"ok"}}\'', env=env)
        assert result.returncode == 0

    @test(f'dashboard/{name}: read_phase returns object')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'CI_DASHBOARD_TOKEN': ''}
        result = run_bash(f'source {p} && dashboard_read_phase "test-phase"', env=env)
        assert result.returncode == 0
        assert_json_object(result.stdout)

    @test(f'dashboard/{name}: write_phase accepts key and JSON')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'CI_DASHBOARD_TOKEN': ''}
        result = run_bash(f'source {p} && dashboard_write_phase "test-phase" \'{{"status":"ok"}}\'', env=env)
        assert result.returncode == 0

    @test(f'dashboard/{name}: write_phases accepts JSON array')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'CI_DASHBOARD_TOKEN': ''}
        result = run_bash(f'source {p} && dashboard_write_phases \'[{{"key":"a","data":{{}}}}]\'', env=env)
        assert result.returncode == 0

    @test(f'dashboard/{name}: write_init accepts JSON')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'CI_DASHBOARD_TOKEN': ''}
        result = run_bash(f'source {p} && dashboard_write_init \'{{"run_id":1}}\'', env=env)
        assert result.returncode == 0

    # Level 3: semantics
    if is_reachable('dashboard', name):
        @test(f'dashboard/{name}: write then read round-trip')
        def _(p=path):
            payload = '{"tck_test":true,"run_id":99999}'
            result = run_bash(f'source {p} && dashboard_write_progress \'{payload}\'')
            assert result.returncode == 0
            result = run_bash(f'source {p} && dashboard_read_progress')
            data = assert_json_object(result.stdout)
            assert data.get('tck_test') is True, f'round-trip failed: {data}'
    else:
        print(f'  SKIP  dashboard/{name}: level 3 — infrastructure not reachable')

run_and_exit()
```

- [ ] **Step 2: Run dashboard TCK**

Run: `python3 tests/tck/test_dashboard.py`
Expected: All PASS for none, cloudflare, github-pages (level 1-2). Level 3 SKIP.

- [ ] **Step 3: Commit**

```bash
git add tests/tck/test_dashboard.py
git commit -m "feat(#68): add dashboard TCK Refs #68"
```

---

### Task 4: `test_events.py` — events TCK

**Files:**
- Create: `tests/tck/test_events.py`

**Interfaces:**
- Consumes: all `tck_common` helpers

- [ ] **Step 1: Write events TCK**

```python
#!/usr/bin/env python3
"""Events backend TCK — conformance tests for scripts/backends/events/*/backend.sh"""

import sys
import os

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from tck_common import (
    discover_backends, backend_path, run_bash, check_function_exists,
    is_reachable, assert_json_array, test, failures, run_and_exit
)

EVENTS_FUNCTIONS = [
    'events_emit',
    'events_query',
]

backend_arg = sys.argv[1] if len(sys.argv) > 1 else None
backends = [backend_arg] if backend_arg else discover_backends('events')

for name in backends:
    path = backend_path('events', name)

    # Level 1: existence
    @test(f'events/{name}: sources without error')
    def _(p=path):
        result = run_bash(f'source {p}')
        assert result.returncode == 0, f'source failed: {result.stderr}'

    for func in EVENTS_FUNCTIONS:
        @test(f'events/{name}: {func} exists')
        def _(p=path, f=func):
            assert check_function_exists(p, f), f'{f} not declared as function'

    # Level 2: shape
    @test(f'events/{name}: emit accepts type and JSON')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'OVERUNITY_EVENTS_BACKEND': name}
        result = run_bash(
            f'source {p} && events_emit "build.started" \'{{"run_id":1}}\'',
            env=env
        )
        assert result.returncode == 0

    @test(f'events/{name}: query returns array')
    def _(p=path):
        env = {'CI_DASHBOARD_URL': '', 'OVERUNITY_EVENTS_BACKEND': name}
        result = run_bash(
            f'source {p} && events_query "0" "build.*"',
            env=env
        )
        assert result.returncode == 0
        assert_json_array(result.stdout)

    # Level 3: semantics (not for webhook — push-only, no query)
    if name != 'webhook' and is_reachable('events', name):
        @test(f'events/{name}: emit then query round-trip')
        def _(p=path):
            import time
            ts = str(int(time.time() * 1000))
            result = run_bash(
                f'source {p} && events_emit "build.started" \'{{"run_id":99999,"tck":true}}\''
            )
            assert result.returncode == 0
            time.sleep(1)
            result = run_bash(f'source {p} && events_query "{ts}" "build.*"')
            events = assert_json_array(result.stdout)
            assert len(events) > 0, 'no events returned after emit'
    else:
        if name == 'webhook':
            print(f'  SKIP  events/{name}: level 3 — push-only backend, no query')
        else:
            print(f'  SKIP  events/{name}: level 3 — infrastructure not reachable')

run_and_exit()
```

- [ ] **Step 2: Run events TCK**

Run: `python3 tests/tck/test_events.py`
Expected: All PASS level 1-2. Level 3 SKIP.

- [ ] **Step 3: Commit**

```bash
git add tests/tck/test_events.py
git commit -m "feat(#68): add events TCK Refs #68"
```

---

### Task 5: `test_publish.py` — publish TCK

**Files:**
- Create: `tests/tck/test_publish.py`

**Interfaces:**
- Consumes: all `tck_common` helpers

- [ ] **Step 1: Write publish TCK**

```python
#!/usr/bin/env python3
"""Publish backend TCK — conformance tests for scripts/backends/publish/*/backend.sh"""

import sys
import os
import tempfile

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from tck_common import (
    discover_backends, backend_path, run_bash, check_function_exists,
    test, failures, run_and_exit
)

PUBLISH_FUNCTIONS = [
    'publish_upload',
    'publish_finalize',
    'publish_check',
]

backend_arg = sys.argv[1] if len(sys.argv) > 1 else None
backends = [backend_arg] if backend_arg else discover_backends('publish')

for name in backends:
    path = backend_path('publish', name)

    # Level 1: existence
    @test(f'publish/{name}: sources without error')
    def _(p=path):
        result = run_bash(f'source {p}')
        assert result.returncode == 0, f'source failed: {result.stderr}'

    for func in PUBLISH_FUNCTIONS:
        @test(f'publish/{name}: {func} exists')
        def _(p=path, f=func):
            assert check_function_exists(p, f), f'{f} not declared as function'

    # Level 2: shape
    @test(f'publish/{name}: check returns exit code')
    def _(p=path, n=name):
        env = {'OVERUNITY_PUBLISH_URL': '', 'OVERUNITY_PUBLISH_REPO': '',
               'GH_TOKEN': '', 'GITHUB_TOKEN': ''}
        result = run_bash(f'source {p} && publish_check', env=env)
        # none returns 0, others return 1 without config — both are valid
        assert result.returncode in (0, 1), f'unexpected exit code: {result.returncode}'

    @test(f'publish/{name}: upload accepts key and path')
    def _(p=path, n=name):
        env = {'OVERUNITY_PUBLISH_URL': '', 'OVERUNITY_PUBLISH_REPO': '',
               'GH_TOKEN': '', 'GITHUB_TOKEN': ''}
        with tempfile.NamedTemporaryFile(suffix='.txt', delete=False) as f:
            f.write(b'tck test')
            tmppath = f.name
        try:
            result = run_bash(f'source {p} && publish_upload "tck/test.txt" "{tmppath}"', env=env)
            assert result.returncode == 0, f'upload failed: {result.stderr}'
        finally:
            os.unlink(tmppath)

    # Level 3: not practical for publish — finalize does irreversible actions
    # (orphan push, R2 upload). Skip by design.
    print(f'  SKIP  publish/{name}: level 3 — publish actions are irreversible')

run_and_exit()
```

- [ ] **Step 2: Run publish TCK**

Run: `python3 tests/tck/test_publish.py`
Expected: All PASS level 1-2. Level 3 SKIP by design.

- [ ] **Step 3: Commit**

```bash
git add tests/tck/test_publish.py
git commit -m "feat(#68): add publish TCK Refs #68"
```

---

### Task 6: `test_cache.py` — cache TCK

**Files:**
- Create: `tests/tck/test_cache.py`

**Interfaces:**
- Consumes: all `tck_common` helpers

- [ ] **Step 1: Write cache TCK**

```python
#!/usr/bin/env python3
"""Cache backend TCK — conformance tests for scripts/backends/cache/*/backend.sh"""

import sys
import os

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from tck_common import (
    discover_backends, backend_path, run_bash, check_function_exists,
    is_reachable, test, failures, run_and_exit
)

CACHE_FUNCTIONS = [
    'cache_check',
    'cache_url',
]

backend_arg = sys.argv[1] if len(sys.argv) > 1 else None
backends = [backend_arg] if backend_arg else discover_backends('cache')

for name in backends:
    path = backend_path('cache', name)

    # Level 1: existence
    @test(f'cache/{name}: sources without error')
    def _(p=path):
        result = run_bash(f'source {p}')
        assert result.returncode == 0, f'source failed: {result.stderr}'

    for func in CACHE_FUNCTIONS:
        @test(f'cache/{name}: {func} exists')
        def _(p=path, f=func):
            assert check_function_exists(p, f), f'{f} not declared as function'

    # Level 2: shape
    @test(f'cache/{name}: check returns exit code')
    def _(p=path):
        result = run_bash(f'source {p} && cache_check')
        assert result.returncode in (0, 1), f'unexpected exit code: {result.returncode}'

    @test(f'cache/{name}: url returns string')
    def _(p=path):
        result = run_bash(f'source {p} && cache_url')
        assert result.returncode == 0
        # stdout is a URL string (possibly empty for none)
        assert isinstance(result.stdout.strip(), str)

    # Level 3: reachability test (URL actually responds)
    if is_reachable('cache', name):
        @test(f'cache/{name}: URL is reachable')
        def _(p=path):
            result = run_bash(f'source {p} && cache_check')
            assert result.returncode == 0, 'cache_check failed — mirror unreachable'
    else:
        print(f'  SKIP  cache/{name}: level 3 — mirror not reachable')

run_and_exit()
```

- [ ] **Step 2: Run cache TCK**

Run: `python3 tests/tck/test_cache.py`
Expected: All PASS level 1-2. Level 3 varies (r2-mirror checks Google mirror).

- [ ] **Step 3: Commit**

```bash
git add tests/tck/test_cache.py
git commit -m "feat(#68): add cache TCK Refs #68"
```

---

### Task 7: `test_counter.py` — counter TCK

**Files:**
- Create: `tests/tck/test_counter.py`

**Interfaces:**
- Consumes: all `tck_common` helpers

- [ ] **Step 1: Write counter TCK**

```python
#!/usr/bin/env python3
"""Counter backend TCK — conformance tests for scripts/backends/counter/*/backend.sh"""

import sys
import os

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from tck_common import (
    discover_backends, backend_path, run_bash, check_function_exists,
    is_reachable, assert_json_array, assert_json_object, assert_keys,
    test, failures, run_and_exit
)

COUNTER_FUNCTIONS = [
    'counter_record_build',
    'counter_record_heal',
    'counter_record_tests',
    'counter_query_sparkline',
    'counter_query_rates',
]

SPARKLINE_SCHEMA = {
    'ts': str,
    'value': (int, float),
    'run_id': int,
}

RATES_SCHEMA = {
    'metric': str,
    'window_days': int,
    'total': int,
    'succeeded': int,
    'rate': (int, float),
    'breakdown': dict,
}

backend_arg = sys.argv[1] if len(sys.argv) > 1 else None
backends = [backend_arg] if backend_arg else discover_backends('counter')

for name in backends:
    path = backend_path('counter', name)

    # Level 1: existence
    @test(f'counter/{name}: sources without error')
    def _(p=path):
        result = run_bash(f'source {p}')
        assert result.returncode == 0, f'source failed: {result.stderr}'

    for func in COUNTER_FUNCTIONS:
        @test(f'counter/{name}: {func} exists')
        def _(p=path, f=func):
            assert check_function_exists(p, f), f'{f} not declared as function'

    # Level 2: shape
    @test(f'counter/{name}: record_build accepts JSON')
    def _(p=path):
        env = {'OVERUNITY_COUNTER_URL': '', 'OVERUNITY_COUNTER_TOKEN': ''}
        result = run_bash(f'source {p} && counter_record_build \'{{"run_id":1}}\'', env=env)
        assert result.returncode == 0

    @test(f'counter/{name}: record_heal accepts JSON')
    def _(p=path):
        env = {'OVERUNITY_COUNTER_URL': '', 'OVERUNITY_COUNTER_TOKEN': ''}
        result = run_bash(
            f'source {p} && counter_record_heal \'{{"run_id":1,"heal_events":[]}}\'',
            env=env
        )
        assert result.returncode == 0

    @test(f'counter/{name}: record_tests accepts JSON')
    def _(p=path):
        env = {'OVERUNITY_COUNTER_URL': '', 'OVERUNITY_COUNTER_TOKEN': ''}
        result = run_bash(
            f'source {p} && counter_record_tests \'{{"run_id":1,"total_tests":10}}\'',
            env=env
        )
        assert result.returncode == 0

    @test(f'counter/{name}: query_sparkline returns array')
    def _(p=path):
        env = {'OVERUNITY_COUNTER_URL': '', 'OVERUNITY_COUNTER_TOKEN': ''}
        result = run_bash(f'source {p} && counter_query_sparkline build_duration 7', env=env)
        assert result.returncode == 0
        data = assert_json_array(result.stdout)
        for item in data:
            assert_keys(item, SPARKLINE_SCHEMA)

    @test(f'counter/{name}: query_rates returns object')
    def _(p=path):
        env = {'OVERUNITY_COUNTER_URL': '', 'OVERUNITY_COUNTER_TOKEN': ''}
        result = run_bash(f'source {p} && counter_query_rates heal_rate 7', env=env)
        assert result.returncode == 0
        # none returns {}, real backends return full schema
        stdout = result.stdout.strip()
        if stdout != '{}':
            data = assert_json_object(result.stdout)
            assert_keys(data, RATES_SCHEMA)
        else:
            assert_json_object(result.stdout)

    # Level 3: semantics
    if is_reachable('counter', name):
        @test(f'counter/{name}: record then query round-trip')
        def _(p=path):
            import time
            build_json = '{"run_id":99999,"repo":"tck/test","started":"2026-01-01T00:00:00Z","duration_s":60,"conclusion":"success","total_tests":10,"total_failed":0,"total_flaky":0,"health_score":1.0}'
            result = run_bash(f"source {p} && counter_record_build '{build_json}'")
            assert result.returncode == 0
            time.sleep(1)
            result = run_bash(f'source {p} && counter_query_sparkline build_duration 7')
            data = assert_json_array(result.stdout)
            assert len(data) > 0, 'no sparkline data after record'
    else:
        print(f'  SKIP  counter/{name}: level 3 — infrastructure not reachable')

run_and_exit()
```

- [ ] **Step 2: Run counter TCK**

Run: `python3 tests/tck/test_counter.py`
Expected: All PASS level 1-2. Level 3 SKIP.

- [ ] **Step 3: Commit**

```bash
git add tests/tck/test_counter.py
git commit -m "feat(#68): add counter TCK Refs #68"
```

---

## Batch 3: CI wiring and full validation

### Task 8: CI integration and full suite run

**Files:**
- Modify: `.github/workflows/ci-tests.yml`

**Interfaces:**
- Consumes: all test files in `tests/tck/`

- [ ] **Step 1: Add TCK step to ci-tests.yml**

Add after the existing `python3 tests/test-ci-scripts.py` step:

```yaml
      - run: python3 tests/tck/test_storage.py
      - run: python3 tests/tck/test_dashboard.py
      - run: python3 tests/tck/test_events.py
      - run: python3 tests/tck/test_publish.py
      - run: python3 tests/tck/test_cache.py
      - run: python3 tests/tck/test_counter.py
```

- [ ] **Step 2: Run full suite locally**

Run each TCK file and verify all pass:
```
python3 tests/tck/test_storage.py
python3 tests/tck/test_dashboard.py
python3 tests/tck/test_events.py
python3 tests/tck/test_publish.py
python3 tests/tck/test_cache.py
python3 tests/tck/test_counter.py
```

Also run the existing test suite to verify no regressions:
```
python3 tests/test-ci-scripts.py
```

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/ci-tests.yml
git commit -m "feat(#68): wire TCK suites into CI Refs #68"
```

---

## References

- [2026-12-06-backend-tck-design.md] — design spec this plan implements
- [scripts/backends/storage/INTERFACE.md] — storage contract
- [scripts/backends/dashboard/INTERFACE.md] — dashboard contract
- [scripts/backends/events/INTERFACE.md] — events contract
- [scripts/backends/publish/INTERFACE.md] — publish contract
- [scripts/backends/cache/INTERFACE.md] — cache contract
- [scripts/backends/counter/INTERFACE.md] — counter contract
- [tests/test-ci-scripts.py:2849-2940] — existing subprocess.run pattern
- [tests/test-ci-scripts.py:24-38] — test decorator pattern
- [GitHub #68] — Backend TCK suites
