# Session Orientation: KIE pipeline speed — L3/L4 analysis

**Goal:** Get KIE end-to-end build from 74 min → <70 min.
The main blocker is the sequential L3→L4 chain adding ~34 min to the critical path.
A fresh session should approach this with first principles — there may be a structural
solution we haven't tried yet.

---

## Active build to check first

```bash
gh run list --repo kie-overunity/kie-all --workflow CI --limit 3
```

Run **52589727316** may still be in progress or just finished. It will have FAILED
at L4-concurrent (same race condition as before — it was triggered before the pipeline
revert landed). Trigger a clean baseline build if needed:

```bash
gh workflow run CI --repo kie-overunity/kie-all
```

---

## What was accomplished this session (all landed on overunity main)

| Feature | Description |
|---------|-------------|
| **Health check extension system** | `check-reactor-impact.py` orchestrator; 6 built-in checks (`level-dependency-order`, `concurrency-change`, `timeout-budget`, `dependency-mismatch`, `maven`, `pnpm`); `healthcheck.py` plugin interface; CI hook on reactor.yml changes |
| **#160: Generalize depends-on** | Removed level4-concurrent/level4-sequential two-slot approach; each of L4-L7 now lists all prior levels in `needs:` with `if:` gating on `per-level-dep` from pipeline.yaml; `casehub-snapshot` renamed to `{project-key}-snapshot` |
| **npm fix** | `--workspace-concurrency=1` added to `provider_slice_flags` |
| **#161: Named topology routing** | `topologies:` section in overunity.yaml; `topology` input on reactor.yml; allows `gh workflow run ci.yml -f topology=snapshot` |
| **BOM pre-install removed from L2** | `build-kie-tools.sh` BOM mvn install block removed — extra-warm-commands now handles this in warm-cache; saves ~2-3 min per L2 runner |
| **Docs overhaul** | health-checks.md (new), architecture.md (concurrent level diagram), pipeline-format.md, configuration.md (topologies:), website two-page docs, build-docs.py fixed |
| **KIE pipeline.yaml** | L4 reverted to `depends-on: [L3]` (sequential, correct) |

---

## Repos and their roles

| Repo | Location | What it is |
|------|----------|------------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` | The CI orchestrator — changes here affect ALL consumers |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` | Orchestrator — pipeline.yaml, overunity.yaml, build-kie-tools.sh |
| `kie-overunity/incubator-kie` | submodule of above | Maven 656 modules, version 10.3.0 |
| `kie-overunity/incubator-kie-tools` | submodule of above | pnpm 145 packages |

---

## Pipeline structure (current state, all fixes applied)

```
warm-cache (44s): external Maven deps + extra-warm-commands BOM pre-install
  → L1 (level1): Maven 656 modules, -T 1C, ~16m
    → L2 (level2): pnpm 4 slices, ~25-32m (BOM removal working; variance remains)
      → L3 (level3): Quarkus augmentation, -Dmaven.assembly.skip=true, ~16m
        → L4 (level4): Assembly, full mvn install, ~18m
```

**Critical path:** overheads(1.5m) + L1(16m) + L2(32m) + L3(16m) + L4(18m) = **~83m**
**Target:** <70m (need 13+ min savings)

---

## The L3/L4 problem — full first-principles analysis

### Why L3 and L4 are separate levels

L3 (Quarkus augmentation) was broken out as its own level SPECIFICALLY to decouple
augmentation from assembly:

- **L3** runs `mvn install -Dmaven.assembly.skip=true` → produces Quarkus deployment
  JARs (augmented bytecode), installs them to `~/.m2`, uploads as `m2-L3-incubator-kie`
  GitHub Actions artifact.
- **L4** runs `mvn install` (no Quarkus or assembly skip) → downloads `m2-L3-incubator-kie`,
  restores into `~/.m2`, then runs augmentation+assembly with augmented JARs available.

### Why concurrent L3∥L4 fails (definitively proven)

L3 and L4 run on **different runners** — no shared filesystem. L4 gets L3's
augmented JARs only via the GitHub Actions artifact download at job start. If L4
starts concurrently with L3, the artifact doesn't exist yet. L4 builds without
augmented JARs. When `-T 1C` parallel Maven reaches `drools-canonical-model`
(which uses annotation processors that need Quarkus deployment JARs from L3),
it hits a non-deterministic race → compilation failure.

**Run A (52488934402) — concurrent, SUCCEEDED:** L4 took 19m34s vs L3's 18m26s.
L4 finished 66s AFTER L3. By the time L4's annotation processors ran, L3 had
finished uploading its artifact — L4 never needed it at job start because L4's
build happened to progress slowly enough that L3 finished first. **SUCCESS BY LUCK.**

**Run B (52589716216) — concurrent, FAILED in 2m10s Maven wall-clock:** Same
concurrent config but L4 progressed faster through the early Maven modules and hit
the annotation-processor step while L3 was still running. Race exposed.

**Conclusion:** `depends-on: [L3]` is CORRECT and NECESSARY. Sequential is not a
bug — it's the design. The question is how to make L3 itself faster.

### The time cost

Sequential L3→L4 adds L3's full wall-clock to the critical path. At ~16-18m,
this is the single biggest lever remaining. Solving L3 speed = solving the target.

---

## What to explore next session — the L3/L4 problem

### Option A: L3 split stacks (most promising — 7-9m saving)

L3 runs a single `incubator-kie` stack with all 656 Maven modules. If the modules
can be split into two independent groups that augment in parallel:

- **Stack 1:** drools + optaplanner modules
- **Stack 2:** kogito + jbpm modules

Each stack becomes its own runner. If they're independent at the augmentation phase,
L3 wall-clock halves to ~8-9m.

**Effort:** M — requires dependency boundary analysis.

**Key question:** At Quarkus augmentation time, do drools modules import kogito
packages or vice versa? If not, the split is safe. Check via:
```bash
# Look for cross-domain imports in generated bytecode or deployment JARs
# Check if kogito-maven-plugin processes drools artifacts or vice versa
```

If safe: L3→L4 sequential = 9+18 = 27m (was 34m). Total: ~74m.
Still not <70m alone — combine with Option B or Option C.

### Option B: L4 flags audit — eliminate redundant augmentation (8-10m saving?)

**Key insight:** L4 currently has NO Quarkus skip flags. This means L4 runs Quarkus
augmentation AGAIN for all 656 modules — the same work L3 already did. L4 then
also runs assembly.

If L4 added `-Dquarkus.build.skip=true -Dquarkus.generate-code.skip=true` to
SKIP augmentation (relying entirely on L3's augmented JARs already in `~/.m2`
from the downloaded `m2-L3-incubator-kie` artifact), L4 would only run assembly.

Assembly time is a fraction of full augmentation+assembly. This could cut L4 from
~18m to ~8-10m.

**Verification:** Check KIE's pipeline.yaml L4 flags. Then verify: does the L4
build actually NEED to re-augment, or does it just need the augmented JARs
(which L3 already provides via the artifact download)?

```yaml
# Current L4 flags (run this in a dry-run to see what augmentation does in L4):
mvn -f incubator-kie/pom.xml -fae -T 1C -DskipTests -DskipITs ... install
# No -Dquarkus.build.skip=true — L4 re-augments everything
```

If L4 can skip augmentation: L3+L4 = 16+8 = 24m (was 34m). Total: ~71m.
Combined with L3 split: ~63-65m. **This would hit <70m.**

**Risk:** Some L4 assembly targets may require a fresh augmentation pass (not just
reading L3's output). Need to test with a dry run.

### Option C: L2 slice rebalancing (2-3m saving)

Current L2 timings: slice-a 25m, slice-d 24m (fast), slice-b 31m, slice-c 32m (slow).
8m variance. The slow slices contain heavier packages (VS Code webpack bundles, Go builds).

Identify which packages are in slow slices, move some to fast slices.
`generate-slices.py --dry-run` shows current assignment by pnpm workspace topology.

### Option D: L3 Maven profiling (prerequisite for A/B)

Before deciding on split strategy, profile L3's actual module timing:
```bash
# Parse L3 job log for slowest augmentation steps
gh run view <L3-run-id> --repo kie-overunity/kie-all --job <L3-job-id> --log 2>&1 \
  | grep "BUILD\|seconds\|elapsed\|---" | grep -v "HEAL\|WARN" | head -50
```

Find the top 5 slowest module augmentations. If 2-3 modules dominate (e.g.,
kogito-quarkus extensions), the split strategy becomes clearer.

---

## TODO — ordered by implementation priority

### Phase 1 — Speed (the focus)

1. **L4 flags audit** — Can L4 skip redundant augmentation with `-Dquarkus.build.skip=true`?
   XS effort, potentially 8-10m saving. Try first — lowest risk, highest return if it works.

2. **L3 Maven profiling** — Identify slowest augmentation modules before splitting.
   XS effort, informs #3.

3. **L3 split stacks** — drools/optaplanner ∥ kogito/jbpm parallel augmentation.
   M effort. Needs dependency boundary analysis (see investigation above).
   Saves ~7-9m on L3 wall-clock.

4. **L2 slice rebalancing** — Move heavy packages from slice-b/c to slice-a/d.
   S effort. Saves ~2-3m.

### Phase 2 — Architecture

5. **Fix provider_install_base for submodule repos** (#6 original) — `provider_install_base`
   silently skips base-modules when Maven source is in a submodule. Needed for
   proper warm-cache L0 BOM approach.

6. **Dynamic level dependencies** — TODO #7 from before. reactor.yml `needs:` is
   static YAML; the per-level-dep output from compute-matrices is the right foundation
   but the actual `needs:` still can't be dynamic. Consider the flag-based approach
   (opt-in per consumer via overunity.yaml) if use cases emerge.

7. **Snapshot topology CI** (#161 follow-up) — Wire `docs/snapshot.yaml` for KIE
   so individual repos can download `{project-key}-snapshot` without waiting for
   the full reactor.

### Phase 3 — Robustness

8. **Dep cache contamination guard** — `.lastUpdated` failure records in the dep cache
   silently broke the pipeline for multiple runs this session. Add version-stamped
   cache key or CI check.

9. **L3 resume test** — `resume_from=L3` has never been exercised.

10. **Win32 CI validation** — Audited but never CI-tested.

### Phase 4 — Polish

11. **Dashboard clickable history** — phases data exists per build; add click-to-expand.

12. **Upstream adoption doc** — single root-env/env/index.js line change eliminates
    all fork overhead.

13. **Dashboard screenshot** — for the Tiago pitch.

---

## Key non-obvious facts

- **10.3.0 is a release version** — Maven finds it by exact path, no SNAPSHOT metadata needed.
- **extra-warm-commands now fail-fast** — previously `2>/dev/null || true` swallowed
  all failures silently. Optional commands need `|| true` explicitly.
- **BOM pre-install removed from build-kie-tools.sh** — this was the safety net for L2
  runners. It's gone. extra-warm-commands in warm-cache does the same job reliably.
- **check-pipeline-consistency.py** has 3 lint rules: sequential Maven (no -T), extra-warm-commands
  without submodule init, base-modules paths without repo prefix.
- **The health check system** auto-discovers `healthcheck.py` files — drop one in
  `scripts/checks/*/`, `scripts/providers/*/`, or `scripts/backends/*/*/` and it runs.
- **per-level-dep** output from compute-matrices.py drives level4-7 `if:` conditions.
  The `needs:` lists all prior levels (GitHub Actions static constraint); only the
  declared dependency needs to succeed.
- **Named topology** (`topology` input on reactor.yml) routes to a different pipeline
  file without any other config changes. Snapshot topology = `levels: []` pipeline.
- **L4 concurrent ran once successfully (Run A) by luck** — L4 happened to progress
  slowly enough that L3 finished first. NOT a valid validation of concurrency safety.
