# Flaky Test Detection Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #18 — Flaky test detection — provider-agnostic rerun-on-failure
**Issue group:** #18

**Goal:** Detect flaky tests by rerunning failed tests once; if they pass
on retry, classify as flaky (green build) instead of test failure (red
build).

**Architecture:** Insert a rerun block into `run_with_healing()` in
`run-with-progress.sh` after test-failure detection. Uses
`provider_parse_stats` to extract failed test names, calls new
`provider_rerun_failed_tests_cmd` for each provider, and integrates with
existing healing telemetry pipeline.

**Tech Stack:** Bash (run-with-progress.sh, build-level.sh, providers),
Python (read-config.py, update-progress.sh, assemble-storage-payload.py,
extract_failed_tests helper), YAML (reactor.yml, build-level.yml)

## Global Constraints

- Feature is opt-in via `build: { flaky-detection: true }` in overunity.yaml
- Single rerun attempt only — a test that fails twice is broken
- Exit 0 on successful rerun — flaky tests don't block CI
- All telemetry markers must be appended to `$LOGFILE` for downstream consumption
- Temp files cleaned up in existing cleanup trap

---

## Batch 1: Config propagation and core orchestration

### Task 1: Config key and propagation chain

**Files:**
- Modify: `scripts/read-config.py:87-119` (add flaky-detection to resolve_config)
- Modify: `.github/workflows/build-level.yml:199-207` (add env var to Build step)
- Modify: `scripts/build-level.sh:189-208` (export OVERUNITY_REPO and OVERUNITY_BUILD_FILE)
- Test: `tests/test-ci-scripts.py` (add config parse test)

**Interfaces:**
- Consumes: existing `build.get()` pattern in read-config.py
- Produces: `OVERUNITY_FLAKY_DETECTION` env var available in run-with-progress.sh; `OVERUNITY_REPO` and `OVERUNITY_BUILD_FILE` env vars set per-repo

- [ ] **Step 1: Write failing test for flaky-detection config key**

Add to `tests/test-ci-scripts.py`:

```python
@test('read-config: flaky-detection defaults to false')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        yaml.dump({'org': 'test', 'build': {'provider': 'maven'}}, f)
        f.flush()
        result = subprocess.run(
            [sys.executable, READ_CONFIG, '--config', f.name, '--json'],
            capture_output=True, text=True)
        config = json.loads(result.stdout)
        assert config.get('flaky-detection') == 'False', f"Expected 'False', got {config.get('flaky-detection')}"
    os.unlink(f.name)

@test('read-config: flaky-detection=true propagates')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        yaml.dump({'org': 'test', 'build': {'provider': 'maven', 'flaky-detection': True}}, f)
        f.flush()
        result = subprocess.run(
            [sys.executable, READ_CONFIG, '--config', f.name, '--json'],
            capture_output=True, text=True)
        config = json.loads(result.stdout)
        assert config.get('flaky-detection') == 'True', f"Expected 'True', got {config.get('flaky-detection')}"
    os.unlink(f.name)
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep flaky-detection`
Expected: FAIL — `flaky-detection` key not in config output

- [ ] **Step 3: Add flaky-detection to read-config.py**

In `scripts/read-config.py`, inside the `resolve_config()` dict (after line ~119, alongside other `build.get()` entries), add:

```python
'flaky-detection': str(build.get('flaky-detection', False)),
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep flaky-detection`
Expected: PASS for both tests

- [ ] **Step 5: Add OVERUNITY_FLAKY_DETECTION to build-level.yml env block**

In `.github/workflows/build-level.yml`, in the Build step's `env:` block (line ~199), add:

```yaml
OVERUNITY_FLAKY_DETECTION: ${{ steps.config.outputs.flaky-detection }}
```

- [ ] **Step 6: Export OVERUNITY_REPO and OVERUNITY_BUILD_FILE in build-level.sh**

In `scripts/build-level.sh`, inside the `for repo in $REPOS` loop (line ~189), before the call to `run-with-progress.sh` (line ~208), add:

```bash
export OVERUNITY_REPO="$repo"
export OVERUNITY_BUILD_FILE="$BF"
```

- [ ] **Step 7: Commit**

```bash
git add scripts/read-config.py .github/workflows/build-level.yml scripts/build-level.sh tests/test-ci-scripts.py
git commit -m "feat(#18): config propagation for flaky-detection

Add flaky-detection config key to read-config.py, wire through
build-level.yml env block, export OVERUNITY_REPO and OVERUNITY_BUILD_FILE
per-repo in build-level.sh. Refs #18"
```

### Task 2: extract_failed_tests helper and flaky rerun block in run-with-progress.sh

**Files:**
- Modify: `scripts/run-with-progress.sh:140-170` (add extract_failed_tests function)
- Modify: `scripts/run-with-progress.sh:412-416` (insert flaky rerun block)
- Modify: `scripts/run-with-progress.sh:155-165` (add temp file cleanup to trap)
- Test: `tests/test-ci-scripts.py` (add flaky rerun integration tests)

**Interfaces:**
- Consumes: `OVERUNITY_FLAKY_DETECTION`, `OVERUNITY_REPO`, `OVERUNITY_BUILD_FILE` env vars from Task 1; `provider_parse_stats()` from existing providers; `provider_rerun_failed_tests_cmd()` from Task 3
- Produces: `extract_failed_tests(logfile, output_file)` function; `[FAILURE_CLASS] flaky_test`, `[FLAKY_TESTS] ...`, `[HEAL_EVENT] ...` markers in `$LOGFILE`

- [ ] **Step 1: Write failing integration test for flaky rerun success**

Add to `tests/test-ci-scripts.py`:

```python
@test('flaky-detection: successful rerun exits 0 with flaky_test class')
def _():
    with tempfile.TemporaryDirectory() as td:
        # Create a mock provider that reports test failure then passes on rerun
        provider = os.path.join(td, 'provider.sh')
        with open(provider, 'w') as f:
            f.write('''
provider_test_failure_patterns() { echo "TESTS FAILED"; }
provider_code_failure_patterns() { echo "COMPILATION ERROR"; }
provider_parse_stats() {
    echo '{"test_results": [{"test_name": "com.example.FooTest.testBar", "test_class": "com.example.FooTest", "status": "failed", "duration_ms": 100}]}'
}
provider_rerun_failed_tests_cmd() {
    echo "echo RERUN_PASS"
}
''')
        # Create a build script that fails with test failure pattern
        build_script = os.path.join(td, 'build.sh')
        with open(build_script, 'w') as f:
            f.write('echo "TESTS FAILED"; exit 1\n')
        # Run run-with-progress.sh
        env = os.environ.copy()
        env['OVERUNITY_BUILD_PROVIDER'] = ''
        env['OVERUNITY_FLAKY_DETECTION'] = 'true'
        env['OVERUNITY_REPO'] = 'test-repo'
        env['OVERUNITY_BUILD_FILE'] = 'pom.xml'
        env['BASH_ENV'] = provider
        result = subprocess.run(
            ['bash', os.path.join(REPO_ROOT, 'scripts', 'run-with-progress.sh'),
             'test-phase', 'bash', build_script],
            capture_output=True, text=True, env=env, cwd=td)
        assert result.returncode == 0, f"Expected exit 0, got {result.returncode}\nstdout: {result.stdout}\nstderr: {result.stderr}"
        logfile = os.path.join('/tmp', 'phase-test-phase.log')
        if os.path.exists(logfile):
            log = open(logfile).read()
            assert '[FAILURE_CLASS] flaky_test' in log, f"Missing flaky_test marker in log"
```

- [ ] **Step 2: Write failing integration test for flaky rerun failure**

```python
@test('flaky-detection: failed rerun exits non-zero with test_failure class')
def _():
    with tempfile.TemporaryDirectory() as td:
        provider = os.path.join(td, 'provider.sh')
        with open(provider, 'w') as f:
            f.write('''
provider_test_failure_patterns() { echo "TESTS FAILED"; }
provider_code_failure_patterns() { echo "COMPILATION ERROR"; }
provider_parse_stats() {
    echo '{"test_results": [{"test_name": "com.example.FooTest.testBar", "test_class": "com.example.FooTest", "status": "failed", "duration_ms": 100}]}'
}
provider_rerun_failed_tests_cmd() {
    echo "echo TESTS FAILED; exit 1"
}
''')
        build_script = os.path.join(td, 'build.sh')
        with open(build_script, 'w') as f:
            f.write('echo "TESTS FAILED"; exit 1\n')
        env = os.environ.copy()
        env['OVERUNITY_BUILD_PROVIDER'] = ''
        env['OVERUNITY_FLAKY_DETECTION'] = 'true'
        env['OVERUNITY_REPO'] = 'test-repo'
        env['OVERUNITY_BUILD_FILE'] = 'pom.xml'
        env['BASH_ENV'] = provider
        result = subprocess.run(
            ['bash', os.path.join(REPO_ROOT, 'scripts', 'run-with-progress.sh'),
             'test-phase', 'bash', build_script],
            capture_output=True, text=True, env=env, cwd=td)
        assert result.returncode != 0, f"Expected non-zero exit"
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep flaky-detection`
Expected: FAIL

- [ ] **Step 4: Add extract_failed_tests function to run-with-progress.sh**

Add after the provider sourcing block (after line ~143), before the DEFER_RESULT handling:

```bash
extract_failed_tests() {
  local logfile="$1"
  local output_file="$2"
  local stats_json
  stats_json=$(provider_parse_stats "$logfile" 2>/dev/null || echo '{}')
  python3 -c "
import json, sys
try:
    stats = json.loads('''$stats_json''')
    failed = [t['test_name'] for t in stats.get('test_results', []) if t.get('status') == 'failed']
    if failed:
        with open('$output_file', 'w') as f:
            f.write('\n'.join(failed) + '\n')
except Exception:
    pass
"
}
```

- [ ] **Step 5: Insert flaky rerun block in run_with_healing()**

In `run_with_healing()`, replace the test failure block (lines 412-417):

```bash
  if grep -qE "$TEST_FAILURE_PATTERN" "$LOGFILE" 2>/dev/null; then
    if [ "${OVERUNITY_FLAKY_DETECTION:-}" = "true" ] &&
       type -t provider_rerun_failed_tests_cmd >/dev/null 2>&1; then
      FAILED_TESTS_FILE="/tmp/failed-tests-$(echo "$PHASE" | tr ' :+/()' '------').txt"
      extract_failed_tests "$LOGFILE" "$FAILED_TESTS_FILE"
      if [ -s "$FAILED_TESTS_FILE" ]; then
        echo "::notice::[$PHASE] Flaky detection: rerunning $(wc -l < "$FAILED_TESTS_FILE" | tr -d ' ') failed test(s)"
        RERUN_CMD=$(provider_rerun_failed_tests_cmd "$OVERUNITY_REPO" "$OVERUNITY_BUILD_FILE" "$FAILED_TESTS_FILE")
        RERUN_LOG="/tmp/rerun-$(echo "$PHASE" | tr ' :+/()' '------').log"
        eval "$RERUN_CMD" 2>&1 | tee "$RERUN_LOG"
        RERUN_EXIT=${PIPESTATUS[0]}
        if [ "$RERUN_EXIT" -eq 0 ]; then
          FLAKY_NAMES=$(paste -sd, "$FAILED_TESTS_FILE")
          echo "[FAILURE_CLASS] flaky_test" >> "$LOGFILE"
          echo "[FLAKY_TESTS] $FLAKY_NAMES" >> "$LOGFILE"
          echo "[HEAL_EVENT] {\"error_class\":\"flaky_test\",\"remedy\":\"rerun_failed_tests\",\"outcome\":\"success\",\"tests\":\"$FLAKY_NAMES\"}" >> "$LOGFILE"
          echo "::notice::[$PHASE] Flaky tests detected — rerun passed ($FLAKY_NAMES)"
          EXIT_CODE=0
          return 0
        fi
        echo "::warning::[$PHASE] Flaky rerun also failed — marking as test_failure"
      fi
    fi
    echo "::error::[$PHASE] Test failure — code fix required"
    echo "[FAILURE_CLASS] test_failure" >> "$LOGFILE"
    return $EXIT_CODE
  fi
```

- [ ] **Step 6: Add temp file cleanup to cleanup trap**

In the `cleanup()` function (line ~156), add before the dashboard update:

```bash
  rm -f "/tmp/failed-tests-$(echo "$PHASE" | tr ' :+/()' '------').txt" \
        "/tmp/rerun-$(echo "$PHASE" | tr ' :+/()' '------').log"
```

- [ ] **Step 7: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep flaky-detection`
Expected: PASS for both tests

Run: `python3 tests/test-ci-scripts.py`
Expected: All existing tests still pass

- [ ] **Step 8: Commit**

```bash
git add scripts/run-with-progress.sh tests/test-ci-scripts.py
git commit -m "feat(#18): flaky test rerun in run_with_healing

Add extract_failed_tests() helper and flaky rerun block.
On test failure with flaky-detection enabled: extract failed tests
via provider_parse_stats, rerun via provider_rerun_failed_tests_cmd,
classify as flaky_test on success. Refs #18"
```

## Batch 2: Provider rerun commands

### Task 3: provider_rerun_failed_tests_cmd for all 5 providers + INTERFACE.md

**Files:**
- Modify: `scripts/providers/INTERFACE.md` (document new optional function)
- Modify: `scripts/providers/maven/provider.sh` (add rerun function)
- Modify: `scripts/providers/npm/provider.sh` (add rerun function)
- Modify: `scripts/providers/gradle/provider.sh` (add rerun function)
- Modify: `scripts/providers/rust/provider.sh` (add rerun function)
- Modify: `scripts/providers/dotnet/provider.sh` (add rerun function)
- Test: `tests/test-ci-scripts.py` (add per-provider rerun command tests)

**Interfaces:**
- Consumes: failed test names file (one test name per line)
- Produces: `provider_rerun_failed_tests_cmd(repo, build_file, failed_tests_file)` → command string for all 5 providers

- [ ] **Step 1: Write failing tests for all 5 provider rerun commands**

Add to `tests/test-ci-scripts.py`:

```python
@test('provider rerun: maven converts test names to Surefire format')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write('com.example.FooTest.testBar\ncom.example.BazTest.testQux\n')
        f.flush()
        result = subprocess.run(
            ['bash', '-c', f'source {REPO_ROOT}/scripts/providers/maven/provider.sh && provider_rerun_failed_tests_cmd myrepo myrepo/pom.xml {f.name}'],
            capture_output=True, text=True)
        cmd = result.stdout.strip()
        assert 'com.example.FooTest#testBar' in cmd, f"Missing Surefire format: {cmd}"
        assert 'com.example.BazTest#testQux' in cmd, f"Missing second test: {cmd}"
        assert '-f myrepo/pom.xml' in cmd, f"Missing build file: {cmd}"
    os.unlink(f.name)

@test('provider rerun: npm escapes regex metacharacters')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write('should handle (edge cases)\nworks with [brackets]\n')
        f.flush()
        result = subprocess.run(
            ['bash', '-c', f'source {REPO_ROOT}/scripts/providers/npm/provider.sh && provider_rerun_failed_tests_cmd myrepo myrepo/package.json {f.name}'],
            capture_output=True, text=True)
        cmd = result.stdout.strip()
        assert '\\(' in cmd or '\\[' in cmd, f"Metacharacters not escaped: {cmd}"
    os.unlink(f.name)

@test('provider rerun: gradle uses per-test --tests flags')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write('com.example.FooTest.testBar\ncom.example.BazTest.testQux\n')
        f.flush()
        result = subprocess.run(
            ['bash', '-c', f'source {REPO_ROOT}/scripts/providers/gradle/provider.sh && provider_rerun_failed_tests_cmd myrepo myrepo/build.gradle {f.name}'],
            capture_output=True, text=True)
        cmd = result.stdout.strip()
        assert cmd.count('--tests') >= 2, f"Expected multiple --tests flags: {cmd}"
    os.unlink(f.name)

@test('provider rerun: rust uses --exact flag')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write('module::test_connection\nmodule::test_timeout\n')
        f.flush()
        result = subprocess.run(
            ['bash', '-c', f'source {REPO_ROOT}/scripts/providers/rust/provider.sh && provider_rerun_failed_tests_cmd myrepo myrepo/Cargo.toml {f.name}'],
            capture_output=True, text=True)
        cmd = result.stdout.strip()
        assert '--exact' in cmd, f"Missing --exact: {cmd}"
    os.unlink(f.name)

@test('provider rerun: dotnet uses exact match operator')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write('MyNamespace.MyTest.TestMethod\n')
        f.flush()
        result = subprocess.run(
            ['bash', '-c', f'source {REPO_ROOT}/scripts/providers/dotnet/provider.sh && provider_rerun_failed_tests_cmd myrepo myrepo/Test.csproj {f.name}'],
            capture_output=True, text=True)
        cmd = result.stdout.strip()
        assert 'FullyQualifiedName=' in cmd, f"Missing exact match operator: {cmd}"
        assert '~' not in cmd.split('FullyQualifiedName')[1][:2], f"Uses contains (~) instead of exact (=): {cmd}"
    os.unlink(f.name)
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider rerun'`
Expected: FAIL for all 5 tests

- [ ] **Step 3: Implement Maven provider_rerun_failed_tests_cmd**

Add to `scripts/providers/maven/provider.sh`:

```bash
provider_rerun_failed_tests_cmd() {
  local repo="$1"
  local build_file="$2"
  local failed_tests_file="$3"
  local tests=""
  while IFS= read -r line; do
    [ -z "$line" ] && continue
    # Convert com.example.FooTest.testBar → com.example.FooTest#testBar
    local converted
    converted=$(echo "$line" | sed 's/\.\([^.]*\)$/#\1/')
    if [ -z "$tests" ]; then
      tests="$converted"
    else
      tests="$tests,$converted"
    fi
  done < "$failed_tests_file"
  echo "mvn test -f $build_file -Dtest=$tests ${OVERUNITY_BUILD_FLAGS:-} --batch-mode -ntp"
}
```

- [ ] **Step 4: Implement npm provider_rerun_failed_tests_cmd**

Add to `scripts/providers/npm/provider.sh`:

```bash
provider_rerun_failed_tests_cmd() {
  local repo="$1"
  local build_file="$2"
  local failed_tests_file="$3"
  local pattern=""
  while IFS= read -r line; do
    [ -z "$line" ] && continue
    # Regex-escape metacharacters for --testNamePattern
    local escaped
    escaped=$(printf '%s' "$line" | sed 's/[.[\(*+?{|^$\\]/\\&/g')
    if [ -z "$pattern" ]; then
      pattern="$escaped"
    else
      pattern="$pattern|$escaped"
    fi
  done < "$failed_tests_file"
  echo "cd $repo && npx jest --testNamePattern \"$pattern\""
}
```

- [ ] **Step 5: Implement Gradle provider_rerun_failed_tests_cmd**

Add to `scripts/providers/gradle/provider.sh`:

```bash
provider_rerun_failed_tests_cmd() {
  local repo="$1"
  local build_file="$2"
  local failed_tests_file="$3"
  local tests_flags=""
  while IFS= read -r line; do
    [ -z "$line" ] && continue
    tests_flags="$tests_flags --tests \"$line\""
  done < "$failed_tests_file"
  echo "cd $repo && gradle test $tests_flags"
}
```

- [ ] **Step 6: Implement Rust provider_rerun_failed_tests_cmd**

Add to `scripts/providers/rust/provider.sh`:

```bash
provider_rerun_failed_tests_cmd() {
  local repo="$1"
  local build_file="$2"
  local failed_tests_file="$3"
  local test_names=""
  while IFS= read -r line; do
    [ -z "$line" ] && continue
    test_names="$test_names $line"
  done < "$failed_tests_file"
  echo "cd $repo && cargo test --exact $test_names"
}
```

- [ ] **Step 7: Implement dotnet provider_rerun_failed_tests_cmd**

Add to `scripts/providers/dotnet/provider.sh`:

```bash
provider_rerun_failed_tests_cmd() {
  local repo="$1"
  local build_file="$2"
  local failed_tests_file="$3"
  local filter=""
  while IFS= read -r line; do
    [ -z "$line" ] && continue
    if [ -z "$filter" ]; then
      filter="FullyQualifiedName=$line"
    else
      filter="$filter|FullyQualifiedName=$line"
    fi
  done < "$failed_tests_file"
  echo "dotnet test $build_file --filter \"$filter\""
}
```

- [ ] **Step 8: Update INTERFACE.md**

Add to `scripts/providers/INTERFACE.md` in the Optional Functions table:

```markdown
| `provider_rerun_failed_tests_cmd` | `repo build_file failed_tests_file` | Command string | Build a command to rerun only the tests listed in `failed_tests_file` (one test identifier per line). Must handle provider-specific precision: Maven uses Surefire `Class#method` format, npm regex-escapes test names, Gradle uses per-test `--tests` flags, Rust uses `--exact`, dotnet uses `FullyQualifiedName=` exact match. |
```

- [ ] **Step 9: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider rerun'`
Expected: PASS for all 5 tests

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 10: Commit**

```bash
git add scripts/providers/maven/provider.sh scripts/providers/npm/provider.sh scripts/providers/gradle/provider.sh scripts/providers/rust/provider.sh scripts/providers/dotnet/provider.sh scripts/providers/INTERFACE.md tests/test-ci-scripts.py
git commit -m "feat(#18): provider_rerun_failed_tests_cmd for all 5 providers

Maven: Surefire Class#method format
npm: regex-escaped --testNamePattern
Gradle: per-test --tests flags
Rust: --exact matching
dotnet: FullyQualifiedName= exact match
Refs #18"
```

## Batch 3: Telemetry pipeline integration

### Task 4: update-progress.sh and assemble-storage-payload.py telemetry

**Files:**
- Modify: `scripts/update-progress.sh:211,224,266,284,293` (OTel map and task.type)
- Modify: `scripts/assemble-storage-payload.py` (flaky_test stats handling)
- Test: `tests/test-ci-scripts.py` (add telemetry integration tests)

**Interfaces:**
- Consumes: `[FAILURE_CLASS] flaky_test`, `[FLAKY_TESTS] ...`, `[HEAL_EVENT] ...` markers from Task 2
- Produces: correct OTel attributes (`task.run.result: 'success'`, `task.type: 'test'`) and storage payload (`tests_failed=0`, `tests_flaky=N`) for flaky builds

- [ ] **Step 1: Write failing test for OTel flaky_test mapping**

Add to `tests/test-ci-scripts.py`:

```python
@test('update-progress: flaky_test maps to OTel success')
def _():
    # Verify the otel_map in update-progress.sh includes flaky_test → success
    with open(os.path.join(REPO_ROOT, 'scripts', 'update-progress.sh')) as f:
        content = f.read()
    assert "'flaky_test': 'success'" in content, "flaky_test not in OTel map or not mapped to success"
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'update-progress'`
Expected: FAIL

- [ ] **Step 3: Add flaky_test to OTel map in update-progress.sh**

In `scripts/update-progress.sh`, update both `otel_map` dicts (lines ~211 and ~266):

From:
```python
otel_map = {'code_failure': 'failure', 'test_failure': 'failure', 'infra_failure': 'error', 'infra_healed': 'error', 'stale_cache': 'error', 'timeout': 'timeout', 'unknown': 'failure'}
```

To:
```python
otel_map = {'code_failure': 'failure', 'test_failure': 'failure', 'infra_failure': 'error', 'infra_healed': 'error', 'stale_cache': 'error', 'timeout': 'timeout', 'unknown': 'failure', 'flaky_test': 'success'}
```

- [ ] **Step 4: Add flaky_test to task.type classification**

In `scripts/update-progress.sh`, update both `task.type` lines (lines ~224 and ~293):

From:
```python
data['cicd.pipeline.task.type'] = 'test' if (fc == 'test_failure' or tf > 0 or (tr > 0 and tfl > 0)) else 'build'
```

To:
```python
data['cicd.pipeline.task.type'] = 'test' if (fc == 'test_failure' or fc == 'flaky_test' or tf > 0 or (tr > 0 and tfl > 0)) else 'build'
```

- [ ] **Step 5: Update assemble-storage-payload.py for flaky stats**

In `scripts/assemble-storage-payload.py`, find where `tests_failed` is set from stats and add:

```python
# When flaky_test, the original stats show failures but the build is green
if fc == 'flaky_test':
    phase_data['tests_failed'] = 0
    flaky_names = re.search(r'\[FLAKY_TESTS\]\s+(.*)', log)
    if flaky_names:
        phase_data['tests_flaky'] = len(flaky_names.group(1).split(','))
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'update-progress'`
Expected: PASS

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 7: Commit**

```bash
git add scripts/update-progress.sh scripts/assemble-storage-payload.py tests/test-ci-scripts.py
git commit -m "feat(#18): telemetry pipeline integration for flaky_test

Add flaky_test to OTel map (success), task.type classification,
and storage payload (tests_failed=0, tests_flaky=N). Refs #18"
```

### Task 5: Documentation

**Files:**
- Modify: `docs/configuration.md` (add flaky-detection config docs)

- [ ] **Step 1: Add flaky-detection to docs/configuration.md**

Add a section under the build configuration:

```markdown
### Flaky test detection

```yaml
build:
  flaky-detection: true  # default: false
```

When enabled, overunity automatically retries failed tests once. If the
rerun passes, the build is marked as success and the flaky tests are
recorded in telemetry for tracking.

**How it works:**
1. Build runs normally
2. If tests fail, overunity extracts the failed test names
3. Only the failed tests are rerun
4. If the rerun passes → build is green, tests are classified as flaky
5. If the rerun fails → build stays red (genuine test failure)

**Surefire interaction:** If your Maven project uses
`rerunFailingTestsCount` in Surefire configuration, disable it when
enabling `flaky-detection` to avoid redundant retries. Overunity's
flaky detection replaces the need for Surefire-level retries.

**Supported providers:** Maven, npm, Gradle, Rust, dotnet.
```

- [ ] **Step 2: Commit**

```bash
git add docs/configuration.md
git commit -m "docs(#18): document flaky-detection configuration Refs #18"
```

## References

- [2026-12-07-flaky-test-detection-design.md] — design spec this plan implements
- scripts/run-with-progress.sh:391-469 — run_with_healing() flow
- scripts/run-with-progress.sh:412-416 — test failure detection insertion point
- scripts/providers/INTERFACE.md — provider function contracts
- scripts/providers/maven/provider.sh:199-306 — Maven parse_stats
- scripts/providers/npm/provider.sh:83-129 — npm parse_stats
- scripts/read-config.py:87-119 — config resolution
- scripts/update-progress.sh:211,266 — OTel maps
- scripts/build-level.sh:189-209 — per-repo build loop
- .github/workflows/build-level.yml:199-207 — Build step env
- GitHub #18 — focal issue
- GitHub #26 — downstream flaky test tracker
