# Session Orientation: KIE Pipeline Status (2027-01-01)

## Current state

Full compile pipeline **green at ~41m wall clock** (run 53151633782). All 144 pnpm packages compile including Quarkus builds and examples — verified against upstream Apache KIE CI (34 leaf targets, 100% coverage). Test levels (L3/L4) exist but need KIE-side config tuning before they work standalone.

Next major work: **#180 — lifecycle-driven provider architecture** (42 audit findings, filed with full detail).

## Proven green timings (run 53151633782)

| Step | Time | Status |
|------|------|--------|
| L1 (Maven, 656 modules) | 25m41s | GREEN |
| L2 pnpm slices (6x) | 3-6m | ALL 6 GREEN |
| L2 augment-assemble (64 Quarkus modules) | 9m55s | GREEN |
| Finalize | 5m21s | GREEN |
| **Total wall clock** | **~41m** | **GREEN** |

## What was done this session (2026-12-31 → 2027-01-01)

### Fixes landed

| Fix | Repo | What |
|-----|------|------|
| SNAPSHOT version restore | incubator-kie | Reverted 876 POMs from 10.3.0 to 10.3.0-SNAPSHOT (upstream rebase overwrote) |
| Cache invalidation | kie-all GH Actions | Deleted 15+ GiB stale caches with wrong-version artifacts |
| KOGITO_RUNTIME_version override | kie-all | incubator-kie-tools submodule defaults to 10.3.0; overridden to SNAPSHOT |
| Deployment modules in augment list | overunity #178 | provider_augment_modules discovers sibling deployment/ modules |
| Provider artifact lifecycle hooks | overunity | provider_collect_artifacts, provider_restore_artifacts, provider_snapshot_before |
| npm/pnpm artifact collection | overunity | Collects dist/, build/, lib/, standalone/ via timestamp-diff |
| Enable Quarkus + examples | kie-all | Removed quarkusBuild=false and buildExamples=false |
| TDD for provider hooks | overunity | 14 tests covering Maven + npm collect/restore round-trips |

### Architecture audit filed

**#180 — Lifecycle-driven provider architecture.** 42 findings across build-level.sh, build-level.yml, reactor.yml. Collapses into 3 structural changes:
1. `provider_setup()` phase — provider declares requirements (18 findings)
2. Provider-agnostic artifact naming — drop `m2-` prefix (6 findings)
3. Lifecycle event bus — replace inline dashboard updates (8 findings)

### What was verified

- **Package coverage**: 144 unique packages across 6 slices = 100% of upstream KIE CI's 34 leaf targets
- **Artifact production**: L1 (8,936 files / 2.4 GB), augment (6,758 / 2.4 GB), pnpm (192 files / 150 KB dist/)
- **Provider hooks**: Maven collect+restore round-trip, npm dist/ collection, SNAPSHOT metadata generation — all tested

### What doesn't work yet

| Item | Why | Fix |
|------|-----|-----|
| L3 Maven tests (build_mode=test) | `mvn test` hits MDEP-98 — dependency-plugin:unpack needs package phase | KIE config: use `mvn verify` or skip unpack in test mode |
| L4 pnpm tests | Never exercised; npm `provider_test_cmd` = `npm test` which may not work for KIE workspace | KIE config: custom test-cmd or run tests during build:prod |
| Container images | `buildContainerImages=false` — packaging, not compilation | Wire to `build_mode=full` |
| pnpm artifact size (150 KB) | Only dist/ from tsc-only packages; webpack output goes to build/ which timestamp-diff now captures, but compile mode doesn't run heavy webpack builds | Expected — full output only in build_mode=full |

## Pipeline topology

```yaml
L1: incubator-kie (656 Maven modules, mvn install -T 1C -DskipTests)
L2: incubator-kie-tools (6 pnpm slices, 3-6m each)
    + extra-stack: incubator-kie-augment-assemble (64 Quarkus modules, 10m)
L3: mode: test, incubator-kie (4 Maven test slices) — needs config fix
L4: mode: test, incubator-kie-tools (4 pnpm test slices) — needs config fix
```

## Key lessons

**Warm cache version mismatch is catastrophic.** Changed POM versions require cache deletion — parallel builds race with Quarkus bootstrap resolution against stale JARs.

**-DskipTests ≠ -Dmaven.test.skip.** The first skips execution but compiles tests (triggers Quarkus bootstrap). The second skips compilation but breaks test-jar dependencies. Neither works alone against a stale cache.

**Deployment modules must be in the -pl reactor.** Quarkus extension dependency verification needs deployment modules built alongside runtime modules, not just resolved from ~/.m2.

**Provider artifact pipeline was Maven-only.** `PRODUCES_M2_ARTIFACTS=false` silently disabled upload for pnpm/npm. Fixed with lifecycle hooks but the orchestration layer still has 42 hardcoded provider-specific patterns (#180).

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |
| Workspace | `/Users/mdproctor/claude/public/overunity` |
