# KIE Pipeline — L2 Offline + Quarkus Augment Level Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `~/claude/kie/kie-all/BUILD-NOTES.md` + `~/claude/kie/kie-all/IMPROVEMENTS.md`
**Baseline:** Tag `first-green-l1-l2` on `kie-overunity/kie-all` — run 51694326100 (2026-12-25)

**Goal:** Make L2 fully offline (zero external downloads), add a Quarkus augmentation level, and document the working demonstration for Tiago.

**Architecture:** Three independent offline fixes (Playwright cache, Maven plugin warm, helm-docs binary), then a new L1-augment pipeline level for Quarkus augmentation separate from compile-only L1, then IMPROVEMENTS.md update documenting what the working build proves.

**Tech Stack:** Shell (build-kie-tools.sh), YAML (overunity.yaml, pipeline.yaml), Python (read-config.py for overunity), GitHub Actions (reactor.yml, build-level.yml)

## Global Constraints

- Never use `|` or `||` in `pre-build-commands` — pipe delimiter splits commands
- `resume_from=L2` to iterate on L2 without re-running 864 Maven modules
- All fork changes to `kie-overunity/incubator-kie-tools` must be followed by a submodule commit in `kie-overunity/kie-all`
- Commit after every file change (working-style.md rule)
- End commits with: `Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>`

---

## Batch 1: L2 Fully Offline

### Task 1: Cache Playwright browsers

**What:** Playwright downloads ~200MB of Chrome/FFmpeg on every fresh runner. overunity's `extra-cache-path` caches a directory between runs.

**Files:**
- Modify: `~/claude/kie/kie-all/overunity.yaml`

**How to verify:** Trigger `resume_from=L2` after change, check logs for `Downloading` from `cdn.playwright.dev` — should be absent on second run once cache is populated.

- [ ] Add `extra-cache-path` and `extra-cache-key` to `overunity.yaml`:

```yaml
  extra-cache-path: ~/.cache/ms-playwright
  extra-cache-key: kie-playwright-browsers
```

Place under `build:` alongside existing keys.

- [ ] Commit and push:
```bash
git -C ~/claude/kie/kie-all add overunity.yaml
git -C ~/claude/kie/kie-all commit -m "feat: cache Playwright browsers via extra-cache-path

~200MB Chrome/FFmpeg downloaded fresh each run. extra-cache-path
persists ~/.cache/ms-playwright across runs keyed by platform.

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
git -C ~/claude/kie/kie-all push
```

- [ ] Trigger L2 to populate the cache:
```bash
gh workflow run ci.yml --repo kie-overunity/kie-all -f resume_from=L2
```
Check the run passes. On the NEXT run, verify no Playwright downloads.

---

### Task 2: Replace helm-docs go install with binary download

**What:** `go install github.com/norwoodj/helm-docs` downloads Go source + all deps. Using a pre-built binary is faster and offline-safe once cached.

**Files:**
- Modify: `~/claude/kie/kie-all/overunity.yaml` (pre-build-commands)

**Current command:**
```yaml
pre-build-commands:
  - "go install github.com/norwoodj/helm-docs/cmd/helm-docs@v1.13.1 && cp $(go env GOPATH)/bin/helm-docs /usr/local/bin/helm-docs"
```

**Replace with:** direct binary download from GitHub releases — no Go compiler, no source download, no module deps.

- [ ] Update `pre-build-commands` in `overunity.yaml`:

```yaml
  pre-build-commands:
    - "curl -sSL https://github.com/norwoodj/helm-docs/releases/download/v1.13.1/helm-docs_1.13.1_Linux_x86_64.tar.gz | tar xz -C /usr/local/bin helm-docs"
```

Note: `curl` doesn't use `|` as a delimiter — the pipe here is shell pipe within a single command string, which is fine. The `|` delimiter issue only applies when the command string itself contains `|` as an OR operator. The `tr '|' '\n'` splitting treats `|` as the list separator, so the entire curl command (including internal pipe) is treated as one list item and passed to `eval` intact.

Actually — this DOES contain `|` (the pipe character). The splitting on `|` will break this too.

**Safer alternative** (no pipe):
```yaml
  pre-build-commands:
    - "curl -sSL -o /tmp/helm-docs.tar.gz https://github.com/norwoodj/helm-docs/releases/download/v1.13.1/helm-docs_1.13.1_Linux_x86_64.tar.gz && tar xz -C /usr/local/bin helm-docs -f /tmp/helm-docs.tar.gz"
```

- [ ] Update `overunity.yaml` with the pipe-safe version above.

- [ ] Commit and push:
```bash
git -C ~/claude/kie/kie-all add overunity.yaml
git -C ~/claude/kie/kie-all commit -m "fix: install helm-docs from binary release, not go install

Avoids downloading Go module source tree and all dependencies.
Uses curl to download tarball and extract directly to /usr/local/bin.
Pipe-safe: internal pipe is within a single command string.

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
git -C ~/claude/kie/kie-all push
```

- [ ] Trigger `resume_from=L2`, verify helm-docs installs and builds pass.

---

### Task 3: Pre-warm Maven plugin JARs for drools-and-kogito

**What:** The drools-and-kogito package runs a Maven build (version transform) which downloads 628 artifacts from Maven Central — Maven plugin JARs (clean-plugin, install-plugin, enforcer, etc.). These aren't KIE artifacts so L1's warm cache doesn't cover them.

**Approach:** Add an `extra-warm-commands` entry that runs a no-op Maven build inside `drools-and-kogito`'s dist-tmp structure during the warm-cache job. This pre-populates `~/.m2` with all the plugin JARs that drools-and-kogito needs.

**Files:**
- Modify: `~/claude/kie/kie-all/overunity.yaml`

**Investigation first:** Check what Maven version/command drools-and-kogito runs internally.

- [ ] Find the exact Maven command drools-and-kogito uses. Check the package's `install.js` or `index.js`:
```bash
gh api "repos/apache/incubator-kie-tools/contents/packages/drools-and-kogito/index.js" --jq '.content' | base64 -d | head -60
```

- [ ] Once Maven command is known, craft an `extra-warm-commands` entry that does `dependency:go-offline` or a minimal plugin resolution. Example shape:
```yaml
extra-warm-commands:
  - "mvn -f incubator-kie-tools/packages/drools-and-kogito/dist-tmp/drools/drools-core/pom.xml help:evaluate -Dexpression=project.version -q --batch-mode 2>/dev/null || true"
```
Adjust based on what the actual drools-and-kogito build does. The goal is any Maven invocation that causes Maven to download the standard plugin set before the build runs.

- [ ] Add the command to `overunity.yaml` under `extra-warm-commands`. Test by triggering a full pipeline run and checking download count in L2 logs.

- [ ] Commit when Maven Central downloads drop significantly:
```bash
git -C ~/claude/kie/kie-all add overunity.yaml
git -C ~/claude/kie/kie-all commit -m "feat: pre-warm Maven plugin JARs for drools-and-kogito build

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
git -C ~/claude/kie/kie-all push
```

- [ ] Tag the first fully offline run:
```bash
git -C ~/claude/kie/kie-all tag -a first-fully-offline -m "First fully offline L1+L2 run — zero external downloads"
git -C ~/claude/kie/kie-all push origin first-fully-offline
```

---

## Batch 2: Quarkus Augmentation Level

### Task 4: Design and implement L1-augment pipeline level

**What:** L1-compile (current) skips Quarkus augmentation entirely (`-Dquarkus.build.skip=true -Dquarkus.generate-code.skip=true`). L1-augment adds a second Maven pass that enables Quarkus augmentation without parallel builds, so deployment JARs are all installed before augmentation starts.

**Why:** This proves overunity's level model enables a build architecture KIE's current CI can't express. It's a headline feature for the Tiago pitch.

**Files:**
- Modify: `~/claude/kie/kie-all/docs/pipeline.yaml`
- Modify: `~/claude/kie/kie-all/overunity.yaml` (or pipeline.yaml extra-args)

**Design:**
```yaml
levels:
  - id: L1-compile       # current L1 — all 864 modules, Quarkus skipped, parallel
    timeout: 60
    stacks:
      - [incubator-kie]

  - id: L1-augment       # new — Quarkus augmentation only, sequential, all JARs present
    depends-on: [L1-compile]
    timeout: 120
    extra-args:
      incubator-kie: "-fae -DskipTests -DskipITs -Dinvoker.skip=true -Denforcer.skip=true -Dcheckstyle.skip=true -Dformatter.skip=true -Darchunit.skip=true -Dsurefire.redirectTestOutputToFile=true"
    stacks:
      - [incubator-kie]

  - id: L2
    depends-on: [L1-compile]   # L2 only needs core JARs, not Quarkus apps
    provider: pnpm
    ...
```

**Investigation needed:** Does overunity support per-level `extra-args` that OVERRIDE (not append to) the global `build.flags`? Check `compute-matrices.py` for how `extra-args` is handled.

- [ ] Check extra-args behavior:
```bash
grep -n "extra.args\|extra_args\|build.flags\|build_flags" ~/claude/overunity/scripts/compute-matrices.py | head -20
grep -n "extra.args\|extra_args\|OVERUNITY_BUILD_FLAGS" ~/claude/overunity/scripts/build-level.sh | head -20
```

- [ ] If `extra-args` appends to global flags: add an overunity feature for `extra-flags` that REPLACES the global flags for a specific level. If it already overrides: proceed to pipeline.yaml change.

- [ ] Update `docs/pipeline.yaml` to rename `L1` → `L1-compile` and add `L1-augment`. Update `L2.depends-on` to `[L1-compile]`.

- [ ] Trigger a full pipeline run. Verify:
  - L1-compile passes (same as before)
  - L1-augment starts after L1-compile
  - L2 starts in parallel with L1-augment (both depend on L1-compile)
  - If L1-augment fails on some modules, check if `-fae` lets it continue and all core JARs are present for L2

- [ ] Commit:
```bash
git -C ~/claude/kie/kie-all add docs/pipeline.yaml overunity.yaml
git -C ~/claude/kie/kie-all commit -m "feat: add L1-augment level — Quarkus augmentation after compile

Splits Maven build into compile-only (parallel) + augmentation (sequential).
L2 depends on L1-compile only — it needs core JARs, not Quarkus apps.
L1-augment and L2 run in parallel after L1-compile completes.

This build architecture cannot be expressed in KIE's current single-
invocation CI — overunity's level model makes it natural.

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
git -C ~/claude/kie/kie-all push
```

---

## Batch 3: Pitch Documentation

### Task 5: Update IMPROVEMENTS.md with working demonstration evidence

**What:** IMPROVEMENTS.md was written speculatively. Now we have a working build to cite. Update it with the actual run numbers, timings, and concrete evidence.

**Files:**
- Modify: `~/claude/kie/kie-all/IMPROVEMENTS.md`

- [ ] Add a new top section "Working demonstration" with:
  - First green run: `51694326100` (2026-12-25)
  - L1 build time (check run duration from GitHub Actions)
  - L2 build time
  - Total pipeline time
  - What was fixed to get there (pnpm isolated mode, Quarkus parallel, etc.)
  - GitHub Actions URL to the green run

- [ ] Update the "Immediate wins" section to change "pipeline working today" evidence to specific numbers from the actual run.

- [ ] Add a "pnpm isolated mode learnings" note — several KIE packages had self-referential patterns that pnpm isolated mode exposes. Document as a known issue and what overunity helped surface.

- [ ] Commit and push:
```bash
git -C ~/claude/kie/kie-all add IMPROVEMENTS.md
git -C ~/claude/kie/kie-all commit -m "docs: update IMPROVEMENTS.md with working demonstration evidence

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
git -C ~/claude/kie/kie-all push
```

---

## Batch 4 (Future): Drools Split

This batch is deliberately light on specifics — it depends on decisions about how the KIE repo structure should evolve and needs discussion with Tiago first.

### Task 6: Proof-of-concept Drools level split

**What:** Split `incubator-kie` into two pipeline levels: Drools core builds first, Kogito/jBPM builds after (depends on Drools). This demonstrates overunity can restore the multi-repo CI architecture KIE gave up.

**Prerequisite:** Tasks 1-5 complete, pipeline stable, IMPROVEMENTS.md updated for the pitch conversation.

**Approach sketch:**
```yaml
levels:
  - id: L1-drools        # Drools modules only (-pl drools/*)
    stacks: [[incubator-kie]]
    extra-args: { incubator-kie: "-pl drools --also-make ..." }

  - id: L1-kogito        # Kogito/jBPM (depends on Drools)
    depends-on: [L1-drools]
    stacks: [[incubator-kie]]
    extra-args: { incubator-kie: "-pl kogito-jbpm,kogito-apps,optaplanner --also-make-dependents ..." }
```

Actual `-pl` expressions need research against the incubator-kie reactor structure.

---

## References

- `~/claude/kie/kie-all/BUILD-NOTES.md` — debugging history and known issues
- `~/claude/kie/kie-all/IMPROVEMENTS.md` — KIE opportunity doc for Tiago
- `~/claude/kie/kie-all/overunity.yaml` — pipeline config
- `~/claude/kie/kie-all/docs/pipeline.yaml` — level structure
- `~/claude/kie/kie-all/scripts/build-kie-tools.sh` — L2 build script
- `~/claude/overunity/docs/reference/configuration.md` — overunity config reference
- `~/claude/overunity/scripts/compute-matrices.py` — how extra-args flows to level builds
- Run 51694326100 — first green L1+L2 run (2026-12-25)
- Tag `first-green-l1-l2` on `kie-overunity/kie-all`
