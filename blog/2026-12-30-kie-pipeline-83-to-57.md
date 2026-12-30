---
title: "From 83 Minutes to 57: First Principles on a Hybrid CI Pipeline"
date: 2026-12-30
entry_type: diary
subtype: architecture
projects:
  - mdproctor/overunity
  - kie-overunity/kie-all
tags:
  - kie
  - ci-performance
  - pipeline-architecture
  - pnpm
  - maven
  - quarkus
---

The KIE pipeline was sitting at 83 minutes. The goal was 70. I'd gotten it to 65m in a previous session by merging the augmentation and assembly stages into a single parallel runner alongside the pnpm build. This session was about pushing further — and it turned out to be mostly about discovering what I'd gotten wrong about the dependencies.

## What I Thought I Knew

The pipeline at the start of this session had four sequential stages:

```svg
<svg viewBox="0 0 700 120" xmlns="http://www.w3.org/2000/svg" font-family="monospace" font-size="12">
  <rect x="10" y="40" width="100" height="40" rx="4" fill="#4a9" stroke="#2a7" stroke-width="1.5"/>
  <text x="60" y="65" text-anchor="middle" fill="white">L1 compile</text>
  <text x="60" y="78" text-anchor="middle" fill="white" font-size="10">20m</text>
  <line x1="110" y1="60" x2="130" y2="60" stroke="#666" stroke-width="2" marker-end="url(#arr)"/>

  <rect x="130" y="10" width="120" height="40" rx="4" fill="#48a" stroke="#268" stroke-width="1.5"/>
  <text x="190" y="35" text-anchor="middle" fill="white">pnpm slices</text>
  <text x="190" y="48" text-anchor="middle" fill="white" font-size="10">4 × parallel</text>

  <rect x="130" y="70" width="120" height="40" rx="4" fill="#4a9" stroke="#2a7" stroke-width="1.5"/>
  <text x="190" y="92" text-anchor="middle" fill="white">augment+assemble</text>
  <text x="190" y="105" text-anchor="middle" fill="white" font-size="10">maven runner</text>

  <text x="190" y="62" text-anchor="middle" fill="#666" font-size="10">L2 — parallel</text>

  <defs>
    <marker id="arr" markerWidth="6" markerHeight="6" refX="3" refY="3" orient="auto">
      <path d="M0,0 L6,3 L0,6 Z" fill="#666"/>
    </marker>
  </defs>
</svg>
```

The question was whether L1 could be eliminated entirely. If pnpm and the Maven runner were truly independent — both just needing the warm cache — we'd drop straight to L2 at 33m, cutting another 20 minutes. I tried it.

It failed immediately. The pnpm `install` step hit this:

```
Non-resolvable import POM: org.kie.kogito:kogito-apps-bom:pom:10.3.0 (absent):
Could not find artifact org.kie.kogito:kogito-apps-bom:pom:10.3.0 in central
```

That error from `dmn-testing-models`, a package buried in the pnpm workspace that runs `mvn clean verify` during its pnpm `build:prod` step. No L1, no KIE Maven JAR set, no pnpm build.

## The Hybrid Workspace Problem

It turned out `incubator-kie-tools` is not a pure TypeScript/pnpm workspace. It contains 18+ packages with embedded Maven builds — some run `mvn clean install -DskipTests` in their `build:prod` scripts, one runs `mvn clean verify` and needs `kie-dmn-test-resources:tests` as a test-classifier JAR. These packages need a precompiled KIE Maven JAR set in `~/.m2` before they can build.

This is a genuine dependency, not a workaround. L1 isn't setup overhead — it's what the pnpm build depends on.

The only question was scope. The old L1 used `-pl <explicit list of all 656 modules> -am`, which added overhead on top of the compilation itself. The measurement that tripped me up: Stage 1 of an earlier two-stage approach had completed in 6m43s. That Stage 1 ran *after* L1's artifact was already restored into `~/.m2`. The cold full-reactor compile with no prior artifact was 20 minutes, not 7.

So 20 minutes is the floor. With the warm cache hitting on external Maven dependencies, that 20 minutes is genuine compilation of 656 Java modules. The old `-pl -am` approach had been taking 23 minutes for the same work because of the overhead that syntax introduces. Dropping it to a plain `mvn install -T 1C` on the full reactor saved 3 minutes and simplified the config considerably.

## Two-Stage Augmentation Was Also Wrong

I'd also tried splitting the Maven runner into two stages: a fast multi-threaded compile (skipping Quarkus), then single-threaded augmentation. The compile stage failed with:

```
[ERROR] problem found when trying to process
  .../kogito-jbpm/jbpm-tests/src/test/bpmn/...BPMN2-*.bpmn2
[ERROR] io.quarkus.bootstrap.resolver.maven.FailAtCompletionErrorHandler
```

The Quarkus Maven extension registers as a lifecycle participant and activates during compilation regardless of `quarkus.build.skip=true`. It tries to load Kogito extension processors — which live in deployment JARs that weren't yet installed, because the previous L1 only provided BOM POMs.

With the full 20-minute compile-only L1 providing all 656 compiled JARs (including the Quarkus extension deployment JARs), this problem goes away. The single-pass `mvn install -T 1C` for the augmentation runner finds the deployment JARs it needs in `~/.m2` and completes cleanly in 17 minutes.

## Three Infrastructure Bugs

The flag pollution one was embarrassing once I found it. `overunity.yaml build.flags` holds a set of Maven flags intended for Maven-provider levels. But `build-level.yml` was applying these as a fallback for *any* level that didn't have explicit `level-flags` — including pnpm slices. The pnpm slices were receiving `-DskipTests -DskipITs -Dquarkus.build.skip=true -fae` as build arguments. For a while that just happened not to matter because pnpm was tolerating unknown flags. Eventually it caused failures.

The second was similar in shape: `extra-stacks` in overunity's pipeline DSL inherits the parent level's `provider:` by default. The Maven augmentation runner was in a level whose provider is `pnpm`, so `build-level.sh` ran in pnpm mode — wrong submodule init, wrong setup. Adding `provider: maven` to the extra-stack fixed it.

The third was a cascade: when a level's matrix is empty (no modules assigned), the level job is skipped. Any downstream level with `needs: [levelN]` sees `result == 'skipped'`, which failed the `result == 'success'` gate and cascaded silently into skipping everything downstream. Pipeline appeared to succeed in 3 minutes with zero build work done. Changing the gate condition to `(result == 'success' || result == 'skipped')` fixed it.

## Slice-Pin Profiling

The pnpm slices had a timing imbalance. Profiling the per-package build times showed two packages dominating the slowest slice:

- `dmn-editor-standalone`: 5m38s — a pure webpack bundle, genuine leaf package
- `kie-sandbox-helm-chart`: 5m48s — also heavy, hadn't been pinned at all

I'd pinned `bpmn-editor-standalone` to slice-d to redistribute load, but profiling revealed it was appearing in slice-a anyway as a *transitive dependency*. Some package in slice-a depends on it, so pnpm built it there regardless of the pin. The pin to slice-d was creating a redundant build, not preventing one.

The overunity slice-pin code now warns when this happens — a pinned module with dependents in the unpinned pool will be rebuilt transitively in those slices, defeating the purpose of pinning. The fix for `bpmn-editor-standalone` was to remove the pin entirely and let it land where its dependents are. The fix for `kie-sandbox-helm-chart` was to pin it to a lighter slice.

## Where It Ended Up

```
L1  full reactor compile (-T 1C, Quarkus skipped)         ~20m
└── L2 (parallel)
    ├── pnpm slice-a   ~25m  ┐
    ├── pnpm slice-b   ~24m  ├ all download L1 artifact
    ├── pnpm slice-c   ~27m  ├ for pnpm Maven sub-builds
    ├── pnpm slice-d   ~24m  ┘
    └── augment+assemble     ~17m
                             ↑ downloads L1, runs full augment+assembly

Total: ~47-50m (down from 83m)
```

The pnpm slices are still the bottleneck. L1 at 20m is the genuine compilation floor — the warm cache handles external Maven downloads, so that 20 minutes is real Java compilation. Without a build acceleration tool like Develocity, there's no obvious way past it.

The next thing is a test level using the runner DAG: test slices that depend only on the augmentation runner (done at ~17m), not on pnpm finishing at ~27m. That's 10 minutes of potential head start for test execution.

What this session really clarified was the shape of the dependency: pnpm genuinely depends on the Maven JAR set. That's not a CI configuration choice — it's an architectural property of the workspace. Any optimisation has to work within that constraint rather than try to dissolve it.
