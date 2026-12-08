# Design Finding: NoosProto & MekProto — CaseHub's Foundational Stacks

**Date:** 2026-12-08
**Origin:** Brainstorming for overunity #46 (GitHub org scanning)
**Branch:** issue-51-setup-wizard

## Context

While designing the overunity setup wizard's GitHub integration (#46),
we discovered the wizard needs casehub capabilities (MCP, connectors,
OAuth, avatar, playbooks) but not the full platform. This surfaced a
broader architectural question: what is the smallest casehub stack that
gives you a working LLM-powered tool?

The answer is two foundational stacks named from Greek:

- **NoosProto** (νόος + πρῶτος) — "first mind." The AI/agency stack.
- **MekProto** (μηχ- + πρῶτος) — "first machine." The mechanical/engine stack.

`casehub-noosproto` / `casehub-mekproto` — paired, scannable, and in
the same naming family as eidos (εἶδος) and qhorus (χορός).

## Finding: Independent Capability Layers

CaseHub is a flat capability layer where every module is independently
composable on top of platform:

```
platform (floor — auth, service connections)
  │
  ├── + mcp + connectors + avatar  → agent-ready (NoosProto)
  ├── + engine                     → rule-ready
  ├── + ledger                     → audit-ready
  ├── + work                       → case-ready
  ├── + qhorus                     → messaging-ready
  ├── + eidos                      → identity-ready
  │
  └── mix and match freely
```

No prescribed bundles. An agent that needs work tracking but not engine?
NoosProto + work. A mechanical system with LLM-assisted monitoring?
Engine + MCP. Each capability is independent.

### Starting Profiles (presets, not constraints)

**NoosProto:** platform + mcp + connectors + avatar + playbooks.
The floor for LLM-powered tools. First consumer: overunity wizard.

**MekProto:** platform + engine + ledger + work. The floor for
rule-driven process automation.

These are convenience presets in the project configurator, not
architectural boundaries. Named from Greek to match the casehub family
(eidos, qhorus): noos (νόος, mind) and mek (μηχ-, machine).

## Design Principle: Pay for What You Use

NoosProto is the floor. Everything else is opt-in:

| Add this module | You get |
|-----------------|---------|
| platform (floor) | Auth, service connections, routing |
| + mcp + connectors | MCP tools, GitHub/Slack/etc. integration |
| + avatar + playbooks | LLM-assisted UI, guided automation |
| + engine        | HTN planning, DAG execution, rules |
| + work          | Case management, progress tracking |
| + ledger        | Audit trail, compliance |
| + eidos         | Agent descriptors, capabilities, identity |
| + qhorus        | Multi-agent channels, deliberation protocols |

No module in the stack should transitively force you to pay for a
capability you haven't opted into.

## The Naming Family

| Name | Greek | Meaning | CaseHub role |
|------|-------|---------|--------------|
| **Eidos** | εἶδος | Form, idea | Identity and domain model |
| **Qhorus** | χορός (stylized) | Chorus, many voices | Messaging and channels |
| **NoosProto** | νόος + πρῶτος | First mind | AI/agency foundation |
| **MekProto** | μηχ- + πρῶτος | First machine | Mechanical/engine foundation |

## NoosProto Modules

Dependency graph analysis (completed) shows the base at ~70-80 JARs
(~30-40MB with Quarkus runtime, ~2-3MB casehub-specific code):

```
casehub-protagency
├── platform-authn               ← OAuth, service connections
├── platform-mcp                 ← MCP server, tool registration
├── connectors-github            ← GitHub API client
├── connectors-core              ← connector SPI + lifecycle
├── agency-agentic-yaml          ← playbook orchestration
├── agency-avatar-yaml           ← avatar rendering
├── agency-speech-api            ← avatar speech pipeline
├── mosaic-core                  ← avatar UI component
└── lightweight API jars as needed (pay-for-what-you-use)
```

No engine runtime, no work runtime, no ledger, no database.

## Key Finding: One Module Split Needed

`engine-api` is the only bloat vector. The plan types (`TaskNode`,
`DagPlan`, `DecompositionStrategy`) are pure records/interfaces, but
they share a module with `engine-schema` which drags in `jsonschema2pojo`
(a code generator pulling javaparser, gson, joda-time — ~30 extra JARs).

### The split: `engine-planning` + `platform-task-api`

`TaskDescriptor` ("Shared behavioral interface for any coordination
model's unit of work") belongs in platform — it's a generic task
contract used by both engine and agency.

```
              platform-task-api (~5 types)
              TaskDescriptor, ExecutorRef, TaskStatus, TaskSnapshot
              ↗              ↖
    engine-planning           engine-api (~535 types)
    (~45 types)               Cases, goals, workers, SPIs
    TaskNode, DagPlan,        depends on: platform-task-api,
    DecompositionStrategy       engine-planning
              ↑
    agency-core (opt-in, NOT in NoosProto base)
```

No circular deps, no reverse deps. Names describe capabilities:
`platform-task-api` is "what a task looks like,"
`engine-planning` is "how to plan and decompose tasks."

NoosProto does NOT need `engine-planning` — it's opt-in for
applications that want HTN decomposition.

### Naming principle: self-describing capabilities

Modules named by what they DO, not which layer they're in:

| Old name | Concern | Capability name |
|----------|---------|-----------------|
| Part of `engine-api` | Task planning, DAGs | `engine-planning` |
| Part of `engine-api` | Task descriptors | `platform-task-api` |
| Part of `engine-api` | Case model, rules | stays `engine-api` |

Agency already follows this pattern: `summarisation-api`, `speech-api`,
`avatar-yaml`, `agentic-yaml`. The principle extends to engine and
platform.

### `mcp-server-connectors` (324 deps) — excluded

Pulls ALL 15 connector SPIs to expose 130+ MCP tools. NoosProto only
needs project-github. Build a minimal MCP server that registers just
the tools needed.

## Project Configurator

A tool (running on NoosProto itself) that helps assemble casehub
projects: pick your starting profile, add capabilities, get a configured
project. The casehub equivalent of Spring Initializr, but
capability-driven.

## MekProto — The Mechanical Leaf

MekProto's floor is **worker**: the foundation primitive for automated
task execution (Worker, WorkerFunction, Capability, Exchange). 15 types.
Originally extracted from engine-api as a shareable foundation primitive.

Work (human task lifecycle) is orthogonal to worker (automated
execution). Both build on platform independently:

```
platform
├── worker              → machines execute tasks
├── work                → humans manage tasks
├── worker + work       → humans delegate to machines
├── + engine            → orchestrate with cases and plans
└── each independently useful
```

MekProto's leaf is small by design — it's the atom. Engine wraps it
with case-aware provisioning and dispatch. The wrapping IS engine.

## Open: Module/Repo Organisation

The architectural principles are established:
- Independent capability layers, pay for what you use
- Module boundaries provide dependency isolation regardless of repo
- engine-api needs internal decomposition (planning, task-api,
  worker-api as clean modules)
- Platform is already large — avoid growing it further

The specific repo/module organisation (merge worker back into engine?
extract planning as a module? where does task-api live?) is an
implementation decision for when someone sits down with the code.

## Next Steps

1. **engine-api decomposition** — draw module boundaries for planning,
   task-api, and worker within the engine reactor
2. **NoosProto BOM** — curated dependency list as a Maven BOM artifact
3. **MekProto BOM** — same, for the mechanical stack
4. **Minimal MCP server** — register only the tools NoosProto needs
5. **Conditional CDI activation** — guard engine/qhorus-dependent
   producers in `agency` module
6. **Overunity wizard on NoosProto** — first consumer, proves the stack
