# Overunity Handoff

**Branch:** `issue-096-reactor-startup-failure` (stacked on `issue-094-single-repo-mode`)
**Active issue:** #96 — reactor.yml startup_failure when called via workflow_call
**Status:** Design and plan complete. Implementation not started.

## What happened this session

**Implemented #94 (single-repo mode)** — 3 bug fixes + display name mapping:
1. Synthetic pipeline L0→L1 (L0 was never consumed by any build job)
2. Artifact download resilience (single-repo flag, continue-on-error)
3. Artifact collection guard (skip prefix matching for repo `.`)
4. Display names via `--repo-name` in compute-matrices.py

5 new tests. All passing. #94 marked done.

**Diagnosed #96 (startup_failure)** — root cause: undocumented ~500 expression
limit for GitHub Actions reusable workflows. reactor.yml went from 495 expressions
(working, Nov 28) to 524+ (broken) as features were added. The 7 identical level
jobs create a 7× multiplier on every new expression.

**Designed fix for #96** — extract level execution into inner reusable workflow
(`build-level.yml`). Reduces reactor.yml from 627 to ~317 expressions. Each level
call passes 10 inputs via `workflow_call` (the limit), with read-config outputs
packed into a JSON blob. Inner workflow unpacks in a resolve step.

Design review ran (Light) but timed out during verification.

## Commits on branch

| SHA | Description |
|-----|-------------|
| b18c5a3 | wip(design): single-repo mode design spec for #94 |
| e2ae2ed | fix: single-repo mode — L1 pipeline, artifact resilience, collection guard |
| 970428e | feat: display names for single-repo builds via --repo-name |
| 1fbffe5 | wip(design): reactor expression consolidation spec for #96 |

## What's next

**Implement #96** — 3 batches in `/Users/mdproctor/claude/public/overunity/plans/2026-12-05-reactor-expression-consolidation.md`:

1. **TDD foundation** — expression count test (red until refactor), actionlint test
2. **Create build-level.yml** — extract level template from level1 job
3. **Refactor reactor.yml** — replace 7 inline level jobs with workflow calls

Key files:
- Spec: `docs/specs/issue-096-reactor-startup-failure/2026-12-05-reactor-expression-consolidation-design.md`
- Plan: workspace `plans/2026-12-05-reactor-expression-consolidation.md`
- Decisions: workspace `specs/issue-096-reactor-startup-failure/decisions.md`

## Queue (next items)

| # | Title | Scale | Complexity |
|---|-------|-------|------------|
| 96 | reactor.yml startup_failure via workflow_call | M | High |
| 84 | Evaluate casehub pages-viz for dashboard charting | S | Med |
