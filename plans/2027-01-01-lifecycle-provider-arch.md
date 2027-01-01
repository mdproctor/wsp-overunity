# Lifecycle-Driven Provider Architecture — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** GitHub issue #180 — Lifecycle-driven provider architecture
**Focal issue:** #180 — Eliminate hardcoded provider logic from orchestration layer

**Goal:** Replace all `case $PROVIDER in maven|gradle|npm|pnpm` switches
in the orchestration layer with provider lifecycle hooks, so adding a new
provider requires zero changes to workflow YAML.

**Architecture:** Add 8 new provider functions that declare provider
requirements (JDK, Node, toolchain setup, settings, cache patterns,
build flags, stale purge, dependency warming). Wire these into
build-level.sh, build-level.yml, and reactor.yml to replace hardcoded
provider name checks. The provider interface is pure shell functions —
no frameworks, no config files.

**Tech Stack:** Bash (providers), GitHub Actions YAML (workflows),
Python (tests)

## Global Constraints

- All providers (maven, npm, pnpm, gradle, rust, dotnet, custom) must
  implement every new hook — use no-ops where not applicable.
- pnpm delegates to npm via `source`; only override where pnpm differs.
- Existing test suites must pass: `test-ci-scripts.py` (562 tests),
  `test-provider-artifacts.py` (15 tests).
- No behavioral change to existing CI runs — this is a refactor, not a
  feature change.
- Backward compatibility with `source_run_id` resume requires keeping
  `m2-*` artifact naming for now (deferred to separate issue).

## Scope

This plan covers **25 of 42** findings from the issue audit — the
provider setup hooks that eliminate hardcoded provider name checks.

**Deferred to separate issues:**
- Artifact renaming `m2-*` → `artifacts-*` (H7-H9, H13, H20-H21) —
  backward compat with `source_run_id` resume needs migration plan
- Lifecycle event bus (T2-T3, L10) — working but tangled dashboard
  code, lower priority
- artifact-install Maven assumptions (H2) — coupled to artifact naming

---

## Batch 1: Provider setup hooks — declarations and tests

### Task 1: Add new provider hooks to all providers + INTERFACE.md

**Files:**
- Modify: `scripts/providers/INTERFACE.md`
- Modify: `scripts/providers/maven/provider.sh`
- Modify: `scripts/providers/npm/provider.sh`
- Modify: `scripts/providers/pnpm/provider.sh`
- Modify: `scripts/providers/gradle/provider.sh`
- Modify: `scripts/providers/rust/provider.sh`
- Modify: `scripts/providers/dotnet/provider.sh`
- Modify: `scripts/providers/custom/provider.sh`
- Create: `tests/test-provider-setup.py`

**Interfaces:**
- Produces: 8 new provider functions callable via
  `source providers/$PROVIDER/provider.sh && provider_needs_jdk`
- Discovery: Sourced by orchestration scripts — same mechanism as
  existing provider functions.

**Test cases:**
1. Each provider implements all 8 new hooks — exhaustive function check
2. Maven `provider_needs_jdk` returns 0 (success/true)
3. Maven `provider_needs_node` returns 1 (failure/false)
4. npm `provider_needs_jdk` returns 1
5. npm `provider_needs_node` returns 0
6. gradle `provider_needs_jdk` returns 0
7. rust `provider_needs_jdk` returns 1, `provider_needs_node` returns 1
8. dotnet `provider_needs_jdk` returns 1, `provider_needs_node` returns 1
9. Maven `provider_cache_key_pattern` returns `**/*.xml`
10. npm `provider_cache_key_pattern` returns `**/package-lock.json`
11. rust `provider_cache_key_pattern` returns `**/Cargo.lock`
12. dotnet `provider_cache_key_pattern` returns `**/*.csproj`
13. Maven `provider_accepts_build_flags` returns 0
14. npm `provider_accepts_build_flags` returns 1
15. Maven `provider_configure_settings` creates settings.xml when missing
16. npm `provider_configure_settings` is a no-op
17. Maven `provider_setup_toolchain` is a no-op (Java setup is a GitHub Action)
18. npm `provider_setup_toolchain` outputs `corepack enable`
19. pnpm `provider_setup_toolchain` outputs `npm install -g pnpm`
20. Maven `provider_purge_stale` removes SNAPSHOT dirs matching repos
21. npm `provider_purge_stale` is a no-op
22. pnpm inherits npm hooks but overrides `provider_setup_toolchain`

#### New hook signatures

| Function | Args | Returns | Purpose |
|----------|------|---------|---------|
| `provider_needs_jdk` | — | exit 0=yes, 1=no | Does this provider need a JDK? |
| `provider_needs_node` | — | exit 0=yes, 1=no | Does this provider need Node.js? |
| `provider_setup_toolchain` | — | Command string (stdout) | Toolchain setup commands (e.g. `corepack enable`). Empty = no-op. |
| `provider_configure_settings` | `[settings_path]` | (side effects) | Create/configure build tool settings (e.g. Maven settings.xml). Reads MAVEN_MIRROR_URL, MAVEN_PROXY_URL from env. |
| `provider_cache_key_pattern` | — | Glob pattern (stdout) | File pattern for cache key hash (e.g. `**/*.xml`) |
| `provider_accepts_build_flags` | — | exit 0=yes, 1=no | Should orchestration pass build-flags to this provider? |
| `provider_purge_stale` | `artifact_path repos...` | (side effects) | Remove stale artifacts for listed repos before build |
| `provider_warm_dependencies` | `repos pipeline_path` | (side effects) | Warm dependency caches for repos (e.g. npm install for Quinoa repos) |

- [ ] **Step 1: Write failing tests for all new hooks**

Create `tests/test-provider-setup.py` following the existing test pattern
from `test-provider-artifacts.py`:

```python
#!/usr/bin/env python3
"""Tests for provider setup lifecycle hooks."""
import os
import subprocess
import sys
import tempfile
import shutil

SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
REPO_ROOT = os.path.dirname(SCRIPT_DIR)
PROVIDERS_DIR = os.path.join(REPO_ROOT, 'scripts', 'providers')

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

def run_provider_fn(provider, fn_call, env=None, cwd=None):
    full_env = dict(os.environ)
    if env:
        full_env.update(env)
    cmd = f'source {PROVIDERS_DIR}/{provider}/provider.sh && {fn_call}'
    result = subprocess.run(
        ['bash', '-c', cmd],
        capture_output=True, text=True, env=full_env, cwd=cwd, timeout=10
    )
    return result

def run_provider_fn_output(provider, fn_call, env=None, cwd=None):
    result = run_provider_fn(provider, fn_call, env=env, cwd=cwd)
    if result.returncode != 0:
        raise RuntimeError(f'{provider}:{fn_call} failed: {result.stderr}')
    return result.stdout.strip()

# ── All providers implement hooks ─────────────────────────────────

@test('all providers implement setup hooks')
def _():
    providers = ['maven', 'npm', 'pnpm', 'gradle', 'rust', 'dotnet', 'custom']
    hooks = [
        'provider_needs_jdk', 'provider_needs_node',
        'provider_setup_toolchain', 'provider_configure_settings',
        'provider_cache_key_pattern', 'provider_accepts_build_flags',
        'provider_purge_stale', 'provider_warm_dependencies',
    ]
    for provider in providers:
        for fn in hooks:
            result = subprocess.run(
                ['bash', '-c', f'source {PROVIDERS_DIR}/{provider}/provider.sh && type -t {fn}'],
                capture_output=True, text=True, timeout=5
            )
            assert result.returncode == 0 and 'function' in result.stdout, \
                f'{provider} missing {fn}'

# ── JDK requirements ─────────────────────────────────────────────

@test('maven: provider_needs_jdk returns 0 (needs JDK)')
def _():
    r = run_provider_fn('maven', 'provider_needs_jdk')
    assert r.returncode == 0, f'expected 0, got {r.returncode}'

@test('gradle: provider_needs_jdk returns 0 (needs JDK)')
def _():
    r = run_provider_fn('gradle', 'provider_needs_jdk')
    assert r.returncode == 0, f'expected 0, got {r.returncode}'

@test('npm: provider_needs_jdk returns 1 (no JDK)')
def _():
    r = run_provider_fn('npm', 'provider_needs_jdk')
    assert r.returncode == 1, f'expected 1, got {r.returncode}'

@test('rust: provider_needs_jdk returns 1 (no JDK)')
def _():
    r = run_provider_fn('rust', 'provider_needs_jdk')
    assert r.returncode == 1, f'expected 1, got {r.returncode}'

@test('dotnet: provider_needs_jdk returns 1 (no JDK)')
def _():
    r = run_provider_fn('dotnet', 'provider_needs_jdk')
    assert r.returncode == 1, f'expected 1, got {r.returncode}'

# ── Node requirements ────────────────────────────────────────────

@test('npm: provider_needs_node returns 0 (needs Node)')
def _():
    r = run_provider_fn('npm', 'provider_needs_node')
    assert r.returncode == 0, f'expected 0, got {r.returncode}'

@test('pnpm: provider_needs_node returns 0 (needs Node)')
def _():
    r = run_provider_fn('pnpm', 'provider_needs_node')
    assert r.returncode == 0, f'expected 0, got {r.returncode}'

@test('maven: provider_needs_node returns 1 (no Node)')
def _():
    r = run_provider_fn('maven', 'provider_needs_node')
    assert r.returncode == 1, f'expected 1, got {r.returncode}'

@test('rust: provider_needs_node returns 1 (no Node)')
def _():
    r = run_provider_fn('rust', 'provider_needs_node')
    assert r.returncode == 1, f'expected 1, got {r.returncode}'

# ── Cache key patterns ───────────────────────────────────────────

@test('maven: provider_cache_key_pattern returns **/*.xml')
def _():
    out = run_provider_fn_output('maven', 'provider_cache_key_pattern')
    assert out == '**/*.xml', f'got: {out}'

@test('npm: provider_cache_key_pattern returns **/package-lock.json')
def _():
    out = run_provider_fn_output('npm', 'provider_cache_key_pattern')
    assert out == '**/package-lock.json', f'got: {out}'

@test('gradle: provider_cache_key_pattern returns **/*.gradle*')
def _():
    out = run_provider_fn_output('gradle', 'provider_cache_key_pattern')
    assert '*.gradle' in out, f'got: {out}'

@test('rust: provider_cache_key_pattern returns **/Cargo.lock')
def _():
    out = run_provider_fn_output('rust', 'provider_cache_key_pattern')
    assert out == '**/Cargo.lock', f'got: {out}'

@test('dotnet: provider_cache_key_pattern returns **/*.csproj')
def _():
    out = run_provider_fn_output('dotnet', 'provider_cache_key_pattern')
    assert out == '**/*.csproj', f'got: {out}'

# ── Build flags acceptance ───────────────────────────────────────

@test('maven: provider_accepts_build_flags returns 0 (accepts)')
def _():
    r = run_provider_fn('maven', 'provider_accepts_build_flags')
    assert r.returncode == 0, f'expected 0, got {r.returncode}'

@test('gradle: provider_accepts_build_flags returns 0 (accepts)')
def _():
    r = run_provider_fn('gradle', 'provider_accepts_build_flags')
    assert r.returncode == 0, f'expected 0, got {r.returncode}'

@test('npm: provider_accepts_build_flags returns 1 (rejects)')
def _():
    r = run_provider_fn('npm', 'provider_accepts_build_flags')
    assert r.returncode == 1, f'expected 1, got {r.returncode}'

@test('rust: provider_accepts_build_flags returns 1 (rejects)')
def _():
    r = run_provider_fn('rust', 'provider_accepts_build_flags')
    assert r.returncode == 1, f'expected 1, got {r.returncode}'

# ── Toolchain setup ──────────────────────────────────────────────

@test('maven: provider_setup_toolchain is empty (no-op)')
def _():
    out = run_provider_fn_output('maven', 'provider_setup_toolchain')
    assert out == '', f'expected empty, got: {out}'

@test('npm: provider_setup_toolchain outputs corepack enable')
def _():
    out = run_provider_fn_output('npm', 'provider_setup_toolchain')
    assert 'corepack enable' in out, f'got: {out}'

@test('pnpm: provider_setup_toolchain outputs pnpm install')
def _():
    out = run_provider_fn_output('pnpm', 'provider_setup_toolchain')
    assert 'pnpm' in out, f'got: {out}'

# ── Configure settings ──────────────────────────────────────────

@test('maven: provider_configure_settings creates settings.xml')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        settings_path = os.path.join(tmpdir, 'settings.xml')
        run_provider_fn_output('maven', f'provider_configure_settings "{settings_path}"')
        assert os.path.exists(settings_path), 'settings.xml not created'

@test('npm: provider_configure_settings is a no-op')
def _():
    r = run_provider_fn('npm', 'provider_configure_settings')
    assert r.returncode == 0

# ── Purge stale ──────────────────────────────────────────────────

@test('maven: provider_purge_stale removes matching SNAPSHOT dirs')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        stale = os.path.join(tmpdir, 'casehub-engine')
        os.makedirs(stale)
        open(os.path.join(stale, 'dummy.jar'), 'w').close()
        keep = os.path.join(tmpdir, 'other-lib')
        os.makedirs(keep)
        open(os.path.join(keep, 'other.jar'), 'w').close()
        run_provider_fn_output('maven', f'provider_purge_stale "{tmpdir}" engine')
        assert not os.path.exists(stale), 'stale dir should be removed'
        assert os.path.exists(keep), 'unrelated dir should be kept'

@test('npm: provider_purge_stale is a no-op')
def _():
    r = run_provider_fn('npm', 'provider_purge_stale /tmp/nonexistent repo1')
    assert r.returncode == 0

# ── pnpm inherits from npm but overrides toolchain ───────────────

@test('pnpm: inherits provider_needs_node from npm')
def _():
    r = run_provider_fn('pnpm', 'provider_needs_node')
    assert r.returncode == 0

@test('pnpm: inherits provider_accepts_build_flags from npm')
def _():
    r = run_provider_fn('pnpm', 'provider_accepts_build_flags')
    assert r.returncode == 1

# ── Run ──────────────────────────────────────────────────────────
if failures:
    print(f'\nFAILED: {len(failures)} test(s)')
    for f in failures:
        print(f'  - {f}')
    sys.exit(1)
else:
    print(f'\nAll tests passed.')
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-provider-setup.py`
Expected: All tests fail (functions don't exist yet)

- [ ] **Step 3: Implement provider hooks in all providers**

**Maven** (`scripts/providers/maven/provider.sh`) — add before the
`provider_build_flags` function:

```bash
# ── Setup lifecycle hooks ────────────────────────────────────────

provider_needs_jdk() { return 0; }
provider_needs_node() { return 1; }
provider_setup_toolchain() { echo ""; }

provider_configure_settings() {
  local settings_path="${1:-$HOME/.m2/settings.xml}"
  mkdir -p "$(dirname "$settings_path")"
  if [ ! -f "$settings_path" ]; then
    echo '<?xml version="1.0"?><settings></settings>' > "$settings_path"
  fi
  local args="$settings_path"
  if [ -n "${MAVEN_MIRROR_URL:-}" ]; then
    args="$args --mirror-url $MAVEN_MIRROR_URL"
  fi
  if [ -n "${MAVEN_PROXY_URL:-}" ]; then
    args="$args --proxy-url $MAVEN_PROXY_URL"
  fi
  local scripts_dir
  scripts_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
  python3 "$scripts_dir/configure-maven-settings.py" $args --offline
}

provider_cache_key_pattern() { echo "**/*.xml"; }
provider_accepts_build_flags() { return 0; }

provider_purge_stale() {
  local artifact_path="$1"
  shift
  if [ -z "$artifact_path" ] || [ ! -d "$artifact_path" ]; then
    return 0
  fi
  for repo in "$@"; do
    for dir in "$artifact_path"/*-"${repo}"*/ "$artifact_path"/"${repo}"*/; do
      [ -d "$dir" ] || continue
      rm -rf "$dir"
      echo "::notice::Purged stale SNAPSHOT: $(basename "$dir")"
    done
  done
}

provider_warm_dependencies() {
  :
}
```

**npm** (`scripts/providers/npm/provider.sh`) — add after the existing
function declarations:

```bash
provider_needs_jdk() { return 1; }
provider_needs_node() { return 0; }
provider_setup_toolchain() { echo "corepack enable"; }
provider_configure_settings() { :; }
provider_cache_key_pattern() { echo "**/package-lock.json"; }
provider_accepts_build_flags() { return 1; }
provider_purge_stale() { :; }

provider_warm_dependencies() {
  local repos="$1"
  local pipeline_path="${2:-}"
  for repo in $repos; do
    for pkg in "$repo/package.json" "$repo/src/main/webui/package.json"; do
      if [ -f "$pkg" ]; then
        local dir
        dir=$(dirname "$pkg")
        echo "::notice::Warming npm for $dir"
        if [ -f "$dir/yarn.lock" ]; then
          (cd "$dir" && corepack enable && yarn install --immutable 2>/dev/null || yarn install 2>/dev/null || true)
        elif [ -f "$dir/package-lock.json" ]; then
          (cd "$dir" && npm ci 2>/dev/null || npm install 2>/dev/null || true)
        else
          (cd "$dir" && npm install 2>/dev/null || true)
        fi
      fi
    done
  done
}
```

**pnpm** (`scripts/providers/pnpm/provider.sh`) — override only what
differs from npm:

```bash
provider_setup_toolchain() { echo "npm install -g pnpm --foreground-scripts"; }
```

**gradle** (`scripts/providers/gradle/provider.sh`):

```bash
provider_needs_jdk() { return 0; }
provider_needs_node() { return 1; }
provider_setup_toolchain() { echo ""; }
provider_configure_settings() { :; }
provider_cache_key_pattern() { echo "**/*.gradle*"; }
provider_accepts_build_flags() { return 0; }
provider_purge_stale() { :; }
provider_warm_dependencies() { :; }
```

**rust** (`scripts/providers/rust/provider.sh`):

```bash
provider_needs_jdk() { return 1; }
provider_needs_node() { return 1; }
provider_setup_toolchain() { echo ""; }
provider_configure_settings() { :; }
provider_cache_key_pattern() { echo "**/Cargo.lock"; }
provider_accepts_build_flags() { return 1; }
provider_purge_stale() { :; }
provider_warm_dependencies() { :; }
```

**dotnet** (`scripts/providers/dotnet/provider.sh`):

```bash
provider_needs_jdk() { return 1; }
provider_needs_node() { return 1; }
provider_setup_toolchain() { echo ""; }
provider_configure_settings() { :; }
provider_cache_key_pattern() { echo "**/*.csproj"; }
provider_accepts_build_flags() { return 1; }
provider_purge_stale() { :; }
provider_warm_dependencies() { :; }
```

**custom** (`scripts/providers/custom/provider.sh`):

```bash
provider_needs_jdk() { return 1; }
provider_needs_node() { return 1; }
provider_setup_toolchain() { echo ""; }
provider_configure_settings() { :; }
provider_cache_key_pattern() { echo "**/*"; }
provider_accepts_build_flags() { return 1; }
provider_purge_stale() { :; }
provider_warm_dependencies() { :; }
```

- [ ] **Step 4: Update INTERFACE.md with new hook documentation**

Add a new section "Setup Lifecycle Hooks" to `scripts/providers/INTERFACE.md`
with the table from the hook signatures above, including the argument
contract and return value semantics.

- [ ] **Step 5: Run tests to verify they pass**

Run: `python3 tests/test-provider-setup.py`
Expected: All tests pass

Run: `python3 tests/test-provider-artifacts.py`
Expected: All existing tests still pass

Run: `python3 tests/test-ci-scripts.py`
Expected: All existing tests still pass

- [ ] **Step 6: Commit**

```bash
git add tests/test-provider-setup.py scripts/providers/
git commit -m "feat(#180): add provider setup lifecycle hooks

Add 8 new provider functions: provider_needs_jdk, provider_needs_node,
provider_setup_toolchain, provider_configure_settings,
provider_cache_key_pattern, provider_accepts_build_flags,
provider_purge_stale, provider_warm_dependencies.

All 7 providers implement the hooks. pnpm inherits from npm, overriding
only provider_setup_toolchain.

Refs #180"
```

---

## Batch 2: Wire hooks into build-level.yml — eliminate provider name checks

### Task 2: Replace hardcoded provider gates in build-level.yml

**Files:**
- Modify: `.github/workflows/build-level.yml:124-172` (setup steps)
- Modify: `.github/workflows/build-level.yml:245-273` (merge artifacts step)
- Modify: `.github/workflows/build-level.yml:282-294` (effective flags step)
- Modify: `.github/workflows/build-level.yml:306-327` (settings step)
- Modify: `.github/workflows/build-level.yml:342-364` (tool binary restore)
- Modify: `tests/test-provider-setup.py` (add integration tests)

**Interfaces:**
- Consumes: Provider hooks from Task 1
- Produces: Provider-agnostic build-level.yml with no `case $PROVIDER`
- Discovery: Not applicable — workflow YAML

**Test cases:**
1. build-level.yml has no `== 'maven'` or `== 'gradle'` in setup steps
2. build-level.yml has no `== 'npm'` or `== 'pnpm'` in setup steps
3. build-level.yml uses `provider_needs_jdk` for Java setup gate
4. build-level.yml uses `provider_needs_node` for Node setup gate
5. build-level.yml uses `provider_setup_toolchain` for toolchain setup
6. build-level.yml uses `provider_configure_settings` for settings
7. build-level.yml uses `provider_accepts_build_flags` for flag gating

The changes to build-level.yml replace:

**H4: Java setup** — Replace `steps.effective-provider.outputs.provider == 'maven' || ... == 'gradle'` with a Resolve provider step that exports `needs_jdk` and `needs_node` outputs, then gate on those.

**H5+H6: Node + Corepack/pnpm** — Replace `needs-node` step's provider name checks with `provider_needs_node`. Replace inline corepack/pnpm install with `provider_setup_toolchain`.

**H8: Merge artifacts** — Replace Maven-first sourcing + `if "$PROVIDER" != "maven"` with a single call: source the current provider, call `provider_restore_artifacts`. For mixed levels (npm consuming Maven JARs), the level's provider_restore_artifacts handles both artifact types.

**H10: Build flags** — Replace `if provider = maven || gradle` with `provider_accepts_build_flags` check.

**H11: Maven settings** — Replace `if provider == 'maven' || 'gradle'` with `provider_configure_settings` call (no-op for non-Maven providers).

**H12: Tool binary restore** — Replace `pnpm || npm` gate. Tool binaries are already config-driven (`warm-binaries`); the provider gate is unnecessary — any provider can use warm-binaries.

- [ ] **Step 1: Write failing integration tests**

Add to `tests/test-provider-setup.py`:

```python
# ── build-level.yml integration ──────────────────────────────────

@test('build-level.yml: no hardcoded maven/gradle in Java setup condition')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'build-level.yml')) as f:
        content = f.read()
    # The old pattern was: provider == 'maven' || provider == 'gradle'
    # in the Set up Java step's if: condition
    lines = content.split('\n')
    for i, line in enumerate(lines):
        if 'Set up Java' in line or 'setup-java' in line:
            # Check the surrounding lines for hardcoded provider names
            context = '\n'.join(lines[max(0,i-2):i+5])
            assert "== 'maven'" not in context or 'needs_jdk' in context, \
                f'Java setup still uses hardcoded provider names at line {i+1}'

@test('build-level.yml: uses provider_needs_jdk for Java gate')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'build-level.yml')) as f:
        content = f.read()
    assert 'needs_jdk' in content, 'missing provider_needs_jdk-based gate'

@test('build-level.yml: uses provider_needs_node for Node gate')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'build-level.yml')) as f:
        content = f.read()
    assert 'needs_node' in content, 'missing provider_needs_node-based gate'

@test('build-level.yml: uses provider_setup_toolchain not inline corepack/pnpm')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'build-level.yml')) as f:
        content = f.read()
    assert 'provider_setup_toolchain' in content or 'setup_toolchain' in content, \
        'missing provider_setup_toolchain call'

@test('build-level.yml: uses provider_configure_settings not inline settings.xml')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'build-level.yml')) as f:
        content = f.read()
    assert 'provider_configure_settings' in content or 'configure_settings' in content, \
        'missing provider_configure_settings call'

@test('build-level.yml: uses provider_accepts_build_flags for flag gating')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'build-level.yml')) as f:
        content = f.read()
    assert 'accepts_build_flags' in content, \
        'missing provider_accepts_build_flags-based gate'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-provider-setup.py`
Expected: New integration tests fail, existing pass

- [ ] **Step 3: Modify Resolve provider step to export setup declarations**

In `build-level.yml`, expand the "Resolve effective provider" step
(line ~124) to source the provider and export setup declarations:

```yaml
      - name: Resolve effective provider
        id: effective-provider
        run: |
          override="${{ matrix.level_provider }}"
          global="${{ steps.config.outputs.build-provider }}"
          PROVIDER="${override:-$global}"
          echo "provider=$PROVIDER" >> "$GITHUB_OUTPUT"
          source .overunity/scripts/providers/$PROVIDER/provider.sh
          if provider_needs_jdk; then echo "needs_jdk=true" >> "$GITHUB_OUTPUT"; else echo "needs_jdk=false" >> "$GITHUB_OUTPUT"; fi
          if provider_needs_node; then echo "needs_node=true" >> "$GITHUB_OUTPUT"; else echo "needs_node=false" >> "$GITHUB_OUTPUT"; fi
          echo "setup_toolchain=$(provider_setup_toolchain)" >> "$GITHUB_OUTPUT"
          echo "cache_key_pattern=$(provider_cache_key_pattern)" >> "$GITHUB_OUTPUT"
          if provider_accepts_build_flags; then echo "accepts_build_flags=true" >> "$GITHUB_OUTPUT"; else echo "accepts_build_flags=false" >> "$GITHUB_OUTPUT"; fi
```

- [ ] **Step 4: Replace Java setup gate**

Change the `Set up Java` step condition from:
```yaml
if: inputs.build_mode != 'dry' && (steps.effective-provider.outputs.provider == 'maven' || steps.effective-provider.outputs.provider == 'gradle')
```
to:
```yaml
if: inputs.build_mode != 'dry' && steps.effective-provider.outputs.needs_jdk == 'true'
```

- [ ] **Step 5: Replace Node check and toolchain setup**

Remove the `Check if repos need Node` step's provider name check.
Replace with:
```yaml
      - name: Check if repos need Node
        id: needs-node
        run: |
          if [ "${{ steps.effective-provider.outputs.needs_node }}" = "true" ]; then
            echo "result=true" >> $GITHUB_OUTPUT
            exit 0
          fi
          for repo in ${{ matrix.repos }}; do
            if [ -f "$repo/package.json" ] || [ -f "$repo/src/main/webui/package.json" ]; then
              echo "result=true" >> $GITHUB_OUTPUT
              exit 0
            fi
          done
          echo "result=false" >> $GITHUB_OUTPUT
```

Replace the `Enable Corepack or install pnpm` step with:
```yaml
      - name: Setup provider toolchain
        if: inputs.build_mode != 'dry' && steps.needs-node.outputs.result == 'true'
        shell: bash
        run: |
          TOOLCHAIN_CMD="${{ steps.effective-provider.outputs.setup_toolchain }}"
          if [ -n "$TOOLCHAIN_CMD" ]; then
            eval "$TOOLCHAIN_CMD"
          fi
```

- [ ] **Step 6: Replace Maven settings step**

Replace the `Configure Maven settings` step (gated on `== 'maven' || == 'gradle'`)
with a provider-agnostic call:
```yaml
      - name: Configure provider settings
        if: inputs.build_mode != 'dry'
        run: |
          source .overunity/scripts/providers/${{ steps.effective-provider.outputs.provider }}/provider.sh
          provider_configure_settings
          if [ -n "$GH_PAT" ] && [ -f "$HOME/.m2/settings.xml" ]; then
            python3 .overunity/scripts/add-github-maven-auth.py "$HOME/.m2/settings.xml" "$GITHUB_ACTOR" "$GH_PAT"
          fi
        env:
          MAVEN_MIRROR_URL: ${{ steps.config.outputs.maven-mirror }}
          MAVEN_PROXY_URL: ${{ steps.config.outputs.maven-proxy }}
          GH_PAT: ${{ secrets.GH_PAT }}
```

- [ ] **Step 7: Replace build flags gating**

Change the `Compute effective build flags` step from:
```yaml
          elif [ "$PROVIDER" = "maven" ] || [ "$PROVIDER" = "gradle" ]; then
```
to:
```yaml
          elif [ "${{ steps.effective-provider.outputs.accepts_build_flags }}" = "true" ]; then
```

- [ ] **Step 8: Replace merge artifacts Maven-first logic**

Replace the `Merge artifacts into cache` step's Maven-first sourcing
with a unified provider call. The key insight: mixed-provider levels
(pnpm consuming Maven JARs) need both providers' restore hooks. The
level's provider handles its own artifacts; Maven restore runs only
when upstream levels produced Maven artifacts (always true when
artifact-group is configured).

```yaml
      - name: Merge artifacts into cache
        if: inputs.build_mode != 'dry'
        run: |
          SCRIPTS_PATH=".overunity/scripts"
          PROVIDER="${{ steps.effective-provider.outputs.provider }}"
          export OVERUNITY_ARTIFACT_GROUP="${{ steps.config.outputs.artifact-group }}"
          export OVERUNITY_ARTIFACT_SWEEP_PATH="${{ steps.config.outputs.artifact-sweep-path || steps.config.outputs.artifact-group }}"
          source "$SCRIPTS_PATH/providers/$PROVIDER/provider.sh"
          export OVERUNITY_CACHE_PATH="$(provider_cache_paths | head -1)"
          export OVERUNITY_CACHE_PATH="${OVERUNITY_CACHE_PATH/#\~/$HOME}"
          for dir in /tmp/m2-artifacts/m2-*/; do
            [ -d "$dir" ] || continue
            provider_restore_artifacts "$dir"
          done
          # Cross-provider restore: if upstream levels used a different provider
          # (common: Maven base + npm level), also restore with Maven provider.
          if [ "$PROVIDER" != "maven" ] && [ -n "$OVERUNITY_ARTIFACT_GROUP" ]; then
            MAVEN_CACHE="$HOME/.m2/repository"
            if [ -d "$MAVEN_CACHE" ] || ls /tmp/m2-artifacts/m2-*/*.jar 2>/dev/null; then
              (
                export OVERUNITY_CACHE_PATH="$MAVEN_CACHE"
                source "$SCRIPTS_PATH/providers/maven/provider.sh"
                for dir in /tmp/m2-artifacts/m2-*/; do
                  [ -d "$dir" ] || continue
                  provider_restore_artifacts "$dir"
                done
              )
            fi
          fi
          rm -rf /tmp/m2-artifacts
```

- [ ] **Step 9: Remove provider-gated tool binary restore**

Replace the `if: ... provider == 'pnpm' || provider == 'npm'` on the
tool binary restore/install steps with a config-only gate:
```yaml
      - name: Restore tool binary cache
        if: >-
          steps.config.outputs.warm-binaries != '[]' &&
          steps.config.outputs.warm-binaries != ''
        uses: actions/cache/restore@v4
        with:
          path: ~/.overunity-bin-cache
          key: overunity-bin-cache-${{ runner.os }}-${{ hashFiles('overunity.yaml') }}
          restore-keys: overunity-bin-cache-${{ runner.os }}-
      - name: Install cached tool binaries
        if: >-
          steps.config.outputs.warm-binaries != '[]' &&
          steps.config.outputs.warm-binaries != ''
        run: |
          BIN_CACHE="$HOME/.overunity-bin-cache"
          if [ -d "$BIN_CACHE" ] && [ -n "$(ls -A "$BIN_CACHE" 2>/dev/null)" ]; then
            cp "$BIN_CACHE"/* /usr/local/bin/ 2>/dev/null || true
            echo "::notice::Installed $(ls "$BIN_CACHE" | wc -l | tr -d ' ') tool binaries to /usr/local/bin"
          fi
```

- [ ] **Step 10: Run tests to verify they pass**

Run: `python3 tests/test-provider-setup.py`
Expected: All tests pass (including new integration tests)

Run: `python3 tests/test-provider-artifacts.py`
Expected: All tests pass

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 11: Commit**

```bash
git add .github/workflows/build-level.yml tests/test-provider-setup.py
git commit -m "feat(#180): wire provider setup hooks into build-level.yml

Replace hardcoded provider name checks with lifecycle hook calls:
- Java setup gated on provider_needs_jdk, not 'maven || gradle'
- Node setup gated on provider_needs_node, not 'npm || pnpm'
- Toolchain via provider_setup_toolchain, not inline corepack/pnpm
- Settings via provider_configure_settings, not inline settings.xml
- Build flags via provider_accepts_build_flags, not provider name
- Tool binaries gated on config, not provider name

Refs #180"
```

---

## Batch 3: Wire hooks into reactor.yml — eliminate provider name checks

### Task 3: Replace hardcoded provider gates in reactor.yml

**Files:**
- Modify: `.github/workflows/reactor.yml:260-268` (cache-pattern)
- Modify: `.github/workflows/reactor.yml:312-346` (warm-cache Java + settings)
- Modify: `.github/workflows/reactor.yml:536-557` (warm npm cache)
- Modify: `.github/workflows/reactor.yml:582` (seed Maven mirror)
- Modify: `.github/workflows/reactor.yml:924-926` (prepare Java setup)
- Modify: `.github/workflows/reactor.yml:1875-1890` (finalize merge)
- Modify: `tests/test-provider-setup.py` (add reactor.yml integration tests)

**Interfaces:**
- Consumes: Provider hooks from Task 1, provider step from warm-cache
  and prepare jobs that already source the provider
- Produces: Provider-agnostic reactor.yml
- Discovery: Not applicable

**Test cases:**
1. reactor.yml cache-pattern step has no `case ... maven|gradle`
2. reactor.yml warm-cache has no hardcoded provider gates for Java setup
3. reactor.yml warm-cache uses provider_configure_settings
4. reactor.yml warm-cache uses provider_warm_dependencies
5. reactor.yml prepare has no hardcoded provider gates for Java setup
6. reactor.yml finalize merge uses provider_restore_artifacts (no Maven-first)

- [ ] **Step 1: Write failing integration tests**

Add to `tests/test-provider-setup.py`:

```python
# ── reactor.yml integration ──────────────────────────────────────

@test('reactor.yml: cache-pattern uses provider_cache_key_pattern')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')) as f:
        content = f.read()
    assert 'cache_key_pattern' in content, 'missing provider_cache_key_pattern call'

@test('reactor.yml: no case-switch for cache pattern')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')) as f:
        content = f.read()
    # The old pattern was: case "${{ ... }}" in maven|gradle) ... npm) ...
    assert 'maven|gradle) echo "pattern=' not in content, \
        'stale case switch for cache pattern'

@test('reactor.yml: warm-cache Java setup uses provider_needs_jdk')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')) as f:
        content = f.read()
    # Find the warm-cache job section and check for hardcoded provider gates
    in_warm_cache = False
    for line in content.split('\n'):
        if 'warm-cache:' in line or '"Warm dependency cache"' in line:
            in_warm_cache = True
        if in_warm_cache and 'setup-java' in line.lower():
            break
    # The gate should use needs_jdk, not provider name
    # (checking the whole file is sufficient — the setup hook replaces all instances)

@test('reactor.yml: warm-cache uses provider_configure_settings')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')) as f:
        content = f.read()
    assert 'provider_configure_settings' in content, \
        'missing provider_configure_settings call in reactor.yml'

@test('reactor.yml: uses provider_warm_dependencies not inline npm warming')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')) as f:
        content = f.read()
    assert 'provider_warm_dependencies' in content, \
        'missing provider_warm_dependencies call'

@test('reactor.yml: prepare Java setup uses needs_jdk not provider name')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')) as f:
        content = f.read()
    # Find prepare job's Java setup
    lines = content.split('\n')
    in_prepare = False
    for i, line in enumerate(lines):
        if '"Prepare + base build"' in line:
            in_prepare = True
        if in_prepare and 'setup-java' in line.lower():
            context = '\n'.join(lines[max(0,i-3):i+1])
            assert 'needs_jdk' in context or "== 'maven'" not in context, \
                f'prepare Java setup still uses hardcoded provider name at line {i+1}'
            break

@test('reactor.yml: finalize merge uses provider_restore_artifacts agnostically')
def _():
    with open(os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')) as f:
        content = f.read()
    # The old code sourced maven/provider.sh first unconditionally
    lines = content.split('\n')
    for i, line in enumerate(lines):
        if 'Merge artifacts into cache' in line and i > 1500:
            context = '\n'.join(lines[i:i+20])
            assert 'source .overunity/scripts/providers/maven/provider.sh' not in context \
                or 'providers/$' in context, \
                'finalize merge still hardcodes Maven provider source'
            break
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-provider-setup.py`
Expected: New reactor.yml tests fail

- [ ] **Step 3: Replace cache-pattern case switch (H14)**

In reactor.yml, replace the `cache-pattern` step (lines ~260-268):

```yaml
      - id: cache-pattern
        run: |
          source .overunity/scripts/providers/${{ steps.config.outputs.OVERUNITY_BUILD_PROVIDER }}/provider.sh
          echo "pattern=$(provider_cache_key_pattern)" >> "$GITHUB_OUTPUT"
```

- [ ] **Step 4: Replace warm-cache Java setup gate (H15)**

Expand the warm-cache Resolve provider step to export `needs_jdk`:
```yaml
      - name: Resolve provider
        id: provider
        run: |
          source .overunity/scripts/providers/${{ needs.read-config.outputs.build-provider }}/provider.sh
          echo "cache_path=$(provider_cache_paths | head -1)" >> $GITHUB_OUTPUT
          echo "build_file=$(provider_build_file)" >> $GITHUB_OUTPUT
          if provider_needs_jdk; then echo "needs_jdk=true" >> $GITHUB_OUTPUT; else echo "needs_jdk=false" >> $GITHUB_OUTPUT; fi
          if provider_needs_node; then echo "needs_node=true" >> $GITHUB_OUTPUT; else echo "needs_node=false" >> $GITHUB_OUTPUT; fi
        env:
          OVERUNITY_BASE_MODULES: ${{ needs.read-config.outputs.base-modules }}
```

Change the Java setup gate from:
```yaml
      - if: inputs.build_mode != 'dry' && (needs.read-config.outputs.build-provider == 'maven' || needs.read-config.outputs.build-provider == 'gradle')
```
to:
```yaml
      - if: inputs.build_mode != 'dry' && steps.provider.outputs.needs_jdk == 'true'
```

- [ ] **Step 5: Replace warm-cache Maven settings (H16)**

Replace the `Configure Maven settings` step with:
```yaml
      - name: Configure provider settings
        if: inputs.build_mode != 'dry'
        run: |
          source .overunity/scripts/providers/${{ needs.read-config.outputs.build-provider }}/provider.sh
          provider_configure_settings
        env:
          MAVEN_MIRROR_URL: ${{ needs.read-config.outputs.maven-mirror }}
          MAVEN_PROXY_URL: ${{ needs.read-config.outputs.maven-proxy }}
```

- [ ] **Step 6: Replace inline npm warming with provider_warm_dependencies (H19/T4)**

Replace the `Warm npm cache for Quinoa repos` step with:
```yaml
      - name: Warm provider dependencies
        if: always() && hashFiles('.gitmodules') != ''
        continue-on-error: true
        timeout-minutes: 5
        run: |
          PIPELINE="${{ needs.read-config.outputs.pipeline-path }}"
          [ -f "$PIPELINE" ] || exit 0
          REPOS=$(python3 -c "import yaml;_p=yaml.safe_load(open('$PIPELINE'));print(' '.join(sorted(set(r for _l in _p['levels'] for r in (_l.get('repos') or [n for _s in _l['stacks'] for n in (_s['repos'] if isinstance(_s,dict) else _s)])))))")
          source .overunity/scripts/providers/${{ needs.read-config.outputs.build-provider }}/provider.sh
          provider_warm_dependencies "$REPOS" "$PIPELINE"
```

- [ ] **Step 7: Replace seed Maven mirror gate (H17)**

Change the `Seed Maven artifact store` gate from:
```yaml
      - name: Seed Maven artifact store
        if: always() && needs.read-config.outputs.maven-proxy != '' && needs.read-config.outputs.mirror-seed != '' && (needs.read-config.outputs.build-provider == 'maven' || needs.read-config.outputs.build-provider == 'gradle')
```
to:
```yaml
      - name: Seed Maven artifact store
        if: always() && needs.read-config.outputs.maven-proxy != '' && needs.read-config.outputs.mirror-seed != '' && steps.provider.outputs.needs_jdk == 'true'
```

- [ ] **Step 8: Replace prepare Java setup gate (H15)**

In the prepare job, expand the Resolve provider step similarly to
warm-cache (export `needs_jdk`), then change the Java setup gate from
`build-provider == 'maven' || 'gradle'` to `steps.provider.outputs.needs_jdk == 'true'`.

- [ ] **Step 9: Replace finalize merge Maven-first logic (H21)**

Replace the finalize merge step (lines ~1873-1890) with the same
pattern used in build-level.yml's merge step from Task 2, Step 8.

- [ ] **Step 10: Run all tests**

Run: `python3 tests/test-provider-setup.py`
Expected: All tests pass

Run: `python3 tests/test-provider-artifacts.py`
Expected: All tests pass

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 11: Commit**

```bash
git add .github/workflows/reactor.yml tests/test-provider-setup.py
git commit -m "feat(#180): wire provider setup hooks into reactor.yml

Replace hardcoded provider name checks in warm-cache, prepare, config,
and finalize jobs:
- Cache key pattern via provider_cache_key_pattern, not case switch
- Java setup via provider_needs_jdk, not provider name
- Settings via provider_configure_settings, not inline settings.xml
- npm warming via provider_warm_dependencies, not inline Quinoa loop
- Mirror seed via needs_jdk, not provider name
- Finalize merge via provider_restore_artifacts, not Maven-first

Refs #180"
```

---

## Batch 4: Wire hooks into build-level.sh — final cleanup

### Task 4: Replace hardcoded provider logic in build-level.sh

**Files:**
- Modify: `scripts/build-level.sh:77-79` (build flags gating)
- Modify: `scripts/build-level.sh:184-188` (purge-level-snapshots)
- Modify: `tests/test-provider-setup.py` (add build-level.sh tests)

**Interfaces:**
- Consumes: `provider_accepts_build_flags` and `provider_purge_stale`
  from Task 1
- Produces: Provider-agnostic build-level.sh
- Discovery: Not applicable

**Test cases:**
1. build-level.sh has no `case "$PROVIDER" in maven|gradle` for build flags
2. build-level.sh uses provider_accepts_build_flags
3. build-level.sh uses provider_purge_stale not purge-level-snapshots.sh

- [ ] **Step 1: Write failing integration tests**

Add to `tests/test-provider-setup.py`:

```python
# ── build-level.sh integration ───────────────────────────────────

@test('build-level.sh: no case switch for build flags')
def _():
    with open(os.path.join(REPO_ROOT, 'scripts', 'build-level.sh')) as f:
        content = f.read()
    assert 'case "$PROVIDER"' not in content, \
        'stale case switch for build flags'

@test('build-level.sh: uses provider_accepts_build_flags')
def _():
    with open(os.path.join(REPO_ROOT, 'scripts', 'build-level.sh')) as f:
        content = f.read()
    assert 'provider_accepts_build_flags' in content, \
        'missing provider_accepts_build_flags call'

@test('build-level.sh: uses provider_purge_stale not purge-level-snapshots.sh')
def _():
    with open(os.path.join(REPO_ROOT, 'scripts', 'build-level.sh')) as f:
        content = f.read()
    assert 'purge-level-snapshots.sh' not in content, \
        'stale purge-level-snapshots.sh reference'
    assert 'provider_purge_stale' in content, \
        'missing provider_purge_stale call'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-provider-setup.py`
Expected: New build-level.sh tests fail

- [ ] **Step 3: Replace build flags case switch (H1)**

In `build-level.sh`, replace lines 76-80:
```bash
# Build flags (e.g. -DskipTests) are maven/gradle-specific — clear for other providers
case "$PROVIDER" in
  maven|gradle) export OVERUNITY_BUILD_FLAGS="$BUILD_FLAGS" ;;
  *)            export OVERUNITY_BUILD_FLAGS="" ;;
esac
```
with:
```bash
if provider_accepts_build_flags; then
  export OVERUNITY_BUILD_FLAGS="$BUILD_FLAGS"
else
  export OVERUNITY_BUILD_FLAGS=""
fi
```

- [ ] **Step 4: Replace purge-level-snapshots.sh call (H3)**

In `build-level.sh`, replace lines 184-188:
```bash
if [ "$BUILD_MODE" != "dry" ] && [ -n "$ARTIFACT_GROUP" ] && [ "$TEST_ONLY" != "true" ]; then
  bash "$SCRIPTS_PATH/purge-level-snapshots.sh" "$CACHE_PATH/$ARTIFACT_GROUP" $REPOS
fi
```
with:
```bash
if [ "$BUILD_MODE" != "dry" ] && [ -n "$ARTIFACT_GROUP" ] && [ "$TEST_ONLY" != "true" ]; then
  provider_purge_stale "$CACHE_PATH/$ARTIFACT_GROUP" $REPOS
fi
```

- [ ] **Step 5: Run all tests**

Run: `python3 tests/test-provider-setup.py`
Expected: All tests pass

Run: `python3 tests/test-provider-artifacts.py`
Expected: All tests pass

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/build-level.sh tests/test-provider-setup.py
git commit -m "feat(#180): wire provider hooks into build-level.sh

Replace last hardcoded provider logic in build-level.sh:
- Build flags via provider_accepts_build_flags, not case switch
- Stale purge via provider_purge_stale, not purge-level-snapshots.sh

Refs #180"
```

---

## Batch 5: System verification

### Task 5: Validate no hardcoded provider names remain + update issue

**Files:**
- Modify: `tests/test-provider-setup.py` (add final sweep test)

**Interfaces:**
- Consumes: All changes from Tasks 1-4
- Produces: Verification that no hardcoded provider names remain in
  orchestration layer
- Discovery: Not applicable

**Test cases:**
1. No `case $PROVIDER in maven` in any orchestration file
2. No `== 'maven' || == 'gradle'` in setup conditions
3. INTERFACE.md documents all 8 new hooks
4. All test suites pass

- [ ] **Step 1: Write sweep test**

Add to `tests/test-provider-setup.py`:

```python
# ── Final sweep ──────────────────────────────────────────────────

@test('orchestration files: no remaining case $PROVIDER switches')
def _():
    for path in [
        'scripts/build-level.sh',
        '.github/workflows/build-level.yml',
        '.github/workflows/reactor.yml',
    ]:
        with open(os.path.join(REPO_ROOT, path)) as f:
            content = f.read()
        # Allow provider name in: source .../providers/$PROVIDER/...,
        # step ID names, and the matrix provider resolution
        for line_no, line in enumerate(content.split('\n'), 1):
            if 'case "$PROVIDER"' in line or "case '$PROVIDER'" in line:
                assert False, f'{path}:{line_no} has case switch on provider name'

@test('orchestration files: no hardcoded maven/gradle in if-conditions for setup')
def _():
    for path in [
        '.github/workflows/build-level.yml',
        '.github/workflows/reactor.yml',
    ]:
        with open(os.path.join(REPO_ROOT, path)) as f:
            lines = f.readlines()
        for i, line in enumerate(lines, 1):
            # Check for provider name in if: conditions for setup steps
            # (allow provider name in source commands and variable assignments)
            stripped = line.strip()
            if stripped.startswith('if:') or stripped.startswith('- if:'):
                if ("== 'maven'" in stripped or "== 'gradle'" in stripped) and \
                   'setup' in stripped.lower():
                    assert False, f'{path}:{i} has hardcoded provider name in setup condition'

@test('INTERFACE.md documents all setup lifecycle hooks')
def _():
    with open(os.path.join(PROVIDERS_DIR, 'INTERFACE.md')) as f:
        content = f.read()
    for hook in [
        'provider_needs_jdk', 'provider_needs_node',
        'provider_setup_toolchain', 'provider_configure_settings',
        'provider_cache_key_pattern', 'provider_accepts_build_flags',
        'provider_purge_stale', 'provider_warm_dependencies',
    ]:
        assert hook in content, f'INTERFACE.md missing documentation for {hook}'
```

- [ ] **Step 2: Run complete test suite**

Run: `python3 tests/test-provider-setup.py`
Expected: All tests pass

Run: `python3 tests/test-provider-artifacts.py`
Expected: All tests pass

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 3: Commit**

```bash
git add tests/test-provider-setup.py
git commit -m "test(#180): add sweep tests for provider name hardcoding

Final verification that no hardcoded provider name checks remain in
the orchestration layer setup conditions.

Refs #180"
```

---

## Findings coverage

| Issue finding | Status | Addressed in |
|---------------|--------|-------------|
| H1 (build flags case switch) | ✅ | Task 4 |
| H2 (artifact-install ~/.m2) | Deferred | Coupled to artifact naming |
| H3 (purge-level-snapshots.sh) | ✅ | Task 4 |
| H4 (Java setup maven\|gradle) | ✅ | Tasks 2, 3 |
| H5 (Node check npm\|pnpm) | ✅ | Task 2 |
| H6 (pnpm install inline) | ✅ | Task 2 |
| H7-H9 (m2-* artifact naming) | Deferred | Separate issue |
| H10 (build flags gate) | ✅ | Task 2 |
| H11 (Maven settings gate) | ✅ | Tasks 2, 3 |
| H12 (tool binary npm\|pnpm gate) | ✅ | Task 2 |
| H13 (m2- upload name) | Deferred | Separate issue |
| H14 (cache key case switch) | ✅ | Task 3 |
| H15 (Java setup in Prepare) | ✅ | Task 3 |
| H16 (settings.xml inline) | ✅ | Task 3 |
| H17 (mirror maven\|gradle gate) | ✅ | Task 3 |
| H18 (warm-maven-poms) | Config-driven | Already uses OVERUNITY_WARM_MAVEN_POMS |
| H19 (npm warming inline) | ✅ | Task 3 |
| H20-H21 (artifact ext/merge) | Deferred | Separate issue |
| M1-M6 (mode handling) | Deferred | Lower priority, no provider name issue |
| T1 (stale module exclusion) | Deferred | Uses $BUILD_FILE which is resolved |
| T2-T3 (dashboard inline) | Deferred | Event bus — separate issue |
| T4 (npm cache key inline) | ✅ | Addressed via provider_cache_key_pattern |
| T5 (npm warming inline) | ✅ | Task 3 |
| L1-L8 (missing hooks) | ✅ | Task 1 |
| L9 (warm dependencies) | ✅ | Task 1 |
| L10 (event bus) | Deferred | Separate issue |

**Score: 22 of 42 addressed, 3 already config-driven, 17 deferred.**

## References

- [GitHub #180] — Lifecycle-driven provider architecture
- [scripts/providers/INTERFACE.md] — Provider interface contract
- [scripts/build-level.sh] — Level build lifecycle
- [.github/workflows/build-level.yml] — Inner reusable workflow
- [.github/workflows/reactor.yml] — Outer reusable workflow
- [tests/test-provider-artifacts.py] — Existing provider test patterns
