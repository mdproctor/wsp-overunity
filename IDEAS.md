# Idea Log

Undecided possibilities — things worth remembering but not yet decided.
Promote to an ADR when ready to decide; discard when no longer relevant.

---

## 2026-12-29 — Runner DAG (levels as a specialization)

**Priority:** medium
**Status:** promoted

The fundamental model is a DAG of runners, not a DAG of levels. A "level" is a named group of runners that happen to share identical upstream dependencies and are all required together by downstream runners — a convenient shorthand for a common pattern, not a first-class primitive.

Currently overunity treats levels as the atomic unit of dependency. The generalization: each runner declares its own `depends-on` pointing to specific prior runners. A level then becomes a named alias for a set of runners that share the same dependency set — just a specialization of the runner DAG, not a constraint on it.

Practical consequence: a Maven test runner could depend only on `augment-assemble` and start 12 minutes before the pnpm slices finish, without abandoning the level concept for the cases where it's the right grouping.

**Context:** Emerged from KIE pipeline restructure (2026-12-29). Maven runner finished at 20m35s, pnpm bottleneck at 33m10s — raised the question of whether downstream work could start on specific runner completion. Generalizing levels to a runner DAG makes this natural while preserving levels as a valid grouping shorthand. casehub would also benefit as a consumer.

**Promoted to:** mdproctor/overunity#164
