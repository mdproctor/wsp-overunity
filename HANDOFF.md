# Session Orientation (2027-01-02)

## STOP — read before acting

The compile pipeline was GREEN at 41m before this session's air-gap work broke it. The root cause of the current failure is well-understood:

**drools-bom:pom:10.3.0-SNAPSHOT not found during pnpm install** — the BOM is in the build cache (from L1) but something in the restore chain isn't putting it in `~/.m2` correctly. This needs systematic debugging, not more patches.

## What to do next

1. **Don't delete any caches.** The caches have good data. Every deletion resets the warm cache.
2. **Trigger a compile run and read the FULL pnpm slice log.** Check: (a) did the build cache restore succeed? (b) is `org/drools/drools-bom/10.3.0-SNAPSHOT/` in `~/.m2` after restore? (c) does it have `maven-metadata-local.xml`?
3. **The air-gap scan, deterministic detection, and provider lifecycle hooks are all working correctly.** The issue is specifically: pnpm slice runners don't have drools-bom after cache restore.

## What's green

- L1 Maven compile: GREEN (22-27m)
- L2 augment-assemble: GREEN (7-10m)  
- L2 pnpm slices: FAIL (drools-bom not found during pnpm install)

## Repos

| Repo | Location |
|------|----------|
| mdproctor/overunity | /Users/mdproctor/claude/overunity |
| kie-overunity/kie-all | /Users/mdproctor/claude/kie/kie-all |
| Workspace | /Users/mdproctor/claude/public/overunity |
