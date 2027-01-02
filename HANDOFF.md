# Session Orientation: KIE Pipeline Status (2027-01-02)

## Current state

Compile pipeline partially green — L1 + augment pass, pnpm slices blocked by air-gap enforcement (331 Maven deps missing from warm cache). Active work: #184 (auto-discover Maven deps in non-Maven providers).

## Immediate next step

Implement #184: `provider_warm_dependencies` in npm provider auto-discovers Maven POMs, sparse-checkouts them, runs `dependency:go-offline`. Then trigger compile run.

## What's green

| Stage | Status | Notes |
|-------|--------|-------|
| L1 (Maven compile) | GREEN | Air-gapped, no downloads |
| L2 augment-assemble | GREEN | 64 Quarkus modules |
| L2 pnpm slices | BLOCKED | 331 Maven deps missing from warm cache |

## What was done this session

### Fixes landed (overunity)

| Fix | Issue | What |
|-----|-------|------|
| SNAPSHOT version restore | — | Reverted 876 POMs in incubator-kie |
| Cache invalidation | — | Deleted stale caches with wrong-version artifacts |
| KOGITO_RUNTIME_version override | — | Override for incubator-kie-tools submodule |
| Deployment modules in augment | #178 | provider_augment_modules discovers sibling deployment/ |
| Provider artifact lifecycle hooks | #180 | collect, restore, snapshot for all providers |
| npm artifact collection | — | dist/, build/, lib/, standalone/ via timestamp-diff |
| Provider setup lifecycle | #180 | provider_needs_jdk/node, provider_setup_toolchain |
| Provider-agnostic artifact naming | #180 | artifacts-* not m2-* |
| Lifecycle event bus | #180 | Dashboard extracted from build flow |
| Runner-slot level deps | #182 | slot-01 needs: [level1] |
| Display mode fix | #182 | OVERUNITY_TEST_ONLY not TEST_ONLY |
| pnpm workspace test setup | #182 | Detects pnpm-lock.yaml, uses pnpm install |
| provider_apply_slice_excludes | — | Maven no-ops, pnpm appends --filter |
| mvn verify for test mode | — | Fixes MDEP-98 |
| provider_test_setup | — | Pre-test workspace setup hook |
| provider_preflight_check | — | Manifest-based dep verification |
| Deterministic retry detection | — | Same error class = not transient |
| BLOCKED_MIRROR enforcement | — | Maven can't download from Central in levels |
| Maven settings for all jobs | — | pnpm jobs get blocked mirror too |
| Air-gap download scan | — | Grep log for "Downloading from", fail/warn |
| OVERUNITY_AIRGAP setting | — | Configurable enforcement (default: true) |
| L0 warm fail-fast | — | Removed || true from warm commands |
| Warm cache manifest artifact | — | Uploaded separately, not embedded in cache |

### Issues filed

| # | Title | Status |
|---|-------|--------|
| #180 | Lifecycle-driven provider architecture | Implemented |
| #182 | #180 gaps: scheduling layer | Partially fixed |
| #183 | Air-gap contract: verify sources + audit stages | Filed |
| #184 | Auto-discover Maven deps in non-Maven providers | Next up |

### Current cache state

- Warm cache (`deps-*`): DELETED — needs rebuild with #184 or warm-maven-poms
- Build cache (`kie-overunity-Linux-*`): 4.4 GB from last green L1
- No in-progress runs

### Air-gap architecture (implemented)

```
L0 (warm cache):
  downloads all deps → generates manifest → saves cache
  
Level jobs:
  restore warm cache → verify manifest → BLOCKED_MIRROR active
  any download → "Downloading from" in log → fail (airgap: true)
```

### What doesn't work yet

| Item | Why | Fix |
|------|-----|-----|
| L2 pnpm slices (air-gap) | 331 Maven deps for Quarkus packages not in warm cache | #184 auto-discover or manual warm-maven-poms |
| L3 Maven tests | Not tested since runner-slot fix | Need green compile first |
| L4 pnpm tests | provider_test_setup needs validation | Need green compile first |

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |
| Workspace | `/Users/mdproctor/claude/public/overunity` |
