# Session Orientation: KIE Pipeline Status (2026-12-31)

## First action

Check if there's a recent failed full build to diagnose:

```bash
gh run list --repo kie-overunity/kie-all --workflow CI --limit 5
```

---

## Current pipeline state

The KIE compile pipeline is **working and verified** as of 2026-12-31 session 2. Full compile-only pipeline green at **~29m wall clock** (run 52984014659).

### Proven green timings (run 52984014659)

| Step | Time | Status |
|------|------|--------|
| L1 (Maven, 656 modules) | 17m26s | GREEN |
| L2 pnpm slices (6x) | 3-5m | ALL 6 GREEN |
| L2 augment-assemble (64 Quarkus modules) | 9m9s | GREEN |
| Finalize | 3m25s | GREEN |
| **Total** | **~29m** | **GREEN** |

### What's verified fixed (overunity main + kie-all main)

| Fix | Where | What it does |
|-----|-------|-------------|
| SNAPSHOT version restore | incubator-kie | Reverted 876 POMs from 10.3.0 (release) to 10.3.0-SNAPSHOT. Upstream rebase had overwritten the version patch. |
| Cache invalidation | kie-all GH Actions | Deleted stale warm cache + build cache that had 10.3.0 artifacts. Without this, Quarkus bootstrap resolver and test-jar resolution both failed. |
| KOGITO_RUNTIME_version override | kie-all build-kie-tools.sh | incubator-kie-tools submodule defaults to 10.3.0 (release). Override to 10.3.0-SNAPSHOT so maven-base POM resolves BOMs correctly. |
| Deployment modules in augment list | overunity provider.sh | provider_augment_modules now discovers sibling deployment/ modules. Without them in the -pl list, Quarkus extension dependency verification fails (deployment modules resolved from ~/.m2 lack reactor context). |
| $BUILD_EXTRA fix (#172) | overunity build-level.sh | Custom build-cmd path was dropping slice filter flags |
| slice-excludes (#173/#174) | overunity generate-slices.py | Clean contract for build scripts |
| m2 upload skip (#176) | overunity build-level.sh | pnpm slices no longer upload 2.2GB Maven JARs per slice |
| snapshot-artifact skip (#177) | kie-all overunity.yaml | Skip duplicate 4.7GB upload in Finalize |
| provider_augment_modules (#178) | overunity provider.sh | Discovers Quarkus modules for scoped augmentation |

### What needs verification in next full build (build_mode=full)

**L3 Java test slices** — test_only fix landed 2026-12-31. Runner-slots should now pass. Previous full builds showed them failing with "Compilation failure" because they were receiving `build_mode=full`. The fix routes them `build_mode=test`.

**L4 pnpm test slices** — ran in last full build but hit KIE's `perf-baseline.yaml` check. KIE-side fix needed: update `perf-baseline.yaml` with realistic L4 timing.

---

## Performance journey

```
60m  → Session 1 starting point (pre-#172 fixes)
36m  → Session 1 end (without augment-assemble, which was broken)
29m  → Session 2 (augment-assemble fixed and running at 9m)
```

The bottleneck has shifted from L2 pnpm slices (now 3-5m) to L1 Maven (17m). Further optimization would target L1 caching or parallelisation.

---

## Pipeline topology

```yaml
# docs/pipeline.yaml (current)
L1: incubator-kie, single Maven stack, mvn install -T 1C, -DskipTests
L2: incubator-kie-tools, 6 pnpm slices (a-f)
    + extra-stack: incubator-kie-augment-assemble (runner-slot, starts with L1)
      → 64 Quarkus modules (runtime + deployment), mvn install -pl -am
L3: mode: test, incubator-kie, 4 Maven test slices
    depends-on-runners: [incubator-kie-augment-assemble]
    → starts at ~17m, not waiting for L2 pnpm
L4: mode: test, incubator-kie-tools, 4 pnpm test slices
    depends-on: [L2]  → starts after pnpm build finishes
```

---

## Outstanding TODOs

### KIE-side (kie-overunity/kie-all)

| Item | Priority | Notes |
|------|----------|-------|
| **Verify L3 passes** next full build | High | test_only fix on overunity main; needs one full run to confirm |
| **Update perf-baseline.yaml** for L4 | High | L4 is new; baseline was never set |
| **Add `build_mode=full` scheduled trigger** | Med | No way for L3/L4 to run automatically |
| **Update incubator-kie-tools submodule** | Med | Submodule defaults KOGITO_RUNTIME_version to 10.3.0; env override works but submodule should be updated |

### Overunity (mdproctor/overunity)

| Item | Priority | Notes |
|------|----------|-------|
| **Wire timing-data to slice balancing** | High | Primary lever for further pnpm optimization |
| **Dashboard pipeline visualisation** | Med | #171 |

---

## Key lessons learned this session

**Warm cache version mismatch is catastrophic.** When POMs change version (10.3.0 → 10.3.0-SNAPSHOT), the GitHub Actions cache has JARs at the old version. Even a full reactor `mvn install` can't fix it because parallel builds race with Quarkus bootstrap resolution. Fix: delete stale caches.

**-DskipTests ≠ -Dmaven.test.skip.** `-DskipTests` only skips execution; `testCompile` still runs and triggers Quarkus bootstrap. `-Dmaven.test.skip=true` skips compilation too but breaks test-jar dependencies. Neither is correct alone when the cache is stale.

**Deployment modules must be in the -pl reactor.** Quarkus extension dependency verification needs deployment modules built in the reactor, not just resolved from ~/.m2. The verification checks dependency declarations, and something about the reactor context matters.

**incubator-kie-tools has its own version default.** The submodule at a pinned commit defaults `KOGITO_RUNTIME_version` to `10.3.0`. Must override via env var in build scripts when incubator-kie uses a different version.

---

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |
| Workspace | `/Users/mdproctor/claude/public/overunity` |
