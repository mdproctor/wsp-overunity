# Session Orientation: KIE pipeline restructure — L2 parallelism

**Goal:** Get KIE end-to-end build from 83m → ~48m by running Maven augmentation+assembly
in parallel with the pnpm build, as parallel runners in the same level.

**Active build:** 52619396747 — first run of the restructured pipeline. Check it first.

```bash
gh run list --repo kie-overunity/kie-all --workflow CI --limit 3
gh run view 52619396747 --repo kie-overunity/kie-all
```

---

## What changed this session

### Structural insight
L3 (Maven augmentation of `incubator-kie`) and L2 (pnpm build of `incubator-kie-tools`)
had no real dependency between them. Confirmed by:
- `assembly-drools.xml`: purely Maven artifact coordinates, no pnpm output
- `build-kie-tools.sh`: reads `~/.m2` for KIE runtime JARs (from L1 artifact), not L3 output
- L3's pom builds `incubator-kie` Maven modules — no connection to `incubator-kie-tools`

L2 and L3 belong in the same level as parallel runners, not sequential levels.

### New pipeline structure (2 levels only)

```
L1: Maven base compile (single runner, -T 1C, 16m)
    Provides m2-L1-incubator-kie: base JARs for pnpm + kie-maven-plugin for reactor

L2: parallel runners, all dependent on L1
    ├── pnpm slice-a (incubator-kie-tools, ~25m)
    ├── pnpm slice-b (incubator-kie-tools, ~31m)
    ├── pnpm slice-c (incubator-kie-tools, ~32m)
    ├── pnpm slice-d (incubator-kie-tools, ~24m)
    └── incubator-kie-augment-assemble (Maven, ~18-23m, two stages)
        Stage 1: mvn install -T 1C ... -Dquarkus.build.skip=true -Dmaven.assembly.skip=true
        Stage 2: mvn install (no -T, augmentation single-threaded + assembly)
```

Level completes when ALL runners finish: max(32m_pnpm, ~20m_maven) = **~32m**

**Expected critical path: L1(16m) + L2(32m) = 48m vs prior 83m**

### Files changed

| Repo | File | What |
|------|------|------|
| `mdproctor/overunity` | `scripts/compute-matrices.py` | Added `extra-stacks:` support in sliced levels |
| `kie-overunity/kie-all` | `docs/pipeline.yaml` | Merged L3+L4 into L2 extra-stack; removed L3 and L4 |
| `kie-overunity/kie-all` | `scripts/build-kie-augment-assemble.sh` | Two-stage Maven build script |

### Bug fixed (in prior session's commit)
`6f2ade5` accidentally set L3's `depends-on: [L3]` (self-reference). Now moot — L3 is removed.

---

## Repos and their roles

| Repo | Location | What it is |
|------|----------|------------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` | The CI orchestrator |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` | Orchestrator — pipeline.yaml, overunity.yaml, build-kie-tools.sh |
| `kie-overunity/incubator-kie` | submodule of above | Maven 656 modules |
| `kie-overunity/incubator-kie-tools` | submodule of above | pnpm 145 packages |

---

## What to watch for in 52619396747

### Happy path
L2 shows 5 parallel runners:
- `incubator-kie-tools-slice-a/b/c/d` (pnpm, finishes in ~32m)
- `incubator-kie-augment-assemble` (Maven, finishes in ~20m)

L2 completes in ~32m. Total run ~50m. 

### Failure modes to investigate

**Stage 1 failure (compile):**
- Maven compile error — a module that imports Quarkus-generated code at compile time
- Fix: remove `-Dquarkus.generate-code.skip=true` from Stage 1 of `build-kie-augment-assemble.sh`
  so code generation runs in Stage 1 too (still multi-threaded, still faster than current)

**Stage 2 failure (augmentation):**
- Quarkus augmentation error on a module
- Check if it needs `drools-canonical-model` annotation processors
- Those are within the same reactor so Maven dependency order handles them

**extra-stacks not appearing in job list:**
- The `extra-stacks` field may not be parsed from pipeline.yaml correctly
- Check compute-matrices.py output: `python3 scripts/compute-matrices.py --pipeline docs/pipeline.yaml --preview`

**Maven runner needs L2-pnpm output (assembly bundles pnpm):**
- Unlikely — both assembly descriptors confirmed pure Maven artifact coordinates
- If assembly fails looking for pnpm-built content, we'd need to split assembly back out

---

## If 52619396747 fails at Stage 1 (Quarkus generate-code)

Edit `/Users/mdproctor/claude/kie/kie-all/scripts/build-kie-augment-assemble.sh`:

Remove `-Dquarkus.generate-code.skip=true` from Stage 1. Stage 1 becomes:
```bash
mvn $COMMON_FLAGS -T 1C -Dquarkus.build.skip=true -Dmaven.assembly.skip=true install
```

This still multi-threads compilation but allows Quarkus code generation.
Stage 2 then runs augmentation+assembly single-threaded as before.

---

## Prior context (from last session)

### L3∥L4 concurrent failure (why sequential was needed before)
- Run 52488934402: concurrent succeeded by luck (L4 happened to be slow enough)
- Run 52589716216: concurrent failed in 2m10s (L4 hit annotation processors before L3 finished)
- Root cause: L4 on separate runner needed augmented JARs from L3 via artifact upload
- New approach: one Maven reactor, one runner — no cross-runner artifact race possible

### Key non-obvious facts
- **10.3.0 is a release version** — Maven finds it by exact path
- **build-kie-tools.sh line 38**: `DROOLS_AND_KOGITO_LOCAL_M2_REPO="$HOME/.m2/repository"` — pnpm reads L1's Maven JARs, NOT L3
- **Assembly is pure Maven**: `assembly-drools.xml` only references `org.kie:*` / `org.drools:*` Maven coordinates
- **kie-maven-plugin** is in L1's `-pl` list — installed to `~/.m2` before L2 starts, so Maven runner can use it as a plugin

---

## TODO (after build result known)

### If build succeeds
1. Measure actual L2 wall-clock time — confirm ~32m (pnpm bottleneck)
2. Measure Maven runner time — Stage 1 and Stage 2 separately (check job logs)
3. Consider whether Stage 2 augmentation can be sped up (L3 split stacks concept still applies within one runner if modules are independent)
4. Update HANDOFF with real timings

### If build fails
See failure modes above. Most likely fix is removing `-Dquarkus.generate-code.skip=true` from Stage 1.

### Future work (not this session)
- Testing architecture: compile level → test slices (separate levels, enables granular resume)
- L2 slice rebalancing (slice-b/c are slower, 2-3m potential saving)
