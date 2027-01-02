# Session Orientation

## Read these first

1. `/Users/mdproctor/claude/overunity/CLAUDE.md` — overunity project conventions, architecture, build commands
2. `/Users/mdproctor/claude/kie/kie-all/overunity.yaml` — KIE pipeline config (the primary consumer)
3. `/Users/mdproctor/claude/kie/kie-all/docs/pipeline.yaml` — KIE pipeline topology (L1-L4)
4. `git -C /Users/mdproctor/claude/overunity log --oneline -30` — recent changes with rationale in commit messages
5. Memory entries `feedback-ci-antipatterns` and `project-warm-cache-architecture` — mistakes to avoid and architecture decisions

## What we're building

Overunity is a multi-repo CI orchestrator. KIE (`kie-overunity/kie-all`) is the primary consumer — a 656-module Maven + 114-package pnpm monorepo. The pipeline compiles Java (L1), builds TypeScript + Quarkus augmentation (L2), and runs tests (L3/L4).

## What's working

- **L1 Maven compile:** GREEN (18-27m). 656 modules, `mvn install -T 1C`.
- **L2 augment-assemble:** GREEN (7-10m). 64 Quarkus modules with deployment siblings.
- **L2 pnpm slices:** Were GREEN at 3-5m before warm cache was broken. Fix is pushed but UNTESTED.

## The problem we keep having

**The warm cache is incomplete.** Third-party Maven deps (~4 GB) should be downloaded once during L0 (warm step) and cached permanently. Level jobs should NEVER download anything — they're air-gapped.

The warm cache has been 388 MB instead of ~4 GB because `dependency:go-offline` was silently skipped. Four bugs combined:
1. **Step ordering:** extra-warm-commands (submodule checkout) ran AFTER go-offline. go-offline couldn't find the POM → silently skipped.
2. **No `-fae`:** One missing artifact (`substance:4.3`) killed go-offline for all 656 modules after 39 seconds.
3. **`-q` flag:** Suppressed all output including errors. Failures invisible.
4. **Cache-hit skip:** The download step was gated on `cache-hit != true`. A partial 388 MB cache was restored and never completed.

All four are fixed and pushed to overunity main. **Not yet validated in CI.**

## First action this session

```bash
# Delete stale partial warm cache
gh cache delete "deps-Linux-kie-overunity-latest" --repo kie-overunity/kie-all 2>/dev/null

# Trigger compile run — warm step will download ~4 GB of third-party deps
gh workflow run CI --repo kie-overunity/kie-all -f build_mode=compile
```

**What to check:**
- Warm cache annotation: should be ~2+ GB / ~10,000+ files (was 388 MB / 2,982)
- L1: should be GREEN (~20m)
- L2 pnpm slices: should have ZERO downloads (air-gap scan in run-with-progress.sh)
- L2 augment: should be GREEN (~8m)

If pnpm slices still fail with air-gap violations, check `Downloading from` lines in the logs to see what's still missing. The npm provider's `provider_warm_dependencies` has a bootstrap chain that generates maven-base POMs and runs `resolve-plugins` on all pnpm Maven packages.

## Things that DON'T work — read memory `feedback-ci-antipatterns`

- **Never delete GitHub Actions caches.** Versions coexist in `~/.m2`. Clear `.lastUpdated` files only.
- **Never use CI as a test runner.** Test provider functions locally first.
- **Never use `<blocked>true</blocked>` mirror.** It hangs Maven instead of failing fast.
- **Air-gap = complete cache, not a blocked mirror.** Post-build download scan (grep "Downloading from") is the right detection mechanism.

## Architecture: two artifact paths

1. **Warm cache (L0):** third-party deps (~4 GB). `dependency:go-offline`. Saved as `deps-*` cache.
2. **Snapshot artifact (Finalize):** project JARs (~200 MB). `snapshot-artifact: true` in overunity.yaml.

When warm cache is complete: artifact uploads shrink from 2.4 GB to ~200 MB. When incomplete: third-party deps leak into artifact uploads.

## Open issues

| # | Title | Status |
|---|-------|--------|
| #180 | Lifecycle-driven provider architecture | Implemented, some gaps remain (#182) |
| #182 | Scheduling layer gaps | Runner-slot level deps fixed, others open |
| #183 | Air-gap contract: verify sources + audit stages | Partially implemented |
| #184 | Auto-discover Maven deps in non-Maven providers | Implemented, needs CI validation |
| #185 | Maven wrapper in CI | Branch `issue-185-maven-wrapper-ci`, needs merge + validation |

## Branch state

- `main` (overunity): all fixes pushed
- `issue-185-maven-wrapper-ci` (overunity): `_mvn_cmd()` uses `mvnw` when available
- `main` (kie-all): SNAPSHOT restore, KOGITO version override, mode-driven packaging, snapshot-artifact re-enabled

## Repos

| Repo | Location |
|------|----------|
| mdproctor/overunity | /Users/mdproctor/claude/overunity |
| kie-overunity/kie-all | /Users/mdproctor/claude/kie/kie-all |
| kie-overunity/incubator-kie | submodule in kie-all |
| kie-overunity/incubator-kie-tools | submodule in kie-all |
| Workspace | /Users/mdproctor/claude/public/overunity |
