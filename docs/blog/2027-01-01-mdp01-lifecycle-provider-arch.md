---
layout: post
title: "Killing the Case Switch: Lifecycle-Driven Providers"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [mdproctor/overunity]
tags: [architecture, providers, refactoring, lifecycle]
series: issue-180-lifecycle-provider-arch
---

# Killing the Case Switch: Lifecycle-Driven Providers

Overunity's provider system was supposed to be pluggable. Add a folder under `providers/`, implement the functions from INTERFACE.md, set `build.provider: yourprovider` in overunity.yaml. Zero changes to the workflow YAML.

That was the design. The reality was 42 places where the orchestration layer reached past the provider interface and hardcoded `case $PROVIDER in maven|gradle` or `if provider == 'npm'`. Every new provider meant editing three YAML files — reactor.yml, build-level.yml, and build-level.sh. The abstraction leaked in every direction.

I'd been accumulating these in the back of my mind through the KIE pipeline work. Every time a pnpm level needed special handling, the fix was another provider name check in the workflow. When `PRODUCES_M2_ARTIFACTS=false` silently broke npm artifact upload, the root cause was an orchestration layer that assumed Maven unless told otherwise. The provider interface was a fiction — the real contract was scattered across 2,800 lines of YAML.

## The audit

I catalogued every hardcoded provider reference. 42 findings across four categories:

- **21 hardcoded provider checks** — `case maven|gradle`, `if provider == 'npm'`, `~/.m2` paths, `m2-*` artifact names
- **6 irregular mode guards** — `TEST_ONLY` gates that should have been provider decisions
- **5 tangled concerns** — dashboard JSON construction inline in the build loop
- **10 missing lifecycle hooks** — things the provider should declare but the orchestration had to guess

The 42 findings collapsed into three structural changes: provider setup hooks, provider-agnostic artifact naming, and a lifecycle event bus.

## Provider setup hooks

The core idea: the provider declares its requirements, the orchestration queries and acts. No names, no switches.

![Provider hooks before and after](images/provider-hooks-before-after.svg)

Nine new functions, each following a simple convention. Functions that declare a capability — `provider_needs_jdk`, `provider_needs_node`, `provider_accepts_build_flags` — use shell exit codes: 0 means yes, 1 means no. Functions that return data — `provider_cache_key_pattern`, `provider_setup_toolchain` — print to stdout. Functions that perform side effects — `provider_configure_settings`, `provider_purge_stale` — just do the work.

The Maven provider's `provider_configure_settings` replaced 12 lines of inline `settings.xml` creation that appeared in both reactor.yml and build-level.yml. The npm provider's is a no-op — `provider_configure_settings() { :; }`. The orchestration calls it either way and doesn't need to know.

`provider_module_exists` was the subtlest hook. The stale exclusion stripping in build-level.sh was checking `[ -f "$MOD/$BUILD_FILE" ]` — reaching into provider internals to determine whether a module directory is real. Maven checks for `pom.xml`, npm for `package.json`, Rust for `Cargo.toml`. The provider knows; the orchestration shouldn't.

The wiring was mechanical but satisfying. Every `case "$PROVIDER" in maven|gradle)` became an `if provider_accepts_build_flags; then`. Every `if: provider == 'maven' || provider == 'gradle'` became `if: steps.effective-provider.outputs.needs_jdk == 'true'`. The build-level.yml Resolve provider step expanded from 3 lines to 11 — sourcing the provider, querying its declarations, and exporting them as step outputs for downstream `if:` conditions.

## Artifact naming

The `m2-*` prefix was a Maven fossil. Upload names like `m2-L1-engine`, download patterns like `pattern: "m2-*"`, staging in `/tmp/m2-upload` — all of it assumed Maven even when the provider was npm or Rust.

![Artifact naming transition](images/artifact-naming-transition.svg)

New runs upload as `artifacts-L1-engine`. Downloads try `artifacts-*` first, with a backward-compat fallback step that tries `m2-*` — necessary because `source_run_id` resume can download from older runs that used the old naming. The fallback uses `continue-on-error: true` and `merge-multiple: true`, so it adds anything it finds without failing if the old pattern is absent.

The artifact-install block had `~/.m2/repository` hardcoded as the source path. It now reads from `$CACHE_PATH`, which comes from `provider_cache_paths`. An npm provider's cache is `~/.npm`, not `~/.m2`.

## Lifecycle event bus

The dashboard updates were the messiest part of build-level.sh. A 10-line block before the build loop constructed JSON with `test_status: in_progress` for each repo. A 40-line `cleanup_deferred` function in an EXIT trap collected phase result files, built a batch JSON array, sent it to the dashboard, waited 15 seconds, and resent for self-healing against concurrent write races. All of this was build-level.sh's job — a build lifecycle script that also happened to be a dashboard client.

![Lifecycle event bus](images/lifecycle-event-bus.svg)

The extraction created two files. `lifecycle.sh` defines `lifecycle_emit` — it sources `lifecycle-callbacks.sh` and calls `on_${event}` if the function exists. `lifecycle-callbacks.sh` contains the dashboard-specific callbacks: `on_level_start` sends the test batch, `on_level_end` collects deferred results and does the self-healing resend.

Build-level.sh went from 40 lines of dashboard logic to two calls:

```bash
lifecycle_emit "level_start" "$LEVEL" "$REPOS"
trap 'lifecycle_emit "level_end" "$LEVEL"' EXIT
```

The build flow is now about building. The dashboard is a listener.

## The sourcing order bug

Claude's reviewer caught a genuine runtime bug: `provider_accepts_build_flags` was called at line 76, but `source "$SCRIPTS_PATH/providers/$PROVIDER/provider.sh"` didn't happen until line 101. Every CI run would have hit `bash: provider_accepts_build_flags: command not found`. The fix was simple — move the source above the exports block — but the kind of thing that's invisible in a diff review and fatal in production. I added a source-ordering guard test so it can't regress.

## What this opens up

Adding a new provider to overunity now requires exactly one file: `providers/<name>/provider.sh`. Implement the functions from INTERFACE.md, and the orchestration discovers everything it needs through the hooks. No YAML editing, no case switches, no provider names outside the provider directory.

The lifecycle event bus is deliberately minimal — two events, one listener. But the pattern is extensible. `on_artifact_collected`, `on_build_start`, `on_build_end` are obvious next steps. Telemetry, OTEL tracing, Slack notifications — each is a callback, not a modification to the build flow.
