# Session Orientation: KIE pipeline — 57m build, clean state

## Current pipeline (working, latest successful build 52700814325)

```
L1: mvn install -T 1C -Dquarkus.build.skip=true -Dmaven.assembly.skip=true
    (~20m — full reactor compile, all 656 modules, provides JARs for pnpm + Quarkus processors)

L2 (parallel runners, all after L1):
  pnpm slice-a  (~25m after repin)   ┐
  pnpm slice-b  (~24m)               │ all 4 download m2-L1-incubator-kie
  pnpm slice-c  (~27m after repin)   │ for pnpm Maven sub-builds
  pnpm slice-d  (~24m)               ┘
  augment+assemble (~17m)  ← downloads L1 artifact, runs full mvn install -T 1C

Total: ~20m (L1) + ~27m (L2) ≈ 47-50m  [actual run: 57m inc. finalize/overhead]
```

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |

## Key learnings from this session

**Why L1 can't be eliminated:** pnpm workspace has hybrid packages (dmn-testing-models, drools-lsp, jbpm-*, extended-services-java, etc.) that embed `mvn clean install/verify` during their pnpm `build:prod` or `install` scripts. These need compiled KIE JARs in `~/.m2`. Without L1, they fail. Issue #19 closed with this finding.

**Why L1 is 20m not 23m:** Old L1 used `-pl <656 modules> -am` which had overhead. Full reactor (no `-pl`, no `-am`) lets Maven parallelize the native dependency graph — same 656 modules, faster.

**Why L1 at 20m is the floor:** Warm cache hits (355MB). The 20m is genuine Java compilation, not downloading. No easy wins without Develocity-style build acceleration.

**Flag pollution bug (fixed):** `overunity.yaml build.flags` global Maven flags were leaking into pnpm providers via `matrix.level_flags || inputs.build_flags` fallback in `build-level.yml`. Fixed: `effective-flags` step now only passes global flags to Maven/Gradle providers.

**Provider inheritance bug (fixed):** `extra-stacks` without explicit `provider:` inherited the level's provider (pnpm). Maven augment-assemble runner was running in pnpm mode. Fixed: added `provider: maven` to the extra-stack.

**Slice-pins transitive leak (found in profiling):** `bpmn-editor-standalone` pinned to slice-d was also being built transitively in slice-a (something in slice-a depends on it). Removed the pin — slice-d no longer wastes 3m33s. The slice-a transitive build is unavoidable.

**Actual slice-a bottleneck:** `kie-sandbox-helm-chart` (5m48s) was the heaviest package, not the pinned ones. Pinned to slice-c. `dmn-editor-standalone` (5m38s) correctly pinned to slice-a.

## Slice-pins current state

```yaml
slice-pins:
  packages/dmn-editor-standalone: a   # 5m38s leaf — slice-a
  packages/kie-sandbox-helm-chart: c  # 5m48s — moved to slice-c (was slice-a bottleneck)
  # bpmn-editor-standalone removed — transitive leak into slice-a, pin was counterproductive
```

## Open issues

- **kie-all#20**: Test level — Maven test slices using runner DAG (#164). Design done (augment-assemble finishes at ~17m, test slices start there, don't wait for pnpm). Implementation pending.
- **overunity#164**: Runner DAG landed in overunity. Not yet wired into kie-all (needs test level to exist first).
- **overunity#165**: Fixed (skipped upstream levels no longer block downstream chain).

## Infrastructure changes this session (all landed)

| Change | Repo | What |
|--------|------|------|
| `extra-stacks` in compute-matrices | overunity | Add Maven runner to pnpm level |
| `slice-pins` in generate-slices | overunity | Pin heavy packages to specific slices |
| Slice-pin guards + integrity check | overunity | Warn on transitive leaks, assert no duplicates |
| pnpm healthcheck: slice-pins validation | overunity | Structural config errors caught at commit time |
| Flag pollution fix in build-level.yml | overunity | Maven flags no longer leak to pnpm providers |
| Tool binaries skip for non-pnpm | overunity | L1 doesn't restore playwright/helm-docs |
| `effective-flags` step | overunity | Per-provider flag routing |
| #165 fix (skipped levels → downstream) | overunity | Downstream levels now run after skipped upstream |
| Runner DAG (#164) | overunity | depends-on-runners: at stack level |
| Full-reactor L1 (no -pl -am) | kie-all | 20m instead of 23m |
| augment-assemble as extra-stack | kie-all | Parallel with pnpm, provider:maven |
| Single-pass augment (no two-stage) | kie-all | Avoid Quarkus bootstrap errors |
| Removed build.flags from overunity.yaml | kie-all | No more global Maven flag pollution |
| Slice-pin rebalancing | kie-all | kie-sandbox-helm-chart→c, removed bpmn pin |
