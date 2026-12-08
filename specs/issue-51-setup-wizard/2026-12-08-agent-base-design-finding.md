# Design Finding: CaseHub Agent Base

**Date:** 2026-12-08
**Origin:** Brainstorming for overunity #46 (GitHub org scanning)
**Branch:** issue-51-setup-wizard

## Context

While designing the overunity setup wizard's GitHub integration (#46),
we discovered the wizard needs casehub capabilities (MCP, connectors,
OAuth, avatar, playbooks) but not the full platform. This surfaced a
broader architectural question: what is the smallest casehub stack that
gives you a working LLM-powered tool?

## Finding: Independent Capability Layers

CaseHub is not a diamond with two fixed bases — it is a flat capability
layer where every module is independently composable on top of platform:

```
platform (floor — auth, service connections)
  │
  ├── + mcp + connectors + avatar  → agent-ready
  ├── + engine                     → rule-ready
  ├── + ledger                     → audit-ready
  ├── + work                       → case-ready
  ├── + qhorus                     → messaging-ready
  ├── + eidos                      → identity-ready
  │
  └── mix and match freely
```

No prescribed bundles. An agent that needs work tracking but not engine?
Agent base + work. A mechanical system with LLM-assisted monitoring?
Engine + MCP. Each capability is independent.

### Common Starting Profiles (presets, not constraints)

**Agent profile:** platform + mcp + connectors + avatar + playbooks.
The floor for LLM-powered tools. First consumer: overunity wizard.

**Mechanical profile:** platform + engine + ledger + work. The floor
for rule-driven process automation.

These are convenience presets in the project configurator, not
architectural boundaries.

## Design Principle: Pay for What You Use

The agent base is the floor. Everything else is opt-in:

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

No module in the base should transitively force you to pay for a
capability you haven't opted into.

## Key Finding: No Maven Split Needed

Initial analysis suggested agency-core needed splitting because it
imports from engine-api, work-api, eidos-api, and qhorus-api. However:

1. **All imports are API jars** — pure interfaces and records with no
   runtime dependency. `DagPlan` is a record with `topologicalSort()`.
   `TaskNode` is a sealed interface. These are lightweight.

2. **agency-core is framework-neutral** — described as "zero CDI, zero
   Spring." Constructor-injected POJOs. You instantiate only the patterns
   you need.

3. **API jars are acceptable** — the user confirmed that lightweight API
   classes from engine, work, eidos are fine. The concern is runtime
   bloat, not interface jars.

4. **CDI wiring needs conditional activation** — the `agency` module's
   producers should guard against activating engine/qhorus-dependent
   patterns when running in agent-base mode.

## Proposed Agent Base Modules

Pending dependency graph analysis (in progress):

```
Agent Base
├── platform-mcp, platform-authn      ← MCP server, OAuth
├── connectors-github, connectors-core ← GitHub API client
├── agency-core                        ← all patterns, instantiate what you need
├── agentic-yaml                       ← playbook orchestration
├── avatar-yaml, speech-api            ← avatar rendering
├── mosaic-core                        ← avatar UI component
│
├── engine-api    ┐
├── work-api      │ lightweight API jars
├── eidos-api     │ (interfaces/records,
├── qhorus-api    ┘  no runtime)
│
└── NO engine, work, eidos, qhorus RUNTIME
```

## Project Configurator

A tool (potentially running on the agent base itself) that helps
assemble casehub projects: pick your base, add modules, get a configured
project with the right BOM. The casehub equivalent of Spring Initializr,
but capability-driven.

## Open Questions

1. What is the actual transitive dependency footprint of the agent base?
   (dependency graph analysis in progress)
2. Are there any modules in the chain that drag in heavy runtimes
   transitively? Those would need splitting.
3. What does the conditional CDI activation look like for agent-base
   mode? (`@IfBuildProfile`, optional injection, or separate wiring module?)
4. Where does the agent base BOM artifact live? (parent repo? new repo?)

## Next Steps

- Complete dependency graph analysis
- File issues: agent base BOM, conditional CDI activation, overunity
  wizard on agent base
- Design the project configurator concept
- Use overunity wizard as first agent base consumer
