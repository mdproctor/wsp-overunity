# Session Orientation (2027-01-02)

## First action

Trigger a compile run. The warm cache fixes (step ordering + `-fae`) are pushed but untested in CI. Delete the stale warm cache first:

```bash
gh cache delete "deps-Linux-kie-overunity-latest" --repo kie-overunity/kie-all 2>/dev/null
gh workflow run CI --repo kie-overunity/kie-all -f build_mode=compile
```

The warm step should take ~7-10 minutes (go-offline downloading ~4 GB of third-party deps). Check the warm cache size in annotations — should be ~2+ GB, not 388 MB.

If pnpm slices still fail with air-gap violations, check how many downloads. Should be near zero if the warm cache is complete.

## Root causes found this session

### 1. Warm cache go-offline silently skipped (THE root cause)

`extra-warm-commands` (which checkout submodules) ran AFTER the per-repo warm loop (which runs go-offline). go-offline checks `if [ -f "$repo/$BUILD_FILE" ]` — the file didn't exist because the submodule wasn't checked out yet. go-offline was silently skipped. Warm cache only had BOMs (388 MB) instead of full third-party deps (~4 GB).

**Fixed:** `reactor.yml` — extra-warm-commands moved before per-repo warm loop.

### 2. go-offline aborted at first missing artifact

`dependency:go-offline` without `-fae` stopped at `net.java.desktop:substance:4.3` (genuinely doesn't exist on Central). This killed go-offline for all 656 modules after 39 seconds.

**Fixed:** Added `-fae` to `provider_warm_cache_repo`.

### 3. go-offline output suppressed

`-q` flag hid all go-offline output including error messages. Failures were invisible.

**Fixed:** Removed `-q` from `provider_warm_cache_repo`.

### 4. Download step skipped on cache hit

The download step (containing go-offline + extra-warm-commands) was gated on `cache-hit != true`. A partial warm cache (388 MB) was restored and never completed.

**Fixed:** Changed to `if: always()`.

## Architecture: two artifact paths

Commit `210fdabd` established this — it was working before this session:

1. **Warm cache (L0):** third-party deps only, ~4 GB, immutable after first population
2. **Snapshot artifact (Finalize):** project JARs only, ~200 MB

The build cache (`kie-overunity-Linux-*`, 4.4 GB) is a superset that mixed both paths. With a complete warm cache, the build cache shrinks and the snapshot artifact handles project deps.

`snapshot-artifact: true` re-enabled in KIE overunity.yaml (was disabled by #177 because the incomplete warm cache made it 4.7 GB).

## What's on branches

- `main` (overunity): all fixes pushed — warm ordering, `-fae`, `-q` removed, always-run download step, provider lifecycle hooks, air-gap scan, deterministic retry, mvn verify for tests, provider_test_setup, provider_apply_slice_excludes, npm Maven artifact collection, auto-discovery (#184)
- `issue-185-maven-wrapper-ci` (overunity): Maven provider uses `mvnw` when available. Not merged — needs CI validation.
- `main` (kie-all): KOGITO_RUNTIME_version override, mode-driven packaging, incubator-kie SNAPSHOT restore, snapshot-artifact re-enabled

## Issues filed

| # | Title | Status |
|---|-------|--------|
| #180 | Lifecycle-driven provider architecture | Implemented |
| #182 | Scheduling layer gaps | Partially fixed |
| #183 | Air-gap contract | Partially implemented |
| #184 | Auto-discover Maven deps in non-Maven providers | Implemented |
| #185 | Maven wrapper in CI | Branch ready, needs merge |

## What's green

- L1 Maven compile: GREEN (18-27m)
- L2 augment-assemble: GREEN (7-10m)
- L2 pnpm slices: BLOCKED by incomplete warm cache (fix pushed, untested)

## Repos

| Repo | Location |
|------|----------|
| mdproctor/overunity | /Users/mdproctor/claude/overunity |
| kie-overunity/kie-all | /Users/mdproctor/claude/kie/kie-all |
| Workspace | /Users/mdproctor/claude/public/overunity |
