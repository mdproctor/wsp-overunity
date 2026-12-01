# Cache Architecture and Topology-Aware Dispatch Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #79 — Repo-level warm cache
**Issue group:** #79, #80, #77, #81

**Goal:** Unify caching across CI, org proxy, and local builds; replace
the crude cross-repo `repository_dispatch` cascade with topology-aware
dispatch via a Cloudflare Worker coordinator.

**Architecture:** Five deliverables across six batches. Cache policy
defines the rules; reactor.yml enforces them for CI (L1); a Cloudflare
Worker + R2 proxies Maven Central for all repos (L2); `build-all.sh`
provides offline local builds (L3); a coordinator Worker replaces the
crude cascade with deduplicated, topology-aware dispatch.

**Tech Stack:** Bash (scripts), Python (tests, config, graph extraction),
JavaScript (Cloudflare Workers), YAML (GitHub Actions workflows)

## Global Constraints

- Pre-release: no backward compatibility concerns
- Tests: Python unittest pattern in `tests/test-ci-scripts.py`
  (`@test('name') def _():` decorator pattern, `assert` statements)
- Config parsing: `scripts/read-config.py` → `resolve_config()` dict
- Provider interface: `scripts/providers/INTERFACE.md` (function contracts)
- Events interface: `scripts/backends/events/INTERFACE.md`
- Cloudflare free tier limits: R2 10GB storage, 10M reads/month,
  1M writes/month
- GitHub Actions cache limit: 10GB per repo, 7-day LRU eviction

---

## Batch 1: Cache Foundation — #79

After this batch: cache policy is documented, reactor.yml snapshot cache
has partial-save and regression guard, extracted into a reusable script.
Tests verify all three behaviors. Single-repo pipeline case confirmed.

### Task 1: Cache policy doc and L1 audit

**Files:**
- Create: `docs/cache-policy.md`
- Test: `tests/test-ci-scripts.py` (add test)

**Interfaces:**
- Produces: Reference document consumed by L2, L3, and dispatch tasks

- [ ] **Step 1: Write failing test for cache policy doc existence**

```python
@test('cache-policy: doc exists')
def _():
    policy_path = os.path.join(REPO_ROOT, 'docs', 'cache-policy.md')
    assert os.path.exists(policy_path), 'docs/cache-policy.md not found'
    with open(policy_path) as f:
        content = f.read()
    assert 'SNAPSHOT' in content, 'policy must mention SNAPSHOT rule'
    assert 'maven-metadata.xml' in content, 'policy must mention metadata rule'
    assert 'verify' in content.lower(), 'policy must mention verification rule'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'cache-policy'`
Expected: `FAIL  cache-policy: doc exists`

- [ ] **Step 3: Write cache policy doc**

Create `docs/cache-policy.md`:

```markdown
# Cache Policy

Five rules govern caching across all overunity execution contexts.
Each layer (CI, org proxy, local) enforces them in its own way.

## Rules

### 1. Cache releases permanently
Maven releases are immutable by convention. Once published, a release
artifact never changes. Safe to cache forever at any layer.

### 2. Never cache SNAPSHOTs
SNAPSHOT artifacts are mutable — the same version can contain different
code. Caching them causes cross-repo contamination: repo A's CI-built
SNAPSHOT leaks into repo B's dependency cache, producing builds that
pass in CI but fail locally (or vice versa).

### 3. Never cache metadata files
`maven-metadata.xml` changes on every publish. Caching it means Maven
doesn't discover new versions. Always resolve metadata from upstream.

### 4. Verify after resolve
Corrupt downloads are the #1 CDN failure mode. After resolving
artifacts, verify integrity (ZIP header check for JARs). Corrupt
artifacts must be removed and re-downloaded.

### 5. Strip own artifacts from dependency cache
Project-built SNAPSHOT JARs must not be stored in the third-party
dependency cache. The dependency cache should contain only upstream
releases. Project artifacts belong in the snapshot cache (a separate
cache with its own lifecycle).

## Enforcement per layer

| Rule | L1 (CI / reactor.yml) | L2 (Org proxy / R2) | L3 (Local / build-all.sh) |
|------|---|---|---|
| Releases permanent | actions/cache with POM-hash key | R2 stores permanently | ~/.m2 persists naturally |
| No SNAPSHOTs | warm-cache strips project artifacts | Passthrough — no R2 store | -nsu prevents network resolution |
| No metadata | N/A (directory caching) | Passthrough — no R2 store | N/A |
| Verify after resolve | provider_validate_artifacts | Worker validates upstream response | validate-cache.sh --heal |
| Strip own artifacts | warm-cache job step | Cache rules prevent entry | Not applicable — local uses own |
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'cache-policy'`
Expected: `PASS  cache-policy: doc exists`

- [ ] **Step 5: Audit reactor.yml against the five rules**

Read reactor.yml's warm-cache job (lines 213-329), per-level cache steps,
and finalize snapshot cache (lines 1276-1314). For each rule, verify it
is enforced or document the gap. Expected gaps:
- Partial-save (rule 4 corollary): finalize only saves when
  `build_ok == 'true'` — no partial-success saving
- Regression guard (rule 5 corollary): artifact count computed but
  never compared against baseline

Document findings as comments in the cache policy doc under a new
"## L1 Audit Findings" section listing gaps and their fix references.

- [ ] **Step 6: Commit**

```bash
git add docs/cache-policy.md tests/test-ci-scripts.py
git commit -m "feat(cache): add cache policy doc and L1 audit findings

Refs #79

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Partial-save and regression guard

**Files:**
- Create: `scripts/save-snapshot-cache.sh`
- Modify: `.github/workflows/reactor.yml` (finalize snapshot steps)
- Test: `tests/test-ci-scripts.py` (add tests)

**Interfaces:**
- Consumes: `steps.result.outputs.build_ok`, `steps.artifacts.outputs.artifact_count`
- Produces: `scripts/save-snapshot-cache.sh` — called by reactor.yml finalize

- [ ] **Step 1: Write failing tests for save-snapshot-cache.sh**

```python
SAVE_SNAPSHOT = os.path.join(REPO_ROOT, 'scripts', 'save-snapshot-cache.sh')

@test('save-snapshot-cache: script exists and is executable')
def _():
    assert os.path.exists(SAVE_SNAPSHOT), 'scripts/save-snapshot-cache.sh not found'

@test('save-snapshot-cache: partial-save — saves when partial success')
def _():
    """When build_ok=false but some levels succeeded, should still save."""
    result = subprocess.run(
        ['bash', '-c', f'source {SAVE_SNAPSHOT} && should_save_snapshot'],
        env={**os.environ,
             'BUILD_OK': 'false',
             'LEVELS_SUCCEEDED': '3',
             'BUILD_MODE': 'full'},
        capture_output=True, text=True, timeout=5)
    assert result.returncode == 0, f'should save on partial success: {result.stderr}'

@test('save-snapshot-cache: partial-save — skips when zero levels succeeded')
def _():
    result = subprocess.run(
        ['bash', '-c', f'source {SAVE_SNAPSHOT} && should_save_snapshot'],
        env={**os.environ,
             'BUILD_OK': 'false',
             'LEVELS_SUCCEEDED': '0',
             'BUILD_MODE': 'full'},
        capture_output=True, text=True, timeout=5)
    assert result.returncode != 0, 'should NOT save when zero levels succeeded'

@test('save-snapshot-cache: regression guard — skips when count decreases')
def _():
    result = subprocess.run(
        ['bash', '-c', f'source {SAVE_SNAPSHOT} && should_save_snapshot'],
        env={**os.environ,
             'BUILD_OK': 'true',
             'LEVELS_SUCCEEDED': '5',
             'BUILD_MODE': 'full',
             'ARTIFACT_COUNT_BEFORE': '500',
             'ARTIFACT_COUNT_AFTER': '300'},
        capture_output=True, text=True, timeout=5)
    assert result.returncode != 0, 'should NOT save when artifact count decreases'

@test('save-snapshot-cache: regression guard — saves when count increases')
def _():
    result = subprocess.run(
        ['bash', '-c', f'source {SAVE_SNAPSHOT} && should_save_snapshot'],
        env={**os.environ,
             'BUILD_OK': 'true',
             'LEVELS_SUCCEEDED': '5',
             'BUILD_MODE': 'full',
             'ARTIFACT_COUNT_BEFORE': '300',
             'ARTIFACT_COUNT_AFTER': '500'},
        capture_output=True, text=True, timeout=5)
    assert result.returncode == 0, f'should save when count increases: {result.stderr}'

@test('save-snapshot-cache: skips in test mode')
def _():
    result = subprocess.run(
        ['bash', '-c', f'source {SAVE_SNAPSHOT} && should_save_snapshot'],
        env={**os.environ,
             'BUILD_OK': 'true',
             'LEVELS_SUCCEEDED': '5',
             'BUILD_MODE': 'test'},
        capture_output=True, text=True, timeout=5)
    assert result.returncode != 0, 'should NOT save in test mode'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'save-snapshot'`
Expected: All FAIL (script doesn't exist)

- [ ] **Step 3: Implement save-snapshot-cache.sh**

Create `scripts/save-snapshot-cache.sh`:

```bash
#!/usr/bin/env bash
# save-snapshot-cache.sh — snapshot cache save with partial-save and regression guard
#
# Provides should_save_snapshot() which returns 0 (save) or 1 (skip).
#
# Required env:
#   BUILD_OK             — 'true' if full build succeeded
#   LEVELS_SUCCEEDED     — count of levels that passed (0 = total failure)
#   BUILD_MODE           — 'full', 'test', 'compile', 'dry'
#
# Optional env (regression guard):
#   ARTIFACT_COUNT_BEFORE — artifact count before merging new artifacts
#   ARTIFACT_COUNT_AFTER  — artifact count after merging new artifacts

should_save_snapshot() {
  # Never save in test mode — test mode doesn't produce artifacts
  if [ "${BUILD_MODE:-full}" = "test" ]; then
    echo "::notice::Snapshot cache: skip (test mode)"
    return 1
  fi

  # Total failure — nothing to save
  local levels="${LEVELS_SUCCEEDED:-0}"
  if [ "$levels" -eq 0 ]; then
    echo "::notice::Snapshot cache: skip (zero levels succeeded)"
    return 1
  fi

  # Regression guard — don't overwrite a richer cache
  local before="${ARTIFACT_COUNT_BEFORE:-}"
  local after="${ARTIFACT_COUNT_AFTER:-}"
  if [ -n "$before" ] && [ -n "$after" ] && [ "$after" -lt "$before" ]; then
    echo "::notice::Snapshot cache: skip (regression guard: $after < $before artifacts)"
    return 1
  fi

  # Either full success or partial success with levels > 0
  if [ "${BUILD_OK:-false}" = "true" ]; then
    echo "::notice::Snapshot cache: save (build OK, $levels levels)"
  else
    echo "::notice::Snapshot cache: save (partial success, $levels/$((levels)) levels)"
  fi
  return 0
}
```

Make executable: `chmod +x scripts/save-snapshot-cache.sh`

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'save-snapshot'`
Expected: All PASS

- [ ] **Step 5: Update reactor.yml finalize to use save-snapshot-cache.sh**

In reactor.yml, the finalize job needs:
1. A step to count levels succeeded (before the snapshot cache steps)
2. Replace the `build_ok == 'true'` guard on snapshot cache steps with
   a call to `should_save_snapshot`

Add a step after "Compute build result" (before line 1276):

```yaml
      - name: Count succeeded levels
        id: levels
        run: |
          COUNT=0
          for level in level1 level2 level3 level4 level5 level6 level7; do
            # Check if the level job succeeded
            if [ "${{ needs[level].result }}" = "success" ] 2>/dev/null; then
              COUNT=$((COUNT + 1))
            fi
          done
          echo "succeeded=$COUNT" >> "$GITHUB_OUTPUT"
```

Replace the snapshot cache save guard. Change:
```yaml
      - name: Save project snapshot cache
        if: steps.result.outputs.build_ok == 'true' && inputs.build_mode != 'test'
```
To:
```yaml
      - name: Save project snapshot cache
        if: always() && inputs.build_mode != 'test'
        env:
          BUILD_OK: ${{ steps.result.outputs.build_ok }}
          LEVELS_SUCCEEDED: ${{ steps.levels.outputs.succeeded }}
          BUILD_MODE: ${{ inputs.build_mode }}
          ARTIFACT_COUNT_BEFORE: ${{ steps.baseline.outputs.artifact_count || '' }}
          ARTIFACT_COUNT_AFTER: ${{ steps.artifacts.outputs.artifact_count }}
        run: |
          source .overunity/scripts/save-snapshot-cache.sh
          if should_save_snapshot; then
            echo "SAVE=true" >> "$GITHUB_OUTPUT"
          fi
```

And add a separate `actions/cache/save` step conditioned on the output.

Also need to capture the baseline artifact count when restoring. Add
`id: baseline` to the "Restore snapshot cache baseline" step and count
artifacts after restore:

```yaml
      - name: Count baseline artifacts
        if: always()
        id: baseline
        run: |
          CACHE_PATH="${{ steps.provider.outputs.cache_path }}"
          CACHE_PATH="${CACHE_PATH/#\~/$HOME}"
          ARTIFACT_PATH="$CACHE_PATH/${{ needs.read-config.outputs.artifact-group }}"
          COUNT=$(find "$ARTIFACT_PATH" -type f 2>/dev/null | wc -l | tr -d ' ')
          echo "artifact_count=$COUNT" >> "$GITHUB_OUTPUT"
```

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (existing + new)

- [ ] **Step 7: Commit**

```bash
git add scripts/save-snapshot-cache.sh .github/workflows/reactor.yml tests/test-ci-scripts.py
git commit -m "feat(cache): partial-save and regression guard for snapshot cache

Extract snapshot cache save logic into scripts/save-snapshot-cache.sh.
Partial-save: cache even on partial failure when at least one level
succeeded. Regression guard: skip save when artifact count decreases.

Refs #79, closes #76

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 3: Single-repo pipeline validation

**Files:**
- Create: `tests/fixtures/single-repo-pipeline.yaml`
- Create: `tests/fixtures/single-repo-overunity.yaml`
- Test: `tests/test-ci-scripts.py` (add tests)

**Interfaces:**
- Consumes: `scripts/compute-matrices.py`, `scripts/read-config.py`
- Produces: Test fixtures for single-repo case

- [ ] **Step 1: Write failing tests for single-repo pipeline**

```python
SINGLE_PIPELINE = os.path.join(SCRIPT_DIR, 'fixtures', 'single-repo-pipeline.yaml')
SINGLE_CONFIG = os.path.join(SCRIPT_DIR, 'fixtures', 'single-repo-overunity.yaml')

@test('single-repo: pipeline fixture exists')
def _():
    assert os.path.exists(SINGLE_PIPELINE), 'single-repo pipeline fixture missing'

@test('single-repo: compute-matrices produces single entry')
def _():
    result = subprocess.run(
        [sys.executable, COMPUTE_MATRICES, '--pipeline', SINGLE_PIPELINE, '--preview'],
        capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    assert 'L1' in result.stdout, 'should have L1'
    # Only L1 should have repos
    lines = result.stdout.strip().split('\n')
    repo_lines = [l for l in lines if 'repos' in l.lower() or '│' in l]
    assert len([l for l in lines if 'L2' in l]) == 0 or 'repos: 0' in result.stdout or 'empty' in result.stdout.lower(), \
        'L2+ should be empty or absent'

@test('single-repo: read-config parses single-repo config')
def _():
    result = subprocess.run(
        [sys.executable, READ_CONFIG, '--config', SINGLE_CONFIG, '--json'],
        capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    config = json.loads(result.stdout)
    assert config['OVERUNITY_BUILD_PROVIDER'] == 'maven'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'single-repo'`
Expected: FAIL (fixtures don't exist)

- [ ] **Step 3: Create single-repo fixtures**

Create `tests/fixtures/single-repo-pipeline.yaml`:

```yaml
levels:
  - id: L1
    stacks:
      - my-repo
```

Create `tests/fixtures/single-repo-overunity.yaml`:

```yaml
org: example
build:
  provider: maven
  java-version: '22'
  base-modules: []
  artifact-group: ''
pipeline: tests/fixtures/single-repo-pipeline.yaml
dashboard:
  backend: none
publish:
  target: none
events:
  backend: none
storage:
  backend: none
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'single-repo'`
Expected: All PASS

- [ ] **Step 5: Commit**

```bash
git add tests/fixtures/single-repo-pipeline.yaml tests/fixtures/single-repo-overunity.yaml tests/test-ci-scripts.py
git commit -m "test(cache): single-repo pipeline fixtures and validation

Confirms reactor.yml handles the degenerate single-repo case:
one-level pipeline produces a single-entry matrix.

Refs #79

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 2: L2 Maven Proxy — #80

After this batch: a Cloudflare Worker proxies Maven Central with R2
caching, enforcing the cache policy (SNAPSHOT passthrough, metadata
passthrough, releases cached permanently). Reactor.yml generates
settings.xml with proxy config when `maven-proxy` is set. Tests verify
request routing, auth, and config parsing.

### Task 4: Maven proxy Worker

**Files:**
- Create: `infrastructure/maven-proxy/worker/index.js`
- Create: `infrastructure/maven-proxy/worker/wrangler.toml`
- Create: `infrastructure/maven-proxy/INTERFACE.md`
- Test: `tests/test-ci-scripts.py` (add tests for config parsing)

**Interfaces:**
- Produces: HTTP endpoint at `https://maven-cache.casehub.workers.dev`
  accepting Basic auth, proxying Maven Central with R2 caching

- [ ] **Step 1: Write failing test for maven-proxy config key**

```python
@test('read-config: maven-proxy key parsed')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        f.write('org: test\nbuild:\n  provider: maven\n  maven-proxy: https://proxy.example.com\npipeline: p.yaml\ndashboard:\n  backend: none\npublish:\n  target: none\nevents:\n  backend: none\nstorage:\n  backend: none\n')
        config_path = f.name
    try:
        result = subprocess.run(
            [sys.executable, READ_CONFIG, '--config', config_path, '--json'],
            capture_output=True, text=True, timeout=10)
        assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
        config = json.loads(result.stdout)
        assert config.get('OVERUNITY_MAVEN_PROXY') == 'https://proxy.example.com', \
            f'expected maven-proxy URL, got: {config.get("OVERUNITY_MAVEN_PROXY")}'
    finally:
        os.unlink(config_path)

@test('read-config: maven-proxy defaults to empty')
def _():
    result = subprocess.run(
        [sys.executable, READ_CONFIG, '--config',
         os.path.join(SCRIPT_DIR, 'fixtures', 'sample-overunity.yaml'), '--json'],
        capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    config = json.loads(result.stdout)
    assert config.get('OVERUNITY_MAVEN_PROXY') == '', \
        f'expected empty maven-proxy, got: {config.get("OVERUNITY_MAVEN_PROXY")}'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'maven-proxy'`
Expected: FAIL (key not in resolve_config)

- [ ] **Step 3: Add maven-proxy to read-config.py**

In `scripts/read-config.py`, add to the `resolve_config()` dict (after
the `OVERUNITY_EXTRA_WARM_COMMANDS` line):

```python
        'OVERUNITY_MAVEN_PROXY': build.get('maven-proxy', ''),
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'maven-proxy'`
Expected: All PASS

- [ ] **Step 5: Create the Worker**

Create `infrastructure/maven-proxy/worker/index.js`:

```javascript
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const path = url.pathname;

    // Health check
    if (path === '/health') {
      return new Response('ok');
    }

    // Auth — extract password from Basic auth as token
    const auth = request.headers.get('Authorization');
    if (!auth || !auth.startsWith('Basic ')) {
      return new Response('Unauthorized', { status: 401 });
    }
    const decoded = atob(auth.slice(6));
    const password = decoded.includes(':') ? decoded.split(':').slice(1).join(':') : decoded;
    if (password !== env.PROXY_TOKEN) {
      return new Response('Forbidden', { status: 403 });
    }

    const mavenCentral = 'https://repo.maven.apache.org/maven2' + path;

    // Policy rules 2 & 3: never cache SNAPSHOTs or metadata
    if (path.includes('SNAPSHOT') || path.endsWith('maven-metadata.xml')) {
      return fetch(mavenCentral);
    }

    // Policy rule 1: cache releases permanently
    try {
      const cached = await env.MAVEN_CACHE.get(path, 'arrayBuffer');
      if (cached) {
        return new Response(cached, {
          headers: { 'Content-Type': 'application/octet-stream', 'X-Cache': 'HIT' },
        });
      }
    } catch (e) {
      // R2 error — fall through to upstream
    }

    // Cache miss — fetch from Maven Central
    const upstream = await fetch(mavenCentral);
    if (!upstream.ok) {
      return upstream;
    }

    // Policy rule 4: only cache successful responses
    const body = await upstream.arrayBuffer();
    try {
      await env.MAVEN_CACHE.put(path, body);
    } catch (e) {
      // R2 write failure — still serve the artifact
    }

    return new Response(body, {
      headers: { 'Content-Type': 'application/octet-stream', 'X-Cache': 'MISS' },
    });
  },
};
```

Create `infrastructure/maven-proxy/worker/wrangler.toml`:

```toml
name = "maven-proxy"
main = "index.js"
compatibility_date = "2024-01-01"

[[r2_buckets]]
binding = "MAVEN_CACHE"
bucket_name = "maven-cache"
```

Create `infrastructure/maven-proxy/INTERFACE.md`:

```markdown
# Maven Proxy — Operational Contract

Cloudflare Worker + R2 bucket proxying Maven Central.

## Purpose

Shared org-wide Maven artifact cache. Eliminates cold-start download
latency and Maven Central rate-limiting across all repos.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Returns 200 "ok" |
| GET | /* | Proxy Maven Central with R2 caching |

## Authentication

HTTP Basic auth. Password is validated as the proxy token.
Username is ignored (use any value).

## Cache rules (from docs/cache-policy.md)

- `*SNAPSHOT*` paths → passthrough (never cached)
- `*maven-metadata.xml` paths → passthrough (never cached)
- All other paths → cache permanently in R2

## Secrets

| Secret | Purpose |
|--------|---------|
| `PROXY_TOKEN` | Bearer token for auth |

## Deployment

```bash
cd infrastructure/maven-proxy/worker
wrangler r2 bucket create maven-cache
wrangler secret put PROXY_TOKEN
wrangler deploy
```
```

- [ ] **Step 6: Add maven-proxy output to reactor.yml read-config job**

In reactor.yml, add to the `read-config` job outputs (after the
existing output declarations around line 147):

```yaml
        maven-proxy: ${{ steps.config.outputs.OVERUNITY_MAVEN_PROXY }}
```

- [ ] **Step 7: Add settings.xml generation to warm-cache job**

In reactor.yml's warm-cache job, add a step after "Resolve provider"
(after line 248) and before "Restore dependency cache":

```yaml
      - name: Configure Maven proxy
        if: needs.read-config.outputs.maven-proxy != ''
        run: |
          SETTINGS="$HOME/.m2/settings.xml"
          if [ ! -f "$SETTINGS" ]; then
            echo '<?xml version="1.0"?><settings></settings>' > "$SETTINGS"
          fi
          python3 -c "
import xml.etree.ElementTree as ET, sys
path = '$SETTINGS'
tree = ET.parse(path)
root = tree.getroot()
ns = root.tag.replace('settings', '') if '}' in root.tag else ''
# Add server for proxy auth
servers = root.find(f'{ns}servers')
if servers is None:
    servers = ET.SubElement(root, 'servers')
server = ET.SubElement(servers, 'server')
ET.SubElement(server, 'id').text = 'overunity-proxy'
ET.SubElement(server, 'username').text = 'proxy'
ET.SubElement(server, 'password').text = sys.argv[1]
ET.SubElement(server, 'configuration').append(
    ET.fromstring('<httpConfiguration><all><connectionTimeout>3000</connectionTimeout></all></httpConfiguration>'))
# Add profile with proxy repo before central
profiles = root.find(f'{ns}profiles')
if profiles is None:
    profiles = ET.SubElement(root, 'profiles')
profile = ET.SubElement(profiles, 'profile')
ET.SubElement(profile, 'id').text = 'overunity-proxy'
repos = ET.SubElement(profile, 'repositories')
repo = ET.SubElement(repos, 'repository')
ET.SubElement(repo, 'id').text = 'overunity-proxy'
ET.SubElement(repo, 'url').text = sys.argv[2]
releases = ET.SubElement(repo, 'releases')
ET.SubElement(releases, 'enabled').text = 'true'
snapshots = ET.SubElement(repo, 'snapshots')
ET.SubElement(snapshots, 'enabled').text = 'false'
# Activate profile
active = root.find(f'{ns}activeProfiles')
if active is None:
    active = ET.SubElement(root, 'activeProfiles')
ET.SubElement(active, 'activeProfile').text = 'overunity-proxy'
tree.write(path, xml_declaration=True)
" '${{ secrets.MAVEN_PROXY_TOKEN }}' '${{ needs.read-config.outputs.maven-proxy }}'
        env:
          MAVEN_PROXY_TOKEN: ${{ secrets.MAVEN_PROXY_TOKEN }}
```

- [ ] **Step 8: Update docs/configuration.md**

Add to the `build` section documentation (after the `extra-warm-commands`
entry):

```markdown
| `maven-proxy` | string | `""` | URL of the org Maven proxy (Cloudflare Worker). When set, Maven resolves through the proxy before Central. |
```

Add to the exported environment variables section:

```markdown
| `OVERUNITY_MAVEN_PROXY` | `build.maven-proxy` |
```

- [ ] **Step 9: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 10: Commit**

```bash
git add infrastructure/maven-proxy/ scripts/read-config.py .github/workflows/reactor.yml tests/test-ci-scripts.py docs/configuration.md
git commit -m "feat(cache): L2 Maven proxy Worker + reactor.yml integration

Cloudflare Worker + R2 proxying Maven Central with cache policy
enforcement: SNAPSHOT/metadata passthrough, releases cached permanently.
Reactor.yml generates settings.xml with proxy as additional repo when
maven-proxy is configured in overunity.yaml.

Refs #80

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 3: L3 Local Backend — #77

After this batch: developers can run `./build-all.sh` from their
casehub-all checkout for offline builds. The script sources overunity's
provider for build flags, reads pipeline.yaml for topology, generates
settings.xml for the maven proxy when configured.

### Task 5: Local build script

**Files:**
- Create: `scripts/build-all.sh`
- Test: `tests/test-ci-scripts.py` (add tests)

**Interfaces:**
- Consumes: `scripts/read-config.py`, `scripts/providers/*/provider.sh`,
  pipeline.yaml topology
- Produces: `scripts/build-all.sh` invocable from casehub-all root

- [ ] **Step 1: Write failing tests**

```python
BUILD_ALL = os.path.join(REPO_ROOT, 'scripts', 'build-all.sh')

@test('build-all: script exists and is executable')
def _():
    assert os.path.exists(BUILD_ALL), 'scripts/build-all.sh not found'
    assert os.access(BUILD_ALL, os.X_OK), 'scripts/build-all.sh not executable'

@test('build-all: --help shows usage')
def _():
    result = subprocess.run(
        ['bash', BUILD_ALL, '--help'],
        capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    assert 'Usage' in result.stdout, 'should show usage'
    assert '--skip-tests' in result.stdout, 'should document --skip-tests'
    assert '--head' in result.stdout, 'should document --head'

@test('build-all: extracts topology from pipeline.yaml')
def _():
    """Verify the script can parse pipeline.yaml and list repos in order."""
    result = subprocess.run(
        ['bash', BUILD_ALL, '--dry-run', '--config',
         os.path.join(SCRIPT_DIR, 'fixtures', 'sample-overunity.yaml')],
        capture_output=True, text=True, timeout=10,
        cwd=REPO_ROOT)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    assert 'L0' in result.stdout or 'level' in result.stdout.lower(), \
        'should show topology levels'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'build-all'`
Expected: FAIL

- [ ] **Step 3: Implement build-all.sh**

Create `scripts/build-all.sh`:

```bash
#!/usr/bin/env bash
# build-all.sh — Local full-stack build using overunity config and providers
#
# Sources the provider for build flags, reads pipeline.yaml for topology,
# builds repos in dependency order. First run downloads deps; subsequent
# runs are fully offline (-nsu).
#
# Usage:
#   .overunity/scripts/build-all.sh                 # from casehub-all root
#   .overunity/scripts/build-all.sh --skip-tests
#   .overunity/scripts/build-all.sh --head
#   .overunity/scripts/build-all.sh --dry-run
#   .overunity/scripts/build-all.sh --help

set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CONFIG_FILE="overunity.yaml"
DRY_RUN=false
SKIP_TESTS=false
USE_HEAD=false
EXTRA_ARGS=()

for arg in "$@"; do
  case "$arg" in
    --help|-h)
      cat <<'HELP'
Usage: build-all.sh [OPTIONS] [EXTRA_BUILD_ARGS...]

Local full-stack build using overunity config and providers.

Options:
  --config <path>    Path to overunity.yaml (default: overunity.yaml)
  --skip-tests       Skip test execution
  --head             Use repo HEAD (default: verified SHAs)
  --dry-run          Show topology and build plan without building
  --help, -h         Show this help
HELP
      exit 0
      ;;
    --config) shift; CONFIG_FILE="$1" ;;
    --config=*) CONFIG_FILE="${arg#*=}" ;;
    --dry-run) DRY_RUN=true ;;
    --skip-tests) SKIP_TESTS=true ;;
    --head) USE_HEAD=true ;;
    *) EXTRA_ARGS+=("$arg") ;;
  esac
done

# Parse config
CONFIG_JSON=$(python3 "$SCRIPT_DIR/read-config.py" --config "$CONFIG_FILE" --json)
PROVIDER=$(echo "$CONFIG_JSON" | python3 -c "import json,sys; print(json.load(sys.stdin)['OVERUNITY_BUILD_PROVIDER'])")
PIPELINE=$(echo "$CONFIG_JSON" | python3 -c "import json,sys; print(json.load(sys.stdin)['OVERUNITY_PIPELINE'])")
MAVEN_PROXY=$(echo "$CONFIG_JSON" | python3 -c "import json,sys; print(json.load(sys.stdin).get('OVERUNITY_MAVEN_PROXY',''))")

# Source provider for build flags
source "$SCRIPT_DIR/providers/$PROVIDER/provider.sh"

# Generate settings.xml for maven proxy if configured
if [ -n "$MAVEN_PROXY" ] && [ -n "${MAVEN_PROXY_TOKEN:-}" ]; then
  echo "Maven proxy: $MAVEN_PROXY"
  python3 "$SCRIPT_DIR/../scripts/generate-settings-xml.py" \
    --proxy-url "$MAVEN_PROXY" --proxy-token "$MAVEN_PROXY_TOKEN" 2>/dev/null || true
fi

# Extract topology from pipeline.yaml
echo "=== Build topology ==="
LEVELS=$(python3 -c "
import yaml, json, sys
with open('$PIPELINE') as f:
    p = yaml.safe_load(f)
for level in p['levels']:
    lid = level['id']
    repos = []
    for stack in level.get('stacks', level.get('repos', [])):
        if isinstance(stack, dict):
            repos.extend(stack['repos'])
        elif isinstance(stack, list):
            repos.extend(stack)
        else:
            repos.append(stack)
    print(f'{lid}: {\" \".join(repos)}')
")
echo "$LEVELS"

if $DRY_RUN; then
  echo ""
  echo "=== Dry run — no build ==="
  exit 0
fi

# Build each level in order
echo ""
echo "=== Building ==="
BUILD_FILE=$(provider_build_file)
echo "$LEVELS" | while IFS=': ' read -r level_id repos_str; do
  echo "--- $level_id ---"
  for repo in $repos_str; do
    if [ ! -d "$repo" ]; then
      echo "  SKIP $repo (not found)"
      continue
    fi
    REPO_BUILD="$repo/$BUILD_FILE"
    if [ ! -f "$REPO_BUILD" ]; then
      echo "  SKIP $repo (no $BUILD_FILE)"
      continue
    fi
    echo "  BUILD $repo"
    if $SKIP_TESTS; then
      CMD=$(provider_build_cmd "$repo" "$REPO_BUILD")
    else
      CMD=$(provider_test_cmd "$repo" "$REPO_BUILD")
    fi
    if ! $DRY_RUN; then
      eval "$CMD ${EXTRA_ARGS[*]:-}" || {
        echo "  FAIL $repo"
        exit 1
      }
    fi
  done
done

echo ""
echo "=== Build complete ==="
```

Make executable: `chmod +x scripts/build-all.sh`

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'build-all'`
Expected: All PASS

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/build-all.sh tests/test-ci-scripts.py
git commit -m "feat(cache): L3 local build script with provider sourcing

scripts/build-all.sh reads overunity.yaml, sources the provider for
build flags, reads pipeline.yaml for topology, and builds repos in
dependency order. Supports --skip-tests, --head, --dry-run.

Refs #77

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 4: Cascade Intelligence — #81 part 1

After this batch: reactor.yml's finalize job classifies changes and
emits build events with cascade metadata. The webhook backend supports
HMAC signing. Tests verify path classification, commit annotation
parsing, and HMAC computation.

### Task 6: Cascade classification script

**Files:**
- Create: `scripts/classify-cascade.sh`
- Test: `tests/test-ci-scripts.py` (add tests)

**Interfaces:**
- Produces: `classify-cascade.sh` outputs `true` or `false` to stdout
  based on changed files and commit annotations

- [ ] **Step 1: Write failing tests for classify-cascade.sh**

```python
CLASSIFY_CASCADE = os.path.join(REPO_ROOT, 'scripts', 'classify-cascade.sh')

@test('classify-cascade: script exists')
def _():
    assert os.path.exists(CLASSIFY_CASCADE), 'scripts/classify-cascade.sh not found'

@test('classify-cascade: pom.xml change → auto-cascade')
def _():
    result = subprocess.run(
        ['bash', CLASSIFY_CASCADE],
        env={**os.environ, 'CHANGED_FILES': 'pom.xml\nsrc/main/java/Foo.java',
             'COMMIT_MESSAGES': 'update deps'},
        capture_output=True, text=True, timeout=5)
    assert result.stdout.strip() == 'true', f'pom.xml should auto-cascade, got: {result.stdout}'

@test('classify-cascade: docs-only change → no cascade')
def _():
    result = subprocess.run(
        ['bash', CLASSIFY_CASCADE],
        env={**os.environ, 'CHANGED_FILES': 'docs/README.md\n.github/workflows/ci.yml',
             'COMMIT_MESSAGES': 'update docs'},
        capture_output=True, text=True, timeout=5)
    assert result.stdout.strip() == 'false', f'docs-only should not cascade, got: {result.stdout}'

@test('classify-cascade: [cascade] override forces cascade')
def _():
    result = subprocess.run(
        ['bash', CLASSIFY_CASCADE],
        env={**os.environ, 'CHANGED_FILES': 'docs/README.md',
             'COMMIT_MESSAGES': 'update docs [cascade]'},
        capture_output=True, text=True, timeout=5)
    assert result.stdout.strip() == 'true', f'[cascade] should force, got: {result.stdout}'

@test('classify-cascade: [no-cascade] override suppresses cascade')
def _():
    result = subprocess.run(
        ['bash', CLASSIFY_CASCADE],
        env={**os.environ, 'CHANGED_FILES': 'pom.xml',
             'COMMIT_MESSAGES': 'bump version [no-cascade]'},
        capture_output=True, text=True, timeout=5)
    assert result.stdout.strip() == 'false', f'[no-cascade] should suppress, got: {result.stdout}'

@test('classify-cascade: src/main/java only → suggest (false by default)')
def _():
    result = subprocess.run(
        ['bash', CLASSIFY_CASCADE],
        env={**os.environ, 'CHANGED_FILES': 'src/main/java/com/example/Foo.java',
             'COMMIT_MESSAGES': 'refactor internals'},
        capture_output=True, text=True, timeout=5)
    assert result.stdout.strip() == 'false', f'java-only should not auto-cascade, got: {result.stdout}'

@test('classify-cascade: test-only change → no cascade')
def _():
    result = subprocess.run(
        ['bash', CLASSIFY_CASCADE],
        env={**os.environ, 'CHANGED_FILES': 'src/test/java/FooTest.java',
             'COMMIT_MESSAGES': 'add test'},
        capture_output=True, text=True, timeout=5)
    assert result.stdout.strip() == 'false', f'test-only should not cascade, got: {result.stdout}'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'classify-cascade'`
Expected: All FAIL

- [ ] **Step 3: Implement classify-cascade.sh**

Create `scripts/classify-cascade.sh`:

```bash
#!/usr/bin/env bash
# classify-cascade.sh — determine if a build should cascade to downstreams
#
# Reads changed files and commit messages, applies path-based rules
# and commit annotation overrides.
#
# Input (env vars):
#   CHANGED_FILES    — newline-separated list of changed file paths
#   COMMIT_MESSAGES  — concatenated commit messages from the push
#
# Output: prints "true" or "false" to stdout
#
# Rules (in priority order):
#   1. [no-cascade] in any commit message → false
#   2. [cascade] in any commit message → true
#   3. Any pom.xml or build config changed → true (auto-cascade)
#   4. Only docs/tests/.github changed → false (never cascade)
#   5. Everything else (src/main/java etc) → false (suggest, not auto)

set -euo pipefail

MESSAGES="${COMMIT_MESSAGES:-}"
FILES="${CHANGED_FILES:-}"

# Priority 1: [no-cascade] suppresses everything
if echo "$MESSAGES" | grep -qi '\[no-cascade\]'; then
  echo "false"
  exit 0
fi

# Priority 2: [cascade] forces cascade
if echo "$MESSAGES" | grep -qi '\[cascade\]'; then
  echo "true"
  exit 0
fi

# No files changed → no cascade
if [ -z "$FILES" ]; then
  echo "false"
  exit 0
fi

# Priority 3: pom.xml or build config → auto-cascade
if echo "$FILES" | grep -qE '(^|/)pom\.xml$|build\.gradle|Cargo\.toml|package\.json$'; then
  echo "true"
  exit 0
fi

# Priority 4+5: check if ALL files are in never-cascade paths
ALL_SAFE=true
while IFS= read -r file; do
  [ -z "$file" ] && continue
  case "$file" in
    *.md|docs/*|.github/*|src/test/*|test/*|tests/*) ;;
    *) ALL_SAFE=false; break ;;
  esac
done <<< "$FILES"

if $ALL_SAFE; then
  echo "false"
  exit 0
fi

# Default: src/main/java or other non-doc, non-build files → no auto-cascade
# (developer should add [cascade] if this is an API change)
echo "false"
```

Make executable: `chmod +x scripts/classify-cascade.sh`

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'classify-cascade'`
Expected: All PASS

- [ ] **Step 5: Commit**

```bash
git add scripts/classify-cascade.sh tests/test-ci-scripts.py
git commit -m "feat(dispatch): cascade classification with path rules and overrides

scripts/classify-cascade.sh determines cascade behavior based on
changed files (pom.xml → auto, docs → never, java → suggest) and
commit annotations ([cascade], [no-cascade]).

Refs #81

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 7: Webhook HMAC extension and event emission

**Files:**
- Modify: `scripts/backends/events/webhook/backend.sh`
- Modify: `scripts/backends/events/INTERFACE.md`
- Modify: `.github/workflows/reactor.yml` (finalize job)
- Test: `tests/test-ci-scripts.py` (add tests)

**Interfaces:**
- Consumes: `classify-cascade.sh`, events backend interface
- Produces: Extended `events_emit` with HMAC signing;
  finalize step emitting `build.success` with cascade metadata

- [ ] **Step 1: Write failing tests for HMAC signing**

```python
WEBHOOK_BACKEND = os.path.join(REPO_ROOT, 'scripts', 'backends', 'events', 'webhook', 'backend.sh')

@test('webhook: HMAC signing when secret-name present')
def _():
    """Verify the webhook backend computes HMAC when subscriber has secret-name."""
    result = subprocess.run(
        ['bash', '-c', f'''
source {WEBHOOK_BACKEND}
export OVERUNITY_EVENT_SUBSCRIBERS='[{{"name":"test","url":"http://localhost:1/noop","filter":"*","secret-name":"TEST_SECRET"}}]'
export TEST_SECRET="mysecret"
# We expect the function to exist and handle the secret
type _compute_hmac 2>/dev/null && echo "HMAC_FUNCTION_EXISTS" || echo "NO_HMAC"
'''],
        capture_output=True, text=True, timeout=5)
    assert 'HMAC_FUNCTION_EXISTS' in result.stdout, \
        f'webhook backend should define _compute_hmac, got: {result.stdout}'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'webhook.*HMAC'`
Expected: FAIL

- [ ] **Step 3: Add HMAC signing to webhook backend**

Modify `scripts/backends/events/webhook/backend.sh`. Replace the
`events_emit` function with a version that checks for `secret-name`
in subscriber config and computes HMAC when present:

In the Python code inside `events_emit`, after the `for sub in subscribers:`
loop, add HMAC computation:

```python
import hmac as _hmac, hashlib as _hashlib

# ...inside the subscriber loop...
headers = {'Content-Type': 'application/json', 'User-Agent': 'overunity-events'}
secret_name = sub.get('secret-name', '')
if secret_name:
    import os as _os
    secret = _os.environ.get(secret_name, '')
    if secret:
        payload_bytes = json.dumps(event).encode()
        sig = _hmac.new(secret.encode(), payload_bytes, _hashlib.sha256).hexdigest()
        headers['X-Webhook-Signature'] = f'sha256={sig}'
```

Also add the `_compute_hmac` shell function for testability:

```bash
_compute_hmac() {
  local secret="$1" payload="$2"
  echo -n "$payload" | python3 -c "
import hmac, hashlib, sys
secret = sys.argv[1]
payload = sys.stdin.read()
print('sha256=' + hmac.new(secret.encode(), payload.encode(), hashlib.sha256).hexdigest())
" "$secret"
}
```

- [ ] **Step 4: Update events INTERFACE.md**

Add to the `build.success` event data table:

```markdown
| `build.success` | Build archived as success | run_id, duration_s, total_tests, test_mode, **repo**, **sha**, **cascade** |
```

Add a note:

```markdown
### Extended fields (cascade)

When the events backend is `webhook` and cascade classification is
enabled, `build.success` events include additional fields:

| Field | Type | Description |
|-------|------|-------------|
| `repo` | string | Full repo name (e.g. `casehubio/engine`) |
| `sha` | string | Commit SHA that was built |
| `cascade` | boolean | Whether this build should trigger downstream builds |
```

- [ ] **Step 5: Add event emission step to reactor.yml finalize**

In reactor.yml's finalize job:

1. Change the caller repo checkout to `fetch-depth: 0`:

```yaml
      - name: Checkout caller repo
        uses: actions/checkout@v4
        with:
          submodules: false
          token: ${{ secrets.GITHUB_TOKEN }}
          fetch-depth: 0
```

2. Add `OVERUNITY_EVENTS_BACKEND` and `OVERUNITY_EVENT_SUBSCRIBERS`
   to the finalize job env block (after line 1183):

```yaml
      OVERUNITY_EVENTS_BACKEND: ${{ needs.read-config.outputs.events-backend }}
      OVERUNITY_EVENT_SUBSCRIBERS: ${{ needs.read-config.outputs.event-subscribers }}
```

3. Add the event emission step after the dashboard finalize step and
   before snapshot cache operations:

```yaml
      - name: Classify and emit build event
        if: steps.result.outputs.build_ok == 'true'
        run: |
          if [ "$OVERUNITY_EVENTS_BACKEND" = "none" ] || [ -z "$OVERUNITY_EVENTS_BACKEND" ]; then
            echo "::notice::Events backend: none — skipping event emission"
            exit 0
          fi
          source .overunity/scripts/backends/events/${OVERUNITY_EVENTS_BACKEND}/backend.sh

          # Compute changed files for cascade classification
          BEFORE="${{ github.event.before }}"
          SHA="${{ github.sha }}"
          if [ -n "$BEFORE" ] && git cat-file -e "$BEFORE" 2>/dev/null; then
            CHANGED_FILES=$(git diff --name-only "$BEFORE"..."$SHA" 2>/dev/null || echo "")
          else
            MERGE_BASE=$(git merge-base HEAD origin/main 2>/dev/null || echo "")
            if [ -n "$MERGE_BASE" ]; then
              CHANGED_FILES=$(git diff --name-only "$MERGE_BASE"..HEAD 2>/dev/null || echo "")
            else
              CHANGED_FILES=$(git diff --name-only HEAD~1..HEAD 2>/dev/null || echo "")
            fi
          fi
          export CHANGED_FILES
          export COMMIT_MESSAGES=$(git log --format=%B "$BEFORE"..."$SHA" 2>/dev/null || git log -1 --format=%B)

          CASCADE=$(bash .overunity/scripts/classify-cascade.sh)
          echo "::notice::Cascade classification: $CASCADE"

          events_emit "build.success" \
            "{\"run_id\":${{ github.run_id }},\"repo\":\"${{ github.repository }}\",\"sha\":\"${{ github.sha }}\",\"cascade\":$CASCADE}"
        env:
          OVERUNITY_EVENTS_BACKEND: ${{ needs.read-config.outputs.events-backend }}
          OVERUNITY_EVENT_SUBSCRIBERS: ${{ needs.read-config.outputs.event-subscribers }}
```

- [ ] **Step 6: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 7: Commit**

```bash
git add scripts/backends/events/webhook/backend.sh scripts/backends/events/INTERFACE.md .github/workflows/reactor.yml tests/test-ci-scripts.py
git commit -m "feat(dispatch): event emission with cascade metadata and HMAC signing

Finalize job now emits build.success events with repo, sha, and
cascade fields. Webhook backend supports per-subscriber HMAC-SHA256
signing via secret-name field. Finalize checkout changed to
fetch-depth: 0 for cascade diff commands.

Refs #81

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 5: Coordinator — #81 part 2

After this batch: a Cloudflare Worker coordinator receives build events,
looks up the dependency graph, deduplicates within time windows, and
dispatches reactor runs to downstream repos via GitHub API.

### Task 8: Dependency graph extraction

**Files:**
- Create: `scripts/extract-dep-graph.py`
- Test: `tests/test-ci-scripts.py` (add tests)

**Interfaces:**
- Consumes: POM files from casehub repos
- Produces: JSON dependency graph consumed by coordinator Worker

- [ ] **Step 1: Write failing tests**

```python
EXTRACT_DEP_GRAPH = os.path.join(REPO_ROOT, 'scripts', 'extract-dep-graph.py')

@test('extract-dep-graph: script exists')
def _():
    assert os.path.exists(EXTRACT_DEP_GRAPH), 'scripts/extract-dep-graph.py not found'

@test('extract-dep-graph: parses POM dependencies')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        # Create a minimal POM with a casehub dependency
        repo_a = os.path.join(tmpdir, 'repo-a')
        repo_b = os.path.join(tmpdir, 'repo-b')
        os.makedirs(repo_a)
        os.makedirs(repo_b)
        with open(os.path.join(repo_a, 'pom.xml'), 'w') as f:
            f.write('''<project>
  <groupId>io.casehub</groupId>
  <artifactId>repo-a</artifactId>
  <dependencies>
    <dependency>
      <groupId>io.casehub</groupId>
      <artifactId>repo-b</artifactId>
    </dependency>
  </dependencies>
</project>''')
        with open(os.path.join(repo_b, 'pom.xml'), 'w') as f:
            f.write('''<project>
  <groupId>io.casehub</groupId>
  <artifactId>repo-b</artifactId>
</project>''')
        result = subprocess.run(
            [sys.executable, EXTRACT_DEP_GRAPH, '--root', tmpdir,
             '--org-group', 'io.casehub', '--json'],
            capture_output=True, text=True, timeout=10)
        assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
        graph = json.loads(result.stdout)
        assert 'repo-a' in graph, f'repo-a not in graph: {graph}'
        assert 'repo-b' in graph['repo-a'], f'repo-a should depend on repo-b: {graph}'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'extract-dep-graph'`
Expected: FAIL

- [ ] **Step 3: Implement extract-dep-graph.py**

Create `scripts/extract-dep-graph.py`:

```python
#!/usr/bin/env python3
"""
extract-dep-graph.py — extract cross-repo Maven dependency edges from POM files.

Scans a directory tree for pom.xml files, identifies dependencies within
the specified org groupId, and outputs the dependency graph as JSON.

Usage:
  python3 scripts/extract-dep-graph.py --root /path/to/repos --org-group io.casehub
  python3 scripts/extract-dep-graph.py --root /path/to/repos --org-group io.casehub --json
"""

import argparse
import json
import os
import sys
import xml.etree.ElementTree as ET


def parse_pom(pom_path):
    """Extract groupId, artifactId, and dependency artifactIds from a POM."""
    try:
        tree = ET.parse(pom_path)
    except ET.ParseError:
        return None, []

    root = tree.getroot()
    ns = ''
    if '}' in root.tag:
        ns = root.tag.split('}')[0] + '}'

    group_id = root.findtext(f'{ns}groupId', '')
    artifact_id = root.findtext(f'{ns}artifactId', '')

    # Check parent for groupId if not set
    if not group_id:
        parent = root.find(f'{ns}parent')
        if parent is not None:
            group_id = parent.findtext(f'{ns}groupId', '')

    deps = []
    for dep_section in [f'{ns}dependencies', f'{ns}dependencyManagement/{ns}dependencies']:
        section = root.find(dep_section)
        if section is not None:
            for dep in section.findall(f'{ns}dependency'):
                dep_group = dep.findtext(f'{ns}groupId', '')
                dep_artifact = dep.findtext(f'{ns}artifactId', '')
                if dep_group and dep_artifact:
                    deps.append((dep_group, dep_artifact))

    return (group_id, artifact_id), deps


def extract_graph(root_dir, org_group):
    """Walk root_dir, find all POM files, extract intra-org dependency edges."""
    # Map artifactId → repo directory name
    artifact_to_repo = {}
    repo_deps = {}

    for entry in os.listdir(root_dir):
        pom_path = os.path.join(root_dir, entry, 'pom.xml')
        if not os.path.isfile(pom_path):
            continue

        identity, deps = parse_pom(pom_path)
        if identity is None:
            continue

        group_id, artifact_id = identity
        if not artifact_id:
            continue

        artifact_to_repo[artifact_id] = entry
        repo_deps[entry] = [(g, a) for g, a in deps if g == org_group]

    # Build graph: repo → list of repos it depends on
    graph = {}
    for repo, deps in repo_deps.items():
        dep_repos = []
        for dep_group, dep_artifact in deps:
            if dep_artifact in artifact_to_repo:
                dep_repo = artifact_to_repo[dep_artifact]
                if dep_repo != repo:
                    dep_repos.append(dep_repo)
        if dep_repos:
            graph[repo] = sorted(set(dep_repos))
        else:
            graph[repo] = []

    return graph


def main():
    parser = argparse.ArgumentParser(description='Extract cross-repo Maven dependency graph')
    parser.add_argument('--root', required=True, help='Root directory containing repo directories')
    parser.add_argument('--org-group', required=True, help='Maven groupId to filter for (e.g. io.casehub)')
    parser.add_argument('--json', action='store_true', help='Output as JSON')
    args = parser.parse_args()

    graph = extract_graph(args.root, args.org_group)

    if args.json:
        print(json.dumps(graph, indent=2, sort_keys=True))
    else:
        for repo in sorted(graph):
            deps = graph[repo]
            if deps:
                print(f'{repo} → {", ".join(deps)}')
            else:
                print(f'{repo} (leaf)')


if __name__ == '__main__':
    main()
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'extract-dep-graph'`
Expected: All PASS

- [ ] **Step 5: Commit**

```bash
git add scripts/extract-dep-graph.py tests/test-ci-scripts.py
git commit -m "feat(dispatch): dependency graph extraction from POM files

scripts/extract-dep-graph.py scans POM files, identifies intra-org
dependencies, and outputs the cross-repo dependency graph as JSON.
Used by the dispatch coordinator to determine which repos to trigger.

Refs #81

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 9: Coordinator Worker

**Files:**
- Create: `infrastructure/dispatch-coordinator/worker/index.js`
- Create: `infrastructure/dispatch-coordinator/worker/wrangler.toml`
- Create: `infrastructure/dispatch-coordinator/INTERFACE.md`

**Interfaces:**
- Consumes: `build.success` webhook events (HMAC-signed),
  dependency graph (stored in Durable Object state)
- Produces: GitHub API `workflow_dispatch` calls to downstream repos

- [ ] **Step 1: Create the coordinator Worker**

Create `infrastructure/dispatch-coordinator/worker/index.js`:

```javascript
// Dispatch Coordinator — topology-aware cascade orchestration
//
// Receives build.success webhooks, batches them in 30s windows,
// looks up the dependency graph, deduplicates, and dispatches
// reactor runs to downstream repos.

const WINDOW_MS = 30_000;
const MAX_GENERATION = 8;

export class DispatchCoordinator {
  constructor(state, env) {
    this.state = state;
    this.env = env;
  }

  async fetch(request) {
    const url = new URL(request.url);

    if (url.pathname === '/graph' && request.method === 'PUT') {
      const graph = await request.json();
      await this.state.storage.put('dep_graph', graph);
      return new Response(JSON.stringify({ ok: true, repos: Object.keys(graph).length }));
    }

    if (url.pathname === '/graph' && request.method === 'GET') {
      const graph = await this.state.storage.get('dep_graph') || {};
      return new Response(JSON.stringify(graph));
    }

    if (url.pathname === '/webhook' && request.method === 'POST') {
      return this.handleWebhook(request);
    }

    if (url.pathname === '/status') {
      const pending = await this.state.storage.get('pending_events') || [];
      const dispatched = await this.state.storage.get('dispatched') || {};
      return new Response(JSON.stringify({ pending: pending.length, dispatched }));
    }

    return new Response('Not found', { status: 404 });
  }

  async handleWebhook(request) {
    // Verify HMAC
    const signature = request.headers.get('X-Webhook-Signature');
    if (!signature) {
      return new Response('Missing signature', { status: 401 });
    }
    const body = await request.text();
    const expected = await this.computeHmac(body);
    if (signature !== expected) {
      return new Response('Invalid signature', { status: 401 });
    }

    const event = JSON.parse(body);

    // Only process cascadeable build.success events
    if (event.type !== 'build.success' || !event.cascade) {
      return new Response(JSON.stringify({ ok: true, action: 'skipped' }));
    }

    // Check generation limit
    const generation = event.generation || 0;
    if (generation >= MAX_GENERATION) {
      return new Response(JSON.stringify({ ok: true, action: 'max_generation' }));
    }

    // Add to pending events
    const pending = await this.state.storage.get('pending_events') || [];
    pending.push({
      repo: event.repo,
      sha: event.sha,
      generation: generation,
      ts: Date.now(),
    });
    await this.state.storage.put('pending_events', pending);

    // Schedule alarm if not already set
    const currentAlarm = await this.state.storage.getAlarm();
    if (!currentAlarm) {
      await this.state.storage.setAlarm(Date.now() + WINDOW_MS);
    }

    return new Response(JSON.stringify({ ok: true, action: 'queued' }));
  }

  async alarm() {
    const pending = await this.state.storage.get('pending_events') || [];
    if (pending.length === 0) return;

    const graph = await this.state.storage.get('dep_graph') || {};
    const dispatched = await this.state.storage.get('dispatched') || {};

    // Find all children of all published repos, deduplicated
    const children = new Map();
    for (const event of pending) {
      const repoName = event.repo.split('/').pop();
      const generation = event.generation || 0;

      // Find repos that depend on this one (reverse lookup)
      for (const [repo, deps] of Object.entries(graph)) {
        if (deps.includes(repoName) && !children.has(repo)) {
          // Cycle detection: check if repo is in its own ancestry
          const ancestryKey = `chain:${repo}`;
          const ancestry = dispatched[ancestryKey] || [];
          if (!ancestry.includes(repo)) {
            children.set(repo, { generation: generation + 1 });
          }
        }
      }
    }

    // Dispatch reactor runs
    const org = pending[0]?.repo.split('/')[0] || '';
    const results = [];

    for (const [repo, meta] of children) {
      const dispatchKey = `${repo}:${Date.now()}`;
      if (dispatched[dispatchKey]) continue;

      try {
        const response = await fetch(
          `https://api.github.com/repos/${org}/${repo}/actions/workflows/ci.yml/dispatches`,
          {
            method: 'POST',
            headers: {
              'Authorization': `Bearer ${this.env.GITHUB_TOKEN}`,
              'Accept': 'application/vnd.github.v3+json',
              'User-Agent': 'overunity-dispatch',
            },
            body: JSON.stringify({
              ref: 'main',
              inputs: { generation: String(meta.generation) },
            }),
          }
        );
        results.push({ repo, status: response.status, generation: meta.generation });
        dispatched[`chain:${repo}`] = [...(dispatched[`chain:${repo}`] || []), repo];
      } catch (e) {
        results.push({ repo, error: e.message });
      }
    }

    // Clear pending, save dispatched state with TTL
    await this.state.storage.put('pending_events', []);
    await this.state.storage.put('dispatched', dispatched);

    // Clean up old dispatch records (> 1 hour)
    const cutoff = Date.now() - 3600_000;
    for (const key of Object.keys(dispatched)) {
      if (key.includes(':') && parseInt(key.split(':').pop()) < cutoff) {
        delete dispatched[key];
      }
    }
    await this.state.storage.put('dispatched', dispatched);
  }

  async computeHmac(body) {
    const encoder = new TextEncoder();
    const key = await crypto.subtle.importKey(
      'raw', encoder.encode(this.env.WEBHOOK_SECRET),
      { name: 'HMAC', hash: 'SHA-256' }, false, ['sign']
    );
    const sig = await crypto.subtle.sign('HMAC', key, encoder.encode(body));
    const hex = [...new Uint8Array(sig)].map(b => b.toString(16).padStart(2, '0')).join('');
    return `sha256=${hex}`;
  }
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);

    if (url.pathname === '/health') {
      return new Response('ok');
    }

    // Forward all requests to the Durable Object
    const id = env.COORDINATOR.idFromName('singleton');
    const stub = env.COORDINATOR.get(id);
    return stub.fetch(request);
  },
};
```

Create `infrastructure/dispatch-coordinator/worker/wrangler.toml`:

```toml
name = "dispatch-coordinator"
main = "index.js"
compatibility_date = "2024-01-01"

[durable_objects]
bindings = [
  { name = "COORDINATOR", class_name = "DispatchCoordinator" }
]

[[migrations]]
tag = "v1"
new_classes = ["DispatchCoordinator"]
```

Create `infrastructure/dispatch-coordinator/INTERFACE.md`:

```markdown
# Dispatch Coordinator — Operational Contract

Cloudflare Worker + Durable Object for topology-aware cross-repo dispatch.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Returns 200 "ok" |
| POST | /webhook | Receive build.success events (HMAC-signed) |
| PUT | /graph | Upload dependency graph JSON |
| GET | /graph | Retrieve current dependency graph |
| GET | /status | Show pending events and dispatch state |

## Authentication

Webhook requests verified via HMAC-SHA256 signature in
`X-Webhook-Signature` header using shared secret.

## Dispatch flow

1. Receive build.success event with `cascade: true`
2. Buffer in 30s time window (Durable Object alarm)
3. Look up dependency graph for children of published repos
4. Deduplicate: each child dispatched once per window
5. Cycle detection: refuse dispatch at generation > 8
6. Dispatch via GitHub API workflow_dispatch

## Secrets

| Secret | Purpose |
|--------|---------|
| `WEBHOOK_SECRET` | HMAC verification of incoming webhooks |
| `GITHUB_TOKEN` | GitHub API token for workflow dispatch (needs `actions:write`) |

## Deployment

```bash
cd infrastructure/dispatch-coordinator/worker
wrangler secret put WEBHOOK_SECRET
wrangler secret put GITHUB_TOKEN
wrangler deploy
```

## Graph upload

```bash
python3 scripts/extract-dep-graph.py --root /path/to/repos --org-group io.casehub --json | \
  curl -X PUT https://dispatch.casehub.workers.dev/graph \
    -H "Content-Type: application/json" -d @-
```
```

- [ ] **Step 2: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (coordinator is deployed separately, no unit
tests needed in this test suite — integration tests are manual via
wrangler dev)

- [ ] **Step 3: Commit**

```bash
git add infrastructure/dispatch-coordinator/
git commit -m "feat(dispatch): coordinator Worker with Durable Object

Cloudflare Worker receiving build.success webhooks, buffering in 30s
time windows via Durable Object alarm, looking up dependency graph,
deduplicating children, and dispatching reactor runs via GitHub API.

Refs #81

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 6: Migration — #81 part 3

After this batch: casehub repos no longer use crude `repository_dispatch`
cascade. The coordinator handles all cross-repo triggering.

### Task 10: Migration plan and completion gate

**Files:**
- Create: `scripts/check-cascade-migration.py`
- Test: `tests/test-ci-scripts.py` (add test)

**Interfaces:**
- Consumes: casehub repo `publish.yml` files
- Produces: CI check that verifies no repo still has crude cascade loops

- [ ] **Step 1: Write failing test**

```python
CHECK_MIGRATION = os.path.join(REPO_ROOT, 'scripts', 'check-cascade-migration.py')

@test('check-cascade-migration: script exists')
def _():
    assert os.path.exists(CHECK_MIGRATION), 'scripts/check-cascade-migration.py not found'

@test('check-cascade-migration: detects crude cascade')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        wf_dir = os.path.join(tmpdir, '.github', 'workflows')
        os.makedirs(wf_dir)
        with open(os.path.join(wf_dir, 'publish.yml'), 'w') as f:
            f.write('''name: Publish
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: |
          for repo in scaffold openclaw; do
            gh api repos/casehubio/$repo/dispatches -f event_type=upstream-published
          done
''')
        result = subprocess.run(
            [sys.executable, CHECK_MIGRATION, '--repo-root', tmpdir],
            capture_output=True, text=True, timeout=10)
        assert result.returncode != 0, \
            f'should fail when crude cascade found: {result.stdout}'
        assert 'upstream-published' in result.stdout or 'dispatches' in result.stdout, \
            f'should report the offending pattern: {result.stdout}'

@test('check-cascade-migration: passes when no crude cascade')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        wf_dir = os.path.join(tmpdir, '.github', 'workflows')
        os.makedirs(wf_dir)
        with open(os.path.join(wf_dir, 'ci.yml'), 'w') as f:
            f.write('name: CI\non: push\njobs:\n  build:\n    runs-on: ubuntu-latest\n    steps:\n      - run: echo hello\n')
        result = subprocess.run(
            [sys.executable, CHECK_MIGRATION, '--repo-root', tmpdir],
            capture_output=True, text=True, timeout=10)
        assert result.returncode == 0, \
            f'should pass when no crude cascade: {result.stderr}'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'check-cascade'`
Expected: FAIL

- [ ] **Step 3: Implement check-cascade-migration.py**

Create `scripts/check-cascade-migration.py`:

```python
#!/usr/bin/env python3
"""
check-cascade-migration.py — verify no repo uses crude repository_dispatch cascade.

Scans .github/workflows/ for patterns indicating the old cascade:
  - gh api repos/.../dispatches
  - event_type=upstream-published

Exit 0 if clean, exit 1 if crude cascade patterns found.

Usage:
  python3 scripts/check-cascade-migration.py --repo-root /path/to/repo
"""

import argparse
import os
import re
import sys


PATTERNS = [
    re.compile(r'gh\s+api\s+repos/[^\s]+/dispatches'),
    re.compile(r'event_type[=:]\s*upstream-published'),
    re.compile(r'repository_dispatch.*upstream-published'),
]


def check_repo(repo_root):
    workflows_dir = os.path.join(repo_root, '.github', 'workflows')
    if not os.path.isdir(workflows_dir):
        return []

    findings = []
    for fname in os.listdir(workflows_dir):
        if not fname.endswith(('.yml', '.yaml')):
            continue
        fpath = os.path.join(workflows_dir, fname)
        with open(fpath) as f:
            content = f.read()

        for i, line in enumerate(content.splitlines(), 1):
            for pattern in PATTERNS:
                if pattern.search(line):
                    findings.append(f'{fname}:{i}: {line.strip()}')

    return findings


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('--repo-root', required=True, help='Repo root directory')
    args = parser.parse_args()

    findings = check_repo(args.repo_root)

    if findings:
        print(f'Crude cascade patterns found in {args.repo_root}:')
        for f in findings:
            print(f'  {f}')
        sys.exit(1)
    else:
        print(f'No crude cascade patterns found in {args.repo_root}')
        sys.exit(0)


if __name__ == '__main__':
    main()
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'check-cascade'`
Expected: All PASS

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/check-cascade-migration.py tests/test-ci-scripts.py
git commit -m "feat(dispatch): cascade migration completion gate

scripts/check-cascade-migration.py scans a repo's workflows for crude
repository_dispatch cascade patterns. Exit 1 if found, exit 0 if clean.
Run as a CI check to enforce migration completion.

Refs #81

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## References

- [2026-12-01-cache-and-dispatch-design.md] — design spec this plan implements
- [scripts/read-config.py] — config parser (resolve_config dict)
- [scripts/backends/events/webhook/backend.sh] — existing webhook backend
- [scripts/backends/events/INTERFACE.md] — events contract
- [.github/workflows/reactor.yml:213-329] — warm-cache job
- [.github/workflows/reactor.yml:1168-1320] — finalize job
- [scripts/validate-cache.sh] — existing cache integrity verification
- [scripts/providers/INTERFACE.md] — provider function contracts
- [tests/test-ci-scripts.py] — test patterns (decorator-based)
- [GitHub #76] — extract cache management (partial-save, regression guard)
- [GitHub #79] — repo-level warm cache
- [GitHub #80] — org-level Maven proxy
- [GitHub #77] — local backend offline builds
- [GitHub #81] — topology-aware dispatch
