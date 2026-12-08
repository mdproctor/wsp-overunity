# Setup Wizard — Core UI & Pipeline Builder Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-51-setup-wizard/2026-12-08-setup-wizard-core-ui-design.md`
**Focal issue:** #45 — Core UI and visual pipeline builder
**Issue group:** #45 (part of epic #51)

**Goal:** Build an overunity management console as a Lit web component
SPA with a visual pipeline builder using the casehub pages gravity grid.

**Architecture:** Lit web components on the pages ecosystem. Gravity-based
grid from `pages-component/renderer` for the pipeline builder. Auto-suggest
from POM/package.json dependency analysis. IndexedDB for state. The app
shell has three sidebar sections (Topologies, Infrastructure, Dashboards)
with the pipeline topology as the centerpiece view.

**Tech Stack:** Lit 3, TypeScript, Webpack, casehub pages packages
(`pages-step-wizard`, `pages-component`, `pages-diagram-palette`,
`pages-property-palette`, `pages-ui-tokens`, `pages-ui-components`),
js-yaml, idb (IndexedDB wrapper).

## Global Constraints

- Lit 3.x for all components (matches pages ecosystem)
- TypeScript strict mode
- All pages packages via `@casehubio/*` npm scope (GitHub Package Registry)
- Webpack build (using `pages-webpack-base` patterns)
- Dark theme with monospace font (matches existing dashboard/website)
- Design tokens from `pages-ui-tokens` for all colors/spacing
- No React — the gravity grid math is pure TS, no React Flow
- `overunity-pipeline.js` for live preview (existing web component, no changes)
- IndexedDB via `idb` library for workspace persistence
- `js-yaml` for YAML parse/generate (already used by dashboard)

---

## Batch 1: Data Model & YAML Generation

Pure TypeScript with no DOM dependencies. Fully testable with vitest.
After this batch: the data model types exist, YAML can be generated from
a topology, and existing YAML can be parsed back into the model.

### Task 1: Core data model types

**Files:**
- Create: `wizard/src/shared/types.ts`
- Test: `wizard/src/shared/types.test.ts`

**Interfaces:**
- Produces: `Workspace`, `Topology`, `Level`, `Stack`, `RepoEntry`,
  `LevelAppearance`, `SliceConfig`, `ManualSlice`, `PinnedSlice`,
  `BuildConfig`, `BackendRef`, `RepoOverride`, `InfraConfig`,
  `DashboardConfig`, `DataSource`, `Preferences`, `RuntimeMode`

- [ ] **Step 1: Write tests for type construction and validation**

```typescript
// wizard/src/shared/types.test.ts
import { describe, it, expect } from 'vitest';
import {
  createTopology, createLevel, createRepoEntry, createStack,
  addAppearance, type Topology, type RepoEntry
} from './types.js';

describe('types', () => {
  it('creates a topology with defaults', () => {
    const t = createTopology({ name: 'casehub-all', org: 'casehubio' });
    expect(t.id).toBeTruthy();
    expect(t.name).toBe('casehub-all');
    expect(t.org).toBe('casehubio');
    expect(t.repos).toEqual([]);
    expect(t.levels).toEqual([]);
  });

  it('creates a repo entry with single level appearance', () => {
    const r = createRepoEntry({ name: 'engine', provider: 'maven' });
    expect(r.appearances).toHaveLength(1);
    expect(r.appearances[0].levelId).toBe('');
  });

  it('adds an appearance for a splice', () => {
    const r = createRepoEntry({ name: 'qhorus', provider: 'maven' });
    const spliced = addAppearance(r, { levelId: 'L2', extraArgs: '-pl api -am' });
    expect(spliced.appearances).toHaveLength(2);
    expect(spliced.appearances[1].extraArgs).toBe('-pl api -am');
  });

  it('creates a stack with test slices', () => {
    const s = createStack({
      repos: ['engine'],
      testSlices: { mode: 'auto', count: 3 },
    });
    expect(s.testSlices?.mode).toBe('auto');
    expect(s.testSlices?.count).toBe(3);
  });

  it('creates a level with resume and timeout', () => {
    const l = createLevel({ id: 'L3', resume: true, timeout: 45 });
    expect(l.resume).toBe(true);
    expect(l.timeout).toBe(45);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/shared/types.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement types and factory functions**

```typescript
// wizard/src/shared/types.ts
import { v4 as uuid } from 'uuid';

export type RuntimeMode = 'electron' | 'browser' | 'download';

export interface LevelAppearance {
  levelId: string;
  buildFile?: string;
  extraArgs?: string;
  stackPosition?: number;
}

export interface RepoEntry {
  id: string;
  name: string;
  displayName?: string;
  provider: string;
  appearances: LevelAppearance[];
  manuallyPlaced?: boolean;
}

export interface ManualSlice {
  name: string;
  modules: string;
}

export interface PinnedSlice {
  slice: number;
  modules: string[];
}

export interface SliceConfig {
  mode: 'auto' | 'manual';
  count?: number;
  slices?: ManualSlice[];
  pin?: PinnedSlice[];
}

export interface Stack {
  repos: string[];
  testSlices?: SliceConfig;
}

export interface Level {
  id: string;
  stacks: Stack[];
  resume: boolean;
  timeout: number;
  names?: Record<string, string>;
  extraArgs?: Record<string, string>;
  buildFile?: Record<string, string>;
}

export interface RepoOverride {
  buildFile?: string;
  skipTests?: boolean;
  timeout?: number;
}

export interface BackendRef {
  type: 'dashboard' | 'publish' | 'events' | 'storage' | 'counter';
  infraId?: string;
  config: Record<string, string>;
}

export interface BuildConfig {
  provider: string;
  javaVersion?: string;
  nodeVersion?: string;
  baseModules: string[];
  artifactGroup: string;
  testTiming: 'skip' | 'per-level' | 'after-pipeline';
  flakyDetection: boolean;
  mavenMirror?: string;
  mavenProxy?: string;
  mirrorSeed?: string[];
  mirrorPrime?: string[];
  submoduleDepth: number;
  cachePath?: string;
  extraCachePath?: string;
  extraCacheKey?: string;
  extraWarmCommands?: string[];
}

export interface Topology {
  id: string;
  name: string;
  org: string;
  topologyId?: string;
  repos: RepoEntry[];
  levels: Level[];
  buildConfig: BuildConfig;
  backendRefs: BackendRef[];
  overrides: Record<string, RepoOverride>;
}

export interface InfraConfig {
  id: string;
  type: string;
  name: string;
  url?: string;
  status: 'configured' | 'deployed' | 'error';
}

export interface DataSource {
  id: string;
  url: string;
  org: string;
  label: string;
}

export interface DashboardConfig {
  id: string;
  name: string;
  sources: DataSource[];
}

export interface Preferences {
  sidebarWidth?: number;
  lastTopologyId?: string;
  theme?: string;
}

export interface Workspace {
  id: string;
  name: string;
  topologies: Topology[];
  infrastructure: InfraConfig[];
  dashboards: DashboardConfig[];
  preferences: Preferences;
}

// --- Factory functions ---

export function createTopology(opts: { name: string; org: string }): Topology {
  return {
    id: uuid(),
    name: opts.name,
    org: opts.org,
    repos: [],
    levels: [],
    buildConfig: {
      provider: 'maven',
      baseModules: [],
      artifactGroup: '',
      testTiming: 'skip',
      flakyDetection: false,
      submoduleDepth: 50,
    },
    backendRefs: [],
    overrides: {},
  };
}

export function createLevel(opts: { id: string; resume?: boolean; timeout?: number }): Level {
  return {
    id: opts.id,
    stacks: [],
    resume: opts.resume ?? false,
    timeout: opts.timeout ?? 30,
  };
}

export function createRepoEntry(opts: { name: string; provider: string }): RepoEntry {
  return {
    id: uuid(),
    name: opts.name,
    provider: opts.provider,
    appearances: [{ levelId: '' }],
  };
}

export function createStack(opts: { repos: string[]; testSlices?: SliceConfig }): Stack {
  return { repos: opts.repos, testSlices: opts.testSlices };
}

export function addAppearance(repo: RepoEntry, appearance: LevelAppearance): RepoEntry {
  return { ...repo, appearances: [...repo.appearances, appearance] };
}

export function createWorkspace(name: string): Workspace {
  return {
    id: uuid(),
    name,
    topologies: [],
    infrastructure: [],
    dashboards: [],
    preferences: {},
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/shared/types.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/shared/
git commit -m "feat(#45): add core data model types and factory functions Refs #45"
```

### Task 2: YAML generator — topology to pipeline.yaml + overunity.yaml

**Files:**
- Create: `wizard/src/shared/yaml-generator.ts`
- Test: `wizard/src/shared/yaml-generator.test.ts`

**Interfaces:**
- Consumes: `Topology`, `Level`, `Stack`, `RepoEntry`, `SliceConfig`,
  `BuildConfig`, `BackendRef` from `types.ts`
- Produces: `generatePipelineYaml(topology: Topology): string`,
  `generateOverunityYaml(topology: Topology): string`,
  `generateWorkflowYaml(topology: Topology): string`,
  `parsePipelineYaml(yaml: string): Level[]`,
  `parseOverunityYaml(yaml: string): { buildConfig: BuildConfig; backendRefs: BackendRef[] }`

- [ ] **Step 1: Write tests for YAML generation**

```typescript
// wizard/src/shared/yaml-generator.test.ts
import { describe, it, expect } from 'vitest';
import {
  generatePipelineYaml, generateOverunityYaml, generateWorkflowYaml,
  parsePipelineYaml, parseOverunityYaml,
} from './yaml-generator.js';
import { createTopology, createLevel, createRepoEntry } from './types.js';
import YAML from 'js-yaml';

describe('yaml-generator', () => {
  function buildSimpleTopology() {
    const t = createTopology({ name: 'test', org: 'myorg' });
    t.levels = [
      { id: 'L0', stacks: [{ repos: ['platform'] }], resume: false, timeout: 30 },
      { id: 'L1', stacks: [{ repos: ['api', 'worker'] }, { repos: ['ui'] }], resume: true, timeout: 35 },
    ];
    t.repos = [
      { id: '1', name: 'platform', provider: 'maven', appearances: [{ levelId: 'L0' }] },
      { id: '2', name: 'api', provider: 'maven', appearances: [{ levelId: 'L1' }] },
      { id: '3', name: 'worker', provider: 'maven', appearances: [{ levelId: 'L1' }] },
      { id: '4', name: 'ui', provider: 'maven', appearances: [{ levelId: 'L1' }] },
    ];
    return t;
  }

  it('generates valid pipeline.yaml', () => {
    const yaml = generatePipelineYaml(buildSimpleTopology());
    const parsed = YAML.load(yaml) as any;
    expect(parsed.levels).toHaveLength(2);
    expect(parsed.levels[0].id).toBe('L0');
    expect(parsed.levels[0].stacks).toEqual([['platform']]);
    expect(parsed.levels[1].stacks).toHaveLength(2);
    expect(parsed.levels[1].resume).toBe(true);
    expect(parsed.levels[1].timeout).toBe(35);
  });

  it('generates pipeline.yaml with test slices', () => {
    const t = buildSimpleTopology();
    t.levels[1].stacks[0] = {
      repos: ['engine'],
      testSlices: { mode: 'auto', count: 3 },
    };
    const yaml = generatePipelineYaml(t);
    const parsed = YAML.load(yaml) as any;
    const slicedStack = parsed.levels[1].stacks[0];
    expect(slicedStack.repos).toEqual(['engine']);
    expect(slicedStack.test_slices).toBe(3);
  });

  it('generates pipeline.yaml with splice (repo at multiple levels)', () => {
    const t = buildSimpleTopology();
    t.repos.push({
      id: '5', name: 'qhorus', provider: 'maven',
      appearances: [
        { levelId: 'L0', extraArgs: '-pl core' },
        { levelId: 'L1', extraArgs: '-pl api -am' },
      ],
    });
    t.levels[0].stacks.push({ repos: ['qhorus'] });
    t.levels[1].stacks.push({ repos: ['qhorus'] });
    t.levels[0].extraArgs = { qhorus: '-pl core' };
    t.levels[1].extraArgs = { qhorus: '-pl api -am' };
    const yaml = generatePipelineYaml(t);
    const parsed = YAML.load(yaml) as any;
    expect(parsed.levels[0].stacks).toContainEqual(['qhorus']);
    expect(parsed.levels[0]['extra-args'].qhorus).toBe('-pl core');
    expect(parsed.levels[1].stacks).toContainEqual(['qhorus']);
  });

  it('generates valid overunity.yaml', () => {
    const t = buildSimpleTopology();
    t.buildConfig.provider = 'maven';
    t.buildConfig.javaVersion = '22';
    t.buildConfig.baseModules = ['parent', 'platform'];
    t.buildConfig.artifactGroup = 'io/myorg';
    const yaml = generateOverunityYaml(t);
    const parsed = YAML.load(yaml) as any;
    expect(parsed.org).toBe('myorg');
    expect(parsed.build.provider).toBe('maven');
    expect(parsed.build['java-version']).toBe('22');
    expect(parsed.build['base-modules']).toEqual(['parent', 'platform']);
  });

  it('generates ci.yml workflow', () => {
    const t = buildSimpleTopology();
    const yaml = generateWorkflowYaml(t);
    expect(yaml).toContain('mdproctor/overunity/.github/workflows/reactor.yml@main');
    expect(yaml).toContain('config_path: overunity.yaml');
  });

  it('roundtrips pipeline.yaml parse → generate', () => {
    const t = buildSimpleTopology();
    const yaml1 = generatePipelineYaml(t);
    const levels = parsePipelineYaml(yaml1);
    t.levels = levels;
    const yaml2 = generatePipelineYaml(t);
    expect(YAML.load(yaml1)).toEqual(YAML.load(yaml2));
  });

  it('parses overunity.yaml into build config', () => {
    const t = buildSimpleTopology();
    t.buildConfig.provider = 'npm';
    t.buildConfig.nodeVersion = '22';
    const yaml = generateOverunityYaml(t);
    const { buildConfig } = parseOverunityYaml(yaml);
    expect(buildConfig.provider).toBe('npm');
    expect(buildConfig.nodeVersion).toBe('22');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/shared/yaml-generator.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement YAML generator**

```typescript
// wizard/src/shared/yaml-generator.ts
import YAML from 'js-yaml';
import type { Topology, Level, Stack, BuildConfig, BackendRef, SliceConfig } from './types.js';

function stackToYaml(stack: Stack): any {
  if (stack.testSlices) {
    const entry: any = { repos: stack.repos };
    if (stack.testSlices.mode === 'auto') {
      if (stack.testSlices.pin?.length) {
        entry.test_slices = { count: stack.testSlices.count, pin: stack.testSlices.pin };
      } else {
        entry.test_slices = stack.testSlices.count;
      }
    } else if (stack.testSlices.slices) {
      entry.test_slices = stack.testSlices.slices.map(s => ({
        name: s.name, modules: s.modules,
      }));
    }
    return entry;
  }
  return stack.repos;
}

function levelToYaml(level: Level): any {
  const obj: any = { id: level.id };
  const stacks = level.stacks.map(stackToYaml);
  obj.stacks = stacks;
  if (level.resume) obj.resume = true;
  if (level.timeout !== 30) obj.timeout = level.timeout;
  if (level.names && Object.keys(level.names).length > 0) obj.names = level.names;
  if (level.extraArgs && Object.keys(level.extraArgs).length > 0) obj['extra-args'] = level.extraArgs;
  if (level.buildFile && Object.keys(level.buildFile).length > 0) obj['build-file'] = level.buildFile;
  return obj;
}

export function generatePipelineYaml(topology: Topology): string {
  const doc = { levels: topology.levels.map(levelToYaml) };
  return YAML.dump(doc, { lineWidth: -1, quotingType: '"', forceQuotes: false });
}

export function generateOverunityYaml(topology: Topology): string {
  const bc = topology.buildConfig;
  const doc: any = { org: topology.org };
  if (topology.topologyId) doc['topology-id'] = topology.topologyId;

  const build: any = { provider: bc.provider };
  if (bc.javaVersion) build['java-version'] = bc.javaVersion;
  if (bc.nodeVersion) build['node-version'] = bc.nodeVersion;
  if (bc.baseModules.length > 0) build['base-modules'] = bc.baseModules;
  if (bc.artifactGroup) build['artifact-group'] = bc.artifactGroup;
  if (bc.testTiming !== 'skip') build['test-timing'] = bc.testTiming;
  if (bc.flakyDetection) build['flaky-detection'] = true;
  if (bc.submoduleDepth !== 50) build['submodule-depth'] = bc.submoduleDepth;
  if (bc.mavenMirror) build['maven-mirror'] = bc.mavenMirror;
  if (bc.mavenProxy) build['maven-proxy'] = bc.mavenProxy;
  if (bc.mirrorSeed?.length) build['mirror-seed'] = bc.mirrorSeed;
  if (bc.mirrorPrime?.length) build['mirror-prime'] = bc.mirrorPrime;
  if (bc.cachePath) build['cache-path'] = bc.cachePath;
  if (bc.extraCachePath) build['extra-cache-path'] = bc.extraCachePath;
  if (bc.extraCacheKey) build['extra-cache-key'] = bc.extraCacheKey;
  if (bc.extraWarmCommands?.length) build['extra-warm-commands'] = bc.extraWarmCommands;
  doc.build = build;

  doc.pipeline = 'pipeline.yaml';

  for (const ref of topology.backendRefs) {
    const section: any = {};
    if (ref.type === 'dashboard') {
      section.backend = ref.config.backend || 'none';
      if (ref.config.url) section.url = ref.config.url;
      if (ref.config.tokenSecret) section['token-secret'] = ref.config.tokenSecret;
    } else if (ref.type === 'publish') {
      section.target = ref.config.target || 'none';
      if (ref.config.repo) section.repo = ref.config.repo;
      if (ref.config.url) section.url = ref.config.url;
    } else if (ref.type === 'events') {
      section.backend = ref.config.backend || 'none';
    } else if (ref.type === 'storage') {
      section.backend = ref.config.backend || 'none';
      if (ref.config.url) section.url = ref.config.url;
    } else if (ref.type === 'counter') {
      section.backend = ref.config.backend || 'none';
      if (ref.config.url) section.url = ref.config.url;
    }
    doc[ref.type] = section;
  }

  if (Object.keys(topology.overrides).length > 0) doc.overrides = topology.overrides;

  return YAML.dump(doc, { lineWidth: -1, quotingType: '"', forceQuotes: false });
}

export function generateWorkflowYaml(topology: Topology): string {
  return `name: CI
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write
  packages: read
  actions: write
  pull-requests: write
  checks: write

jobs:
  build:
    uses: mdproctor/overunity/.github/workflows/reactor.yml@main
    with:
      config_path: overunity.yaml
    secrets:
      DASHBOARD_TOKEN: \${{ secrets.CI_DASHBOARD_TOKEN }}
      GH_PAT: \${{ secrets.GH_PAT }}
`;
}

function parseStackYaml(raw: any): Stack {
  if (Array.isArray(raw)) {
    return { repos: raw };
  }
  const stack: Stack = { repos: raw.repos || [] };
  if (raw.test_slices != null) {
    if (typeof raw.test_slices === 'number') {
      stack.testSlices = { mode: 'auto', count: raw.test_slices };
    } else if (Array.isArray(raw.test_slices)) {
      stack.testSlices = {
        mode: 'manual',
        slices: raw.test_slices.map((s: any) => ({ name: s.name, modules: s.modules })),
      };
    } else if (raw.test_slices.count != null) {
      stack.testSlices = {
        mode: 'auto',
        count: raw.test_slices.count,
        pin: raw.test_slices.pin,
      };
    }
  }
  return stack;
}

export function parsePipelineYaml(yaml: string): Level[] {
  const doc = YAML.load(yaml) as any;
  if (!doc?.levels) return [];
  return doc.levels.map((raw: any) => ({
    id: raw.id,
    stacks: (raw.stacks || []).map(parseStackYaml),
    resume: raw.resume ?? false,
    timeout: raw.timeout ?? 30,
    names: raw.names,
    extraArgs: raw['extra-args'],
    buildFile: raw['build-file'],
  }));
}

export function parseOverunityYaml(yaml: string): {
  buildConfig: BuildConfig;
  backendRefs: BackendRef[];
  org: string;
  topologyId?: string;
} {
  const doc = YAML.load(yaml) as any;
  const b = doc.build || {};
  const buildConfig: BuildConfig = {
    provider: b.provider || 'maven',
    javaVersion: b['java-version'],
    nodeVersion: b['node-version'],
    baseModules: b['base-modules'] || [],
    artifactGroup: b['artifact-group'] || '',
    testTiming: b['test-timing'] || 'skip',
    flakyDetection: b['flaky-detection'] || false,
    submoduleDepth: b['submodule-depth'] ?? 50,
    mavenMirror: b['maven-mirror'],
    mavenProxy: b['maven-proxy'],
    mirrorSeed: b['mirror-seed'],
    mirrorPrime: b['mirror-prime'],
    cachePath: b['cache-path'],
    extraCachePath: b['extra-cache-path'],
    extraCacheKey: b['extra-cache-key'],
    extraWarmCommands: b['extra-warm-commands'],
  };
  const backendRefs: BackendRef[] = [];
  for (const type of ['dashboard', 'publish', 'events', 'storage', 'counter'] as const) {
    if (doc[type]) {
      backendRefs.push({ type, config: doc[type] });
    }
  }
  return {
    buildConfig,
    backendRefs,
    org: doc.org || '',
    topologyId: doc['topology-id'],
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/shared/yaml-generator.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/shared/yaml-generator.*
git commit -m "feat(#45): add YAML generator with pipeline/overunity/workflow roundtrip Refs #45"
```

### Task 3: IndexedDB workspace persistence

**Files:**
- Create: `wizard/src/shared/state.ts`
- Test: `wizard/src/shared/state.test.ts`

**Interfaces:**
- Consumes: `Workspace`, `Topology`, `createWorkspace` from `types.ts`
- Produces: `WorkspaceStore` class with `load(): Promise<Workspace>`,
  `save(ws: Workspace): Promise<void>`,
  `addTopology(t: Topology): Promise<void>`,
  `removeTopology(id: string): Promise<void>`,
  `exportJson(): Promise<string>`,
  `importJson(json: string): Promise<Workspace>`

- [ ] **Step 1: Write tests for workspace persistence**

```typescript
// wizard/src/shared/state.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { WorkspaceStore } from './state.js';
import { createTopology, createWorkspace } from './types.js';
import 'fake-indexeddb/auto';

describe('WorkspaceStore', () => {
  let store: WorkspaceStore;

  beforeEach(() => {
    store = new WorkspaceStore('test-db');
  });

  it('creates a default workspace on first load', async () => {
    const ws = await store.load();
    expect(ws.name).toBe('Default');
    expect(ws.topologies).toEqual([]);
  });

  it('saves and loads a workspace', async () => {
    const ws = createWorkspace('My Workspace');
    ws.topologies.push(createTopology({ name: 'test', org: 'myorg' }));
    await store.save(ws);
    const loaded = await store.load();
    expect(loaded.name).toBe('My Workspace');
    expect(loaded.topologies).toHaveLength(1);
    expect(loaded.topologies[0].name).toBe('test');
  });

  it('adds a topology', async () => {
    await store.load();
    const t = createTopology({ name: 'new', org: 'org' });
    await store.addTopology(t);
    const ws = await store.load();
    expect(ws.topologies).toHaveLength(1);
  });

  it('removes a topology', async () => {
    await store.load();
    const t = createTopology({ name: 'removeme', org: 'org' });
    await store.addTopology(t);
    await store.removeTopology(t.id);
    const ws = await store.load();
    expect(ws.topologies).toHaveLength(0);
  });

  it('exports and imports JSON', async () => {
    const ws = createWorkspace('Export Test');
    ws.topologies.push(createTopology({ name: 'exported', org: 'myorg' }));
    await store.save(ws);
    const json = await store.exportJson();
    const parsed = JSON.parse(json);
    expect(parsed.name).toBe('Export Test');

    const imported = await store.importJson(json);
    expect(imported.topologies[0].name).toBe('exported');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/shared/state.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement WorkspaceStore**

```typescript
// wizard/src/shared/state.ts
import { openDB, type IDBPDatabase } from 'idb';
import type { Workspace, Topology } from './types.js';
import { createWorkspace } from './types.js';

const STORE_NAME = 'workspace';
const DB_VERSION = 1;
const DEFAULT_KEY = 'current';

export class WorkspaceStore {
  private dbName: string;
  private dbPromise: Promise<IDBPDatabase> | null = null;

  constructor(dbName = 'overunity-console') {
    this.dbName = dbName;
  }

  private getDb(): Promise<IDBPDatabase> {
    if (!this.dbPromise) {
      this.dbPromise = openDB(this.dbName, DB_VERSION, {
        upgrade(db) {
          if (!db.objectStoreNames.contains(STORE_NAME)) {
            db.createObjectStore(STORE_NAME);
          }
        },
      });
    }
    return this.dbPromise;
  }

  async load(): Promise<Workspace> {
    const db = await this.getDb();
    const ws = await db.get(STORE_NAME, DEFAULT_KEY);
    if (ws) return ws as Workspace;
    const defaultWs = createWorkspace('Default');
    await db.put(STORE_NAME, defaultWs, DEFAULT_KEY);
    return defaultWs;
  }

  async save(ws: Workspace): Promise<void> {
    const db = await this.getDb();
    await db.put(STORE_NAME, ws, DEFAULT_KEY);
  }

  async addTopology(t: Topology): Promise<void> {
    const ws = await this.load();
    ws.topologies.push(t);
    await this.save(ws);
  }

  async removeTopology(id: string): Promise<void> {
    const ws = await this.load();
    ws.topologies = ws.topologies.filter(t => t.id !== id);
    await this.save(ws);
  }

  async exportJson(): Promise<string> {
    const ws = await this.load();
    return JSON.stringify(ws, null, 2);
  }

  async importJson(json: string): Promise<Workspace> {
    const ws = JSON.parse(json) as Workspace;
    await this.save(ws);
    return ws;
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/shared/state.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/shared/state.*
git commit -m "feat(#45): add IndexedDB workspace persistence Refs #45"
```

---

## Batch 2: Project Scaffold & App Shell

After this batch: the wizard app builds with webpack, renders the app
shell with sidebar navigation and hash routing. Infrastructure and
dashboard sections are stubs.

### Task 4: Webpack project scaffold

**Files:**
- Create: `wizard/package.json`
- Create: `wizard/tsconfig.json`
- Create: `wizard/webpack.config.js`
- Create: `wizard/src/index.html`
- Create: `wizard/src/main.ts`

**Interfaces:**
- Produces: working webpack dev server at `localhost:8080`

- [ ] **Step 1: Create package.json with dependencies**

```json
{
  "name": "@overunity/wizard",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "webpack serve --mode development",
    "build": "webpack --mode production",
    "test": "vitest run",
    "test:watch": "vitest",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@casehubio/pages-component": "workspace:*",
    "@casehubio/pages-data": "workspace:*",
    "@casehubio/pages-diagram-palette": "workspace:*",
    "@casehubio/pages-primitives": "workspace:*",
    "@casehubio/pages-property-palette": "workspace:*",
    "@casehubio/pages-step-wizard": "workspace:*",
    "@casehubio/pages-ui-components": "workspace:*",
    "@casehubio/pages-ui-tokens": "workspace:*",
    "idb": "^8.0.0",
    "js-yaml": "^4.1.0",
    "lit": "^3.3.3",
    "uuid": "^11.0.0"
  },
  "devDependencies": {
    "fake-indexeddb": "^6.0.0",
    "html-webpack-plugin": "^5.6.0",
    "ts-loader": "^9.5.0",
    "typescript": "~5.8.0",
    "vitest": "^3.2.1",
    "webpack": "^5.97.0",
    "webpack-cli": "^6.0.0",
    "webpack-dev-server": "^5.2.0",
    "@types/js-yaml": "^4.0.9",
    "@types/uuid": "^10.0.0"
  }
}
```

- [ ] **Step 2: Create tsconfig.json**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "strict": true,
    "esModuleInterop": true,
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"]
}
```

- [ ] **Step 3: Create webpack.config.js**

```javascript
import HtmlWebpackPlugin from 'html-webpack-plugin';
import path from 'path';
import { fileURLToPath } from 'url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));

export default {
  entry: './src/main.ts',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
    clean: true,
  },
  resolve: {
    extensions: ['.ts', '.js'],
  },
  module: {
    rules: [
      { test: /\.ts$/, use: 'ts-loader', exclude: /node_modules/ },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({ template: './src/index.html' }),
  ],
  devServer: {
    port: 8080,
    hot: true,
  },
};
```

- [ ] **Step 4: Create index.html and main.ts entry point**

```html
<!-- wizard/src/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Overunity Console</title>
<style>
  :root {
    --bg: #0d1117; --surface: #161b22; --surface2: #1c2128;
    --border: #30363d; --text: #e6edf3; --muted: #7d8590;
    --green: #22c55e; --yellow: #f59e0b; --red: #ef4444; --blue: #3b82f6;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: var(--bg); color: var(--text);
    font-family: 'SF Mono','Cascadia Code','Fira Code',monospace;
    font-size: 13px; height: 100vh; overflow: hidden;
  }
</style>
</head>
<body>
<overunity-console></overunity-console>
</body>
</html>
```

```typescript
// wizard/src/main.ts
import './app-shell.js';
```

- [ ] **Step 5: Run npm install and verify build**

Run: `cd wizard && npm install && npm run build`
Expected: build succeeds (with empty app-shell, created in next task)

- [ ] **Step 6: Commit**

```bash
git add wizard/package.json wizard/tsconfig.json wizard/webpack.config.js wizard/src/index.html wizard/src/main.ts
git commit -m "feat(#45): scaffold wizard project with webpack + Lit + pages deps Refs #45"
```

### Task 5: App shell with sidebar and routing

**Files:**
- Create: `wizard/src/app-shell.ts`
- Create: `wizard/src/sidebar/sidebar-nav.ts`
- Create: `wizard/src/sidebar/topology-list.ts`
- Test: `wizard/src/app-shell.test.ts`

**Interfaces:**
- Consumes: `WorkspaceStore` from `state.ts`, `Workspace`, `Topology` from `types.ts`
- Produces: `<overunity-console>` root element, `<sidebar-nav>` with
  three sections, hash-based routing

- [ ] **Step 1: Write tests for app shell routing and sidebar**

```typescript
// wizard/src/app-shell.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { parseRoute, type Route } from './app-shell.js';

describe('routing', () => {
  it('parses topology route', () => {
    const r = parseRoute('#/topology/abc123');
    expect(r).toEqual({ view: 'topology', id: 'abc123' });
  });

  it('parses topology review route', () => {
    const r = parseRoute('#/topology/abc123/review');
    expect(r).toEqual({ view: 'topology-review', id: 'abc123' });
  });

  it('parses topology config route', () => {
    const r = parseRoute('#/topology/abc123/config');
    expect(r).toEqual({ view: 'topology-config', id: 'abc123' });
  });

  it('parses wizard route', () => {
    const r = parseRoute('#/wizard');
    expect(r).toEqual({ view: 'wizard' });
  });

  it('defaults to home for empty hash', () => {
    const r = parseRoute('');
    expect(r).toEqual({ view: 'home' });
  });

  it('defaults to home for unknown route', () => {
    const r = parseRoute('#/unknown/path');
    expect(r).toEqual({ view: 'home' });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/app-shell.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement routing logic**

```typescript
// wizard/src/app-shell.ts (routing + shell)
import { LitElement, html, css } from 'lit';
import { customElement, state } from 'lit/decorators.js';
import { WorkspaceStore } from './shared/state.js';
import type { Workspace, Topology } from './shared/types.js';
import './sidebar/sidebar-nav.js';

export interface Route {
  view: 'home' | 'topology' | 'topology-review' | 'topology-config' | 'wizard' | 'infra' | 'dashboard';
  id?: string;
}

export function parseRoute(hash: string): Route {
  const path = hash.replace(/^#\/?/, '');
  if (!path) return { view: 'home' };

  const parts = path.split('/');
  if (parts[0] === 'wizard') return { view: 'wizard' };
  if (parts[0] === 'topology' && parts[1]) {
    if (parts[2] === 'review') return { view: 'topology-review', id: parts[1] };
    if (parts[2] === 'config') return { view: 'topology-config', id: parts[1] };
    return { view: 'topology', id: parts[1] };
  }
  if (parts[0] === 'infra' && parts[1]) return { view: 'infra', id: parts[1] };
  if (parts[0] === 'dashboard' && parts[1]) return { view: 'dashboard', id: parts[1] };
  return { view: 'home' };
}

@customElement('overunity-console')
export class OverunityConsole extends LitElement {
  @state() private route: Route = { view: 'home' };
  @state() private workspace: Workspace | null = null;
  private store = new WorkspaceStore();

  static override styles = css`
    :host { display: flex; height: 100vh; width: 100vw; }
    .sidebar { width: 240px; min-width: 240px; border-right: 1px solid var(--border);
      background: var(--surface); overflow-y: auto; }
    .main { flex: 1; overflow-y: auto; padding: 20px; }
    .placeholder { color: var(--muted); text-align: center; margin-top: 40vh;
      font-size: 14px; }
  `;

  override connectedCallback() {
    super.connectedCallback();
    this.route = parseRoute(location.hash);
    window.addEventListener('hashchange', () => {
      this.route = parseRoute(location.hash);
    });
    this.loadWorkspace();
  }

  private async loadWorkspace() {
    this.workspace = await this.store.load();
    if (this.workspace.topologies.length === 0 && this.route.view === 'home') {
      location.hash = '#/wizard';
    }
  }

  private handleTopologySelect(e: CustomEvent<{ id: string }>) {
    location.hash = `#/topology/${e.detail.id}`;
  }

  override render() {
    return html`
      <div class="sidebar">
        <sidebar-nav
          .topologies=${this.workspace?.topologies ?? []}
          .activeId=${this.route.id ?? ''}
          @topology-select=${this.handleTopologySelect}
        ></sidebar-nav>
      </div>
      <div class="main">
        ${this.renderContent()}
      </div>
    `;
  }

  private renderContent() {
    switch (this.route.view) {
      case 'wizard':
        return html`<div class="placeholder">Setup Wizard (Batch 7)</div>`;
      case 'topology':
        return html`<div class="placeholder">Pipeline Builder for ${this.route.id} (Batch 3)</div>`;
      case 'topology-review':
        return html`<div class="placeholder">Review for ${this.route.id} (Batch 7)</div>`;
      case 'topology-config':
        return html`<div class="placeholder">Config for ${this.route.id} (Batch 7)</div>`;
      case 'infra':
        return html`<div class="placeholder">Infrastructure (future issue)</div>`;
      case 'dashboard':
        return html`<div class="placeholder">Dashboard Config (future issue)</div>`;
      default:
        return html`<div class="placeholder">Select a topology or create a new one</div>`;
    }
  }
}
```

- [ ] **Step 4: Implement sidebar-nav and topology-list**

```typescript
// wizard/src/sidebar/sidebar-nav.ts
import { LitElement, html, css, nothing } from 'lit';
import { customElement, property } from 'lit/decorators.js';
import type { Topology } from '../shared/types.js';

@customElement('sidebar-nav')
export class SidebarNav extends LitElement {
  @property({ attribute: false }) topologies: Topology[] = [];
  @property() activeId = '';

  static override styles = css`
    :host { display: block; padding: 12px; }
    .section { margin-bottom: 16px; }
    .section-title { font-size: 9px; font-weight: 700; text-transform: uppercase;
      letter-spacing: 1px; color: var(--muted); margin-bottom: 8px; padding: 0 8px; }
    .item { padding: 6px 8px; border-radius: 4px; cursor: pointer; font-size: 12px;
      display: flex; align-items: center; gap: 6px; }
    .item:hover { background: var(--surface2, #1c2128); }
    .item.active { background: var(--blue); color: white; }
    .item .count { font-size: 9px; color: var(--muted); margin-left: auto; }
    .add-btn { padding: 6px 8px; border-radius: 4px; cursor: pointer; font-size: 11px;
      color: var(--blue); border: 1px dashed var(--border); text-align: center;
      margin-top: 4px; }
    .add-btn:hover { background: rgba(59,130,246,0.1); }
    .stub { padding: 6px 8px; font-size: 11px; color: var(--muted); font-style: italic; }
    .logo { font-size: 14px; font-weight: 700; padding: 8px; margin-bottom: 12px;
      border-bottom: 1px solid var(--border); }
  `;

  private selectTopology(id: string) {
    this.dispatchEvent(new CustomEvent('topology-select', { detail: { id }, bubbles: true, composed: true }));
  }

  private addTopology() {
    location.hash = '#/wizard';
  }

  override render() {
    return html`
      <div class="logo">⚡ overunity</div>

      <div class="section">
        <div class="section-title">Topologies</div>
        ${this.topologies.map(t => html`
          <div class="item ${t.id === this.activeId ? 'active' : ''}"
               @click=${() => this.selectTopology(t.id)}>
            ${t.name}
            <span class="count">${t.repos.length} repos</span>
          </div>
        `)}
        <div class="add-btn" @click=${this.addTopology}>+ Add topology</div>
      </div>

      <div class="section">
        <div class="section-title">Infrastructure</div>
        <div class="stub">Coming soon</div>
      </div>

      <div class="section">
        <div class="section-title">Dashboards</div>
        <div class="stub">Coming soon</div>
      </div>
    `;
  }
}
```

- [ ] **Step 5: Run tests and verify build**

Run: `cd wizard && npx vitest run src/app-shell.test.ts && npm run build`
Expected: tests PASS, build succeeds

- [ ] **Step 6: Commit**

```bash
git add wizard/src/app-shell.* wizard/src/sidebar/
git commit -m "feat(#45): add app shell with sidebar navigation and hash routing Refs #45"
```

---

## Batch 3: Pipeline Grid Core

After this batch: the pipeline builder renders a grid of repo cells
organized by level, with dividers between levels. Cells can be dragged
between levels. The grid uses the pages gravity compaction math adapted
for level-aware compaction.

### Task 6: Level-aware grid compaction

**Files:**
- Create: `wizard/src/topology/pipeline-grid-model.ts`
- Test: `wizard/src/topology/pipeline-grid-model.test.ts`

**Interfaces:**
- Consumes: `IdRect`, `Rect`, `overlaps`, `compact` from
  `@casehubio/pages-component` (`src/renderer/grid-compaction.ts`)
- Produces: `LevelDivider`, `PipelineGridModel` class with
  `addRepo(name: string, levelId: string): void`,
  `moveRepo(repoId: string, targetLevelId: string): void`,
  `addLevel(): LevelDivider`,
  `removeLevel(levelId: string): void`,
  `getCells(): IdRect[]`,
  `getDividers(): LevelDivider[]`,
  `toLevels(): Level[]`

- [ ] **Step 1: Write tests for level-aware grid model**

```typescript
// wizard/src/topology/pipeline-grid-model.test.ts
import { describe, it, expect } from 'vitest';
import { PipelineGridModel } from './pipeline-grid-model.js';

describe('PipelineGridModel', () => {
  it('starts with no levels or cells', () => {
    const model = new PipelineGridModel();
    expect(model.getCells()).toEqual([]);
    expect(model.getDividers()).toEqual([]);
  });

  it('adds a level with divider', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    expect(model.getDividers()).toHaveLength(2);
    expect(model.getDividers()[0].levelId).toBe('L0');
    expect(model.getDividers()[1].levelId).toBe('L1');
  });

  it('adds repos to a level', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addRepo('platform', 'L0');
    const cells = model.getCells();
    expect(cells).toHaveLength(1);
    expect(cells[0].id).toBe('platform');
  });

  it('places repos in parallel columns within a level', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addRepo('api', 'L0');
    model.addRepo('worker', 'L0');
    model.addRepo('ui', 'L0');
    const cells = model.getCells();
    expect(cells).toHaveLength(3);
    const xs = cells.map(c => c.x);
    expect(new Set(xs).size).toBe(3);
  });

  it('moves a repo between levels', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    model.addRepo('platform', 'L0');
    model.addRepo('engine', 'L0');
    model.moveRepo('engine', 'L1');
    const l0Cells = model.getCellsForLevel('L0');
    const l1Cells = model.getCellsForLevel('L1');
    expect(l0Cells).toHaveLength(1);
    expect(l1Cells).toHaveLength(1);
    expect(l1Cells[0].id).toBe('engine');
  });

  it('converts to Level[] data model', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    model.addRepo('platform', 'L0');
    model.addRepo('api', 'L1');
    model.addRepo('worker', 'L1');
    const levels = model.toLevels();
    expect(levels).toHaveLength(2);
    expect(levels[0].id).toBe('L0');
    expect(levels[0].stacks[0].repos).toEqual(['platform']);
    expect(levels[1].stacks).toHaveLength(2);
  });

  it('removes a level and reassigns repos', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    model.addRepo('platform', 'L0');
    model.addRepo('engine', 'L1');
    model.removeLevel('L1');
    expect(model.getDividers()).toHaveLength(1);
    expect(model.getCells()).toHaveLength(1);
  });

  it('compacts cells within level after removal', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addRepo('a', 'L0');
    model.addRepo('b', 'L0');
    model.addRepo('c', 'L0');
    model.removeRepo('b');
    const cells = model.getCellsForLevel('L0');
    expect(cells).toHaveLength(2);
    const xs = cells.map(c => c.x).sort();
    expect(xs).toEqual([0, 1]);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/topology/pipeline-grid-model.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement PipelineGridModel**

```typescript
// wizard/src/topology/pipeline-grid-model.ts
import type { IdRect } from '@casehubio/pages-component';
import type { Level, Stack } from '../shared/types.js';

export interface LevelDivider {
  levelId: string;
  y: number;
  resume: boolean;
  timeout: number;
}

interface CellEntry {
  id: string;
  repoName: string;
  levelId: string;
  x: number;
}

export class PipelineGridModel {
  private dividers: LevelDivider[] = [];
  private cells: CellEntry[] = [];

  addLevel(id?: string): LevelDivider {
    const levelId = id ?? `L${this.dividers.length}`;
    const y = this.dividers.length;
    const divider: LevelDivider = { levelId, y, resume: false, timeout: 30 };
    this.dividers.push(divider);
    return divider;
  }

  removeLevel(levelId: string): void {
    this.cells = this.cells.filter(c => c.levelId !== levelId);
    this.dividers = this.dividers.filter(d => d.levelId !== levelId);
    this.reindexDividers();
  }

  addRepo(name: string, levelId: string): void {
    const existing = this.cells.filter(c => c.levelId === levelId);
    const x = existing.length;
    this.cells.push({ id: name, repoName: name, levelId, x });
  }

  removeRepo(id: string): void {
    const cell = this.cells.find(c => c.id === id);
    if (!cell) return;
    const levelId = cell.levelId;
    this.cells = this.cells.filter(c => c.id !== id);
    this.compactLevel(levelId);
  }

  moveRepo(repoId: string, targetLevelId: string): void {
    const cell = this.cells.find(c => c.id === repoId);
    if (!cell) return;
    const srcLevel = cell.levelId;
    const targetCells = this.cells.filter(c => c.levelId === targetLevelId);
    cell.levelId = targetLevelId;
    cell.x = targetCells.length;
    this.compactLevel(srcLevel);
  }

  getCells(): IdRect[] {
    return this.cells.map(c => {
      const divider = this.dividers.find(d => d.levelId === c.levelId);
      return { id: c.id, x: c.x, y: divider?.y ?? 0, w: 1, h: 1 };
    });
  }

  getCellsForLevel(levelId: string): IdRect[] {
    return this.getCells().filter(c => {
      const cell = this.cells.find(ce => ce.id === c.id);
      return cell?.levelId === levelId;
    });
  }

  getDividers(): LevelDivider[] {
    return [...this.dividers];
  }

  toLevels(): Level[] {
    return this.dividers.map(d => {
      const levelCells = this.cells
        .filter(c => c.levelId === d.levelId)
        .sort((a, b) => a.x - b.x);
      const stacks: Stack[] = levelCells.map(c => ({ repos: [c.repoName] }));
      return {
        id: d.levelId,
        stacks,
        resume: d.resume,
        timeout: d.timeout,
      };
    });
  }

  private compactLevel(levelId: string): void {
    const levelCells = this.cells
      .filter(c => c.levelId === levelId)
      .sort((a, b) => a.x - b.x);
    levelCells.forEach((c, i) => { c.x = i; });
  }

  private reindexDividers(): void {
    this.dividers.forEach((d, i) => { d.y = i; });
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/topology/pipeline-grid-model.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/topology/pipeline-grid-model.*
git commit -m "feat(#45): add level-aware pipeline grid model with compaction Refs #45"
```

### Task 7: Pipeline builder Lit component

**Files:**
- Create: `wizard/src/topology/topology-builder.ts`
- Create: `wizard/src/topology/pipeline-grid.ts`
- Create: `wizard/src/topology/repo-palette.ts`
- Create: `wizard/src/topology/level-divider.ts`

**Interfaces:**
- Consumes: `PipelineGridModel` from `pipeline-grid-model.ts`,
  `Topology`, `RepoEntry` from `types.ts`
- Produces: `<topology-builder>` element with `topology` property,
  `<pipeline-grid>` element rendering cells and dividers,
  `<repo-palette>` element emitting `repo-add` events

- [ ] **Step 1: Implement pipeline-grid component (renders cells and dividers)**

```typescript
// wizard/src/topology/pipeline-grid.ts
import { LitElement, html, css } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import type { PipelineGridModel, LevelDivider } from './pipeline-grid-model.js';
import type { IdRect } from '@casehubio/pages-component';

@customElement('pipeline-grid')
export class PipelineGrid extends LitElement {
  @property({ attribute: false }) model!: PipelineGridModel;
  @state() private dragTarget: string | null = null;

  static override styles = css`
    :host { display: block; }
    .level-group { margin-bottom: 4px; }
    .level-header { display: flex; align-items: center; gap: 8px; padding: 4px 0;
      border-bottom: 1px solid var(--border); margin-bottom: 4px; }
    .level-id { font-size: 9px; font-weight: 700; color: var(--muted);
      text-transform: uppercase; min-width: 24px; }
    .level-cells { display: flex; gap: 4px; flex-wrap: wrap; min-height: 36px;
      padding: 4px; border-radius: 4px; transition: background 0.15s; }
    .level-cells.drag-over { background: rgba(59,130,246,0.1); }
    .cell { padding: 6px 10px; background: var(--surface2, #1c2128);
      border: 1px solid var(--border); border-radius: 4px; font-size: 11px;
      cursor: grab; user-select: none; white-space: nowrap; }
    .cell:hover { border-color: var(--blue); }
    .cell.dragging { opacity: 0.4; }
    .cell .slice-badge { font-size: 8px; color: var(--yellow); margin-left: 4px; }
    .cell.ghost { border-style: dashed; opacity: 0.7; }
    .add-level { font-size: 10px; color: var(--blue); cursor: pointer;
      padding: 4px 8px; border: 1px dashed var(--border); border-radius: 4px;
      text-align: center; margin-top: 8px; }
    .add-level:hover { background: rgba(59,130,246,0.1); }
  `;

  private handleDragStart(e: DragEvent, cellId: string) {
    e.dataTransfer?.setData('text/plain', cellId);
    this.dragTarget = cellId;
  }

  private handleDragOver(e: DragEvent) {
    e.preventDefault();
  }

  private handleDragEnter(e: DragEvent, levelId: string) {
    e.preventDefault();
    const target = (e.currentTarget as HTMLElement);
    target.classList.add('drag-over');
  }

  private handleDragLeave(e: DragEvent) {
    (e.currentTarget as HTMLElement).classList.remove('drag-over');
  }

  private handleDrop(e: DragEvent, levelId: string) {
    e.preventDefault();
    (e.currentTarget as HTMLElement).classList.remove('drag-over');
    const repoId = e.dataTransfer?.getData('text/plain');
    if (repoId) {
      this.model.moveRepo(repoId, levelId);
      this.dragTarget = null;
      this.requestUpdate();
      this.dispatchEvent(new CustomEvent('grid-changed', { bubbles: true, composed: true }));
    }
  }

  private handleDragEnd() {
    this.dragTarget = null;
  }

  private addLevel() {
    this.model.addLevel();
    this.requestUpdate();
    this.dispatchEvent(new CustomEvent('grid-changed', { bubbles: true, composed: true }));
  }

  private selectCell(cellId: string) {
    this.dispatchEvent(new CustomEvent('cell-select', {
      detail: { id: cellId }, bubbles: true, composed: true,
    }));
  }

  override render() {
    const dividers = this.model.getDividers();
    return html`
      ${dividers.map(d => this.renderLevel(d))}
      <div class="add-level" @click=${this.addLevel}>+ Add Level</div>
    `;
  }

  private renderLevel(divider: LevelDivider) {
    const cells = this.model.getCellsForLevel(divider.levelId);
    return html`
      <div class="level-group">
        <div class="level-header">
          <span class="level-id">${divider.levelId}</span>
        </div>
        <div class="level-cells"
          @dragover=${this.handleDragOver}
          @dragenter=${(e: DragEvent) => this.handleDragEnter(e, divider.levelId)}
          @dragleave=${this.handleDragLeave}
          @drop=${(e: DragEvent) => this.handleDrop(e, divider.levelId)}>
          ${cells.map(c => html`
            <div class="cell ${c.id === this.dragTarget ? 'dragging' : ''}"
              draggable="true"
              @dragstart=${(e: DragEvent) => this.handleDragStart(e, c.id)}
              @dragend=${this.handleDragEnd}
              @click=${() => this.selectCell(c.id)}>
              ${c.id}
            </div>
          `)}
        </div>
      </div>
    `;
  }
}
```

- [ ] **Step 2: Implement repo-palette component**

```typescript
// wizard/src/topology/repo-palette.ts
import { LitElement, html, css } from 'lit';
import { customElement, property } from 'lit/decorators.js';
import type { RepoEntry } from '../shared/types.js';

@customElement('repo-palette')
export class RepoPalette extends LitElement {
  @property({ attribute: false }) repos: RepoEntry[] = [];
  @property({ attribute: false }) placedRepoNames: Set<string> = new Set();

  static override styles = css`
    :host { display: block; padding: 8px; }
    .title { font-size: 9px; font-weight: 700; text-transform: uppercase;
      letter-spacing: 1px; color: var(--muted); margin-bottom: 8px; }
    .group { margin-bottom: 12px; }
    .group-name { font-size: 10px; font-weight: 600; color: var(--muted);
      margin-bottom: 4px; padding: 2px 0; }
    .repo { padding: 4px 8px; border-radius: 4px; font-size: 11px; cursor: pointer;
      margin-bottom: 2px; }
    .repo:hover { background: var(--surface2, #1c2128); }
    .repo.placed { color: var(--muted); text-decoration: line-through; cursor: default; }
  `;

  private addRepo(repo: RepoEntry) {
    if (this.placedRepoNames.has(repo.name)) return;
    this.dispatchEvent(new CustomEvent('repo-add', {
      detail: { repo }, bubbles: true, composed: true,
    }));
  }

  override render() {
    const groups = new Map<string, RepoEntry[]>();
    for (const r of this.repos) {
      const key = r.provider;
      if (!groups.has(key)) groups.set(key, []);
      groups.get(key)!.push(r);
    }

    return html`
      <div class="title">Repos</div>
      ${[...groups.entries()].map(([provider, repos]) => html`
        <div class="group">
          <div class="group-name">${provider}</div>
          ${repos.map(r => html`
            <div class="repo ${this.placedRepoNames.has(r.name) ? 'placed' : ''}"
              @click=${() => this.addRepo(r)}>
              ${r.name}
            </div>
          `)}
        </div>
      `)}
    `;
  }
}
```

- [ ] **Step 3: Implement topology-builder container**

```typescript
// wizard/src/topology/topology-builder.ts
import { LitElement, html, css } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import { PipelineGridModel } from './pipeline-grid-model.js';
import type { Topology, RepoEntry } from '../shared/types.js';
import { generatePipelineYaml } from '../shared/yaml-generator.js';
import './pipeline-grid.js';
import './repo-palette.js';

@customElement('topology-builder')
export class TopologyBuilder extends LitElement {
  @property({ attribute: false }) topology!: Topology;
  @state() private model = new PipelineGridModel();
  @state() private selectedCellId: string | null = null;
  @state() private previewYaml = '';

  static override styles = css`
    :host { display: flex; height: 100%; gap: 12px; }
    .palette { width: 180px; min-width: 180px; border-right: 1px solid var(--border);
      overflow-y: auto; }
    .builder { flex: 1; display: flex; flex-direction: column; gap: 12px;
      overflow-y: auto; }
    .grid-area { flex: 1; }
    .preview { background: var(--surface); border: 1px solid var(--border);
      border-radius: 8px; padding: 12px; max-height: 200px; overflow-y: auto; }
    .preview-title { font-size: 9px; font-weight: 700; text-transform: uppercase;
      color: var(--muted); margin-bottom: 8px; }
    .preview pre { font-size: 10px; color: var(--text); white-space: pre-wrap; }
    .props { width: 220px; min-width: 220px; border-left: 1px solid var(--border);
      padding: 12px; overflow-y: auto; }
    .props-title { font-size: 9px; font-weight: 700; text-transform: uppercase;
      color: var(--muted); margin-bottom: 8px; }
    .props-empty { font-size: 11px; color: var(--muted); font-style: italic; }
  `;

  override willUpdate(changed: Map<string, unknown>) {
    if (changed.has('topology') && this.topology) {
      this.initFromTopology();
    }
  }

  private initFromTopology() {
    this.model = new PipelineGridModel();
    for (const level of this.topology.levels) {
      this.model.addLevel(level.id);
      for (const stack of level.stacks) {
        for (const repo of stack.repos) {
          this.model.addRepo(repo, level.id);
        }
      }
    }
    this.updatePreview();
  }

  private handleRepoAdd(e: CustomEvent<{ repo: RepoEntry }>) {
    const dividers = this.model.getDividers();
    const targetLevel = dividers.length > 0 ? dividers[dividers.length - 1].levelId : undefined;
    if (!targetLevel) {
      this.model.addLevel('L0');
    }
    this.model.addRepo(e.detail.repo.name, targetLevel ?? 'L0');
    this.requestUpdate();
    this.updatePreview();
  }

  private handleGridChanged() {
    this.requestUpdate();
    this.updatePreview();
  }

  private handleCellSelect(e: CustomEvent<{ id: string }>) {
    this.selectedCellId = e.detail.id;
  }

  private updatePreview() {
    const levels = this.model.toLevels();
    const previewTopology = { ...this.topology, levels };
    this.previewYaml = generatePipelineYaml(previewTopology);
  }

  private getPlacedRepoNames(): Set<string> {
    return new Set(this.model.getCells().map(c => c.id));
  }

  override render() {
    return html`
      <div class="palette">
        <repo-palette
          .repos=${this.topology?.repos ?? []}
          .placedRepoNames=${this.getPlacedRepoNames()}
          @repo-add=${this.handleRepoAdd}
        ></repo-palette>
      </div>
      <div class="builder">
        <div class="grid-area">
          <pipeline-grid
            .model=${this.model}
            @grid-changed=${this.handleGridChanged}
            @cell-select=${this.handleCellSelect}
          ></pipeline-grid>
        </div>
        <div class="preview">
          <div class="preview-title">Pipeline Preview</div>
          <pre>${this.previewYaml}</pre>
        </div>
      </div>
      <div class="props">
        <div class="props-title">Properties</div>
        ${this.selectedCellId
          ? html`<div>Selected: ${this.selectedCellId}</div>`
          : html`<div class="props-empty">Select a repo</div>`}
      </div>
    `;
  }
}
```

- [ ] **Step 4: Wire topology-builder into app-shell routing**

Update `app-shell.ts` to import `topology-builder.ts` and render it
for the `topology` route, passing the selected topology from workspace.

- [ ] **Step 5: Run dev server and verify visually**

Run: `cd wizard && npm run dev`
Verify: app loads, sidebar shows, adding a topology navigates to builder,
repos can be dragged between levels, preview YAML updates.

- [ ] **Step 6: Commit**

```bash
git add wizard/src/topology/
git commit -m "feat(#45): add pipeline builder with grid, palette, and live preview Refs #45"
```

---

## Batch 4: Auto-Suggest Engine

After this batch: given a set of repos with POM/package.json
dependencies, the system automatically assigns repos to pipeline levels
via topological sort and bin-packing. Pure TypeScript, fully testable.

### Task 8: Dependency parser and topological sort

**Files:**
- Create: `wizard/src/topology/auto-suggest.ts`
- Test: `wizard/src/topology/auto-suggest.test.ts`

**Interfaces:**
- Consumes: `RepoEntry` from `types.ts`
- Produces:
  `parseMavenDeps(pomXml: string, repoName: string): DepEdge[]`,
  `parseNpmDeps(packageJson: string, repoName: string): DepEdge[]`,
  `buildDepGraph(repos: RepoEntry[], edges: DepEdge[]): DepGraph`,
  `assignLevels(graph: DepGraph): Map<string, string>`,
  `autoSuggest(repos: RepoEntry[], depEdges: DepEdge[]): Level[]`

- [ ] **Step 1: Write tests for dependency parsing and level assignment**

```typescript
// wizard/src/topology/auto-suggest.test.ts
import { describe, it, expect } from 'vitest';
import {
  buildDepGraph, assignLevels, autoSuggest,
  parseMavenDeps, parseNpmDeps, type DepEdge
} from './auto-suggest.js';
import { createRepoEntry } from '../shared/types.js';

describe('auto-suggest', () => {
  it('assigns independent repos to L0', () => {
    const repos = [
      createRepoEntry({ name: 'a', provider: 'maven' }),
      createRepoEntry({ name: 'b', provider: 'maven' }),
    ];
    const levels = autoSuggest(repos, []);
    expect(levels).toHaveLength(1);
    expect(levels[0].id).toBe('L0');
    expect(levels[0].stacks).toHaveLength(2);
  });

  it('assigns linear chain to sequential levels', () => {
    const repos = ['a', 'b', 'c'].map(n => createRepoEntry({ name: n, provider: 'maven' }));
    const edges: DepEdge[] = [
      { from: 'b', to: 'a' },
      { from: 'c', to: 'b' },
    ];
    const levels = autoSuggest(repos, edges);
    expect(levels).toHaveLength(3);
    expect(levels[0].stacks[0].repos).toEqual(['a']);
    expect(levels[1].stacks[0].repos).toEqual(['b']);
    expect(levels[2].stacks[0].repos).toEqual(['c']);
  });

  it('handles diamond dependencies', () => {
    const repos = ['a', 'b', 'c', 'd'].map(n => createRepoEntry({ name: n, provider: 'maven' }));
    const edges: DepEdge[] = [
      { from: 'b', to: 'a' },
      { from: 'c', to: 'a' },
      { from: 'd', to: 'b' },
      { from: 'd', to: 'c' },
    ];
    const levels = autoSuggest(repos, edges);
    expect(levels).toHaveLength(3);
    expect(levels[0].stacks[0].repos).toEqual(['a']);
    expect(levels[1].stacks).toHaveLength(2);
    expect(levels[2].stacks[0].repos).toEqual(['d']);
  });

  it('detects circular dependencies', () => {
    const repos = ['a', 'b'].map(n => createRepoEntry({ name: n, provider: 'maven' }));
    const edges: DepEdge[] = [
      { from: 'a', to: 'b' },
      { from: 'b', to: 'a' },
    ];
    expect(() => autoSuggest(repos, edges)).toThrow(/circular/i);
  });

  it('parses Maven POM dependencies', () => {
    const pom = `<project>
      <artifactId>engine</artifactId>
      <groupId>io.casehub</groupId>
      <dependencies>
        <dependency>
          <groupId>io.casehub</groupId>
          <artifactId>platform</artifactId>
        </dependency>
        <dependency>
          <groupId>org.apache</groupId>
          <artifactId>commons-lang3</artifactId>
        </dependency>
      </dependencies>
    </project>`;
    const known = new Set(['platform', 'engine', 'work']);
    const edges = parseMavenDeps(pom, 'engine', known);
    expect(edges).toHaveLength(1);
    expect(edges[0]).toEqual({ from: 'engine', to: 'platform' });
  });

  it('parses npm package.json dependencies', () => {
    const pkg = JSON.stringify({
      name: '@myorg/app',
      dependencies: { '@myorg/core': '^1.0.0', 'lodash': '^4.0.0' },
    });
    const known = new Set(['core', 'app', 'shared']);
    const edges = parseNpmDeps(pkg, 'app', known);
    expect(edges).toHaveLength(1);
    expect(edges[0]).toEqual({ from: 'app', to: 'core' });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/topology/auto-suggest.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement auto-suggest engine**

```typescript
// wizard/src/topology/auto-suggest.ts
import type { RepoEntry, Level, Stack } from '../shared/types.js';

export interface DepEdge {
  from: string;
  to: string;
}

export interface DepGraph {
  nodes: string[];
  edges: DepEdge[];
  adjacency: Map<string, string[]>;
  reverseAdj: Map<string, string[]>;
}

export function buildDepGraph(repos: RepoEntry[], edges: DepEdge[]): DepGraph {
  const nodes = repos.map(r => r.name);
  const nodeSet = new Set(nodes);
  const filtered = edges.filter(e => nodeSet.has(e.from) && nodeSet.has(e.to));
  const adjacency = new Map<string, string[]>();
  const reverseAdj = new Map<string, string[]>();
  for (const n of nodes) {
    adjacency.set(n, []);
    reverseAdj.set(n, []);
  }
  for (const e of filtered) {
    adjacency.get(e.from)!.push(e.to);
    reverseAdj.get(e.to)!.push(e.from);
  }
  return { nodes, edges: filtered, adjacency, reverseAdj };
}

export function assignLevels(graph: DepGraph): Map<string, number> {
  const inDegree = new Map<string, number>();
  for (const n of graph.nodes) inDegree.set(n, 0);
  for (const e of graph.edges) {
    inDegree.set(e.from, (inDegree.get(e.from) ?? 0) + 1);
  }

  const queue: string[] = [];
  const levels = new Map<string, number>();
  for (const [n, d] of inDegree) {
    if (d === 0) {
      queue.push(n);
      levels.set(n, 0);
    }
  }

  let processed = 0;
  while (queue.length > 0) {
    const node = queue.shift()!;
    processed++;
    const nodeLevel = levels.get(node)!;
    for (const dependent of graph.reverseAdj.get(node) ?? []) {
      const newLevel = nodeLevel + 1;
      levels.set(dependent, Math.max(levels.get(dependent) ?? 0, newLevel));
      inDegree.set(dependent, (inDegree.get(dependent) ?? 0) - 1);
      if (inDegree.get(dependent) === 0) queue.push(dependent);
    }
  }

  if (processed < graph.nodes.length) {
    throw new Error('Circular dependency detected in repo graph');
  }
  return levels;
}

export function autoSuggest(repos: RepoEntry[], depEdges: DepEdge[]): Level[] {
  const graph = buildDepGraph(repos, depEdges);
  const levelMap = assignLevels(graph);

  const maxLevel = Math.max(0, ...levelMap.values());
  const levels: Level[] = [];
  for (let i = 0; i <= maxLevel; i++) {
    const reposAtLevel = graph.nodes.filter(n => levelMap.get(n) === i);
    const stacks: Stack[] = reposAtLevel.map(r => ({ repos: [r] }));
    levels.push({ id: `L${i}`, stacks, resume: i > 0, timeout: 30 });
  }
  return levels;
}

export function parseMavenDeps(pomXml: string, repoName: string, knownRepos: Set<string>): DepEdge[] {
  const edges: DepEdge[] = [];
  const depRegex = /<dependency>\s*<groupId>([^<]+)<\/groupId>\s*<artifactId>([^<]+)<\/artifactId>/g;
  let match;
  while ((match = depRegex.exec(pomXml)) !== null) {
    const artifactId = match[2];
    if (knownRepos.has(artifactId) && artifactId !== repoName) {
      edges.push({ from: repoName, to: artifactId });
    }
  }
  const parentRegex = /<parent>\s*<groupId>([^<]+)<\/groupId>\s*<artifactId>([^<]+)<\/artifactId>/;
  const parentMatch = parentRegex.exec(pomXml);
  if (parentMatch) {
    const parentArtifact = parentMatch[2];
    if (knownRepos.has(parentArtifact) && parentArtifact !== repoName) {
      edges.push({ from: repoName, to: parentArtifact });
    }
  }
  return edges;
}

export function parseNpmDeps(packageJson: string, repoName: string, knownRepos: Set<string>): DepEdge[] {
  const edges: DepEdge[] = [];
  const pkg = JSON.parse(packageJson);
  const allDeps = { ...(pkg.dependencies ?? {}), ...(pkg.devDependencies ?? {}) };
  for (const depName of Object.keys(allDeps)) {
    const shortName = depName.replace(/^@[^/]+\//, '');
    if (knownRepos.has(shortName) && shortName !== repoName) {
      edges.push({ from: repoName, to: shortName });
    }
  }
  return edges;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/topology/auto-suggest.test.ts`
Expected: PASS

- [ ] **Step 5: Wire auto-suggest into topology-builder**

Add an "Auto-assign levels" button to `topology-builder.ts` that calls
`autoSuggest()` with the current repos and dependency edges, then
rebuilds the grid model from the resulting levels.

- [ ] **Step 6: Commit**

```bash
git add wizard/src/topology/auto-suggest.* wizard/src/topology/topology-builder.ts
git commit -m "feat(#45): add auto-suggest engine — dependency analysis to level assignment Refs #45"
```

---

## Batch 5: Slices & Splices

After this batch: repos can be configured with test slices (auto or
manual), and repos can be spliced (ghost-cloned) across multiple levels.

### Task 9: Test slices and ghost clones

**Files:**
- Modify: `wizard/src/topology/pipeline-grid-model.ts`
- Modify: `wizard/src/topology/pipeline-grid.ts`
- Create: `wizard/src/topology/slice-indicator.ts`
- Create: `wizard/src/topology/ghost-clone.ts`
- Test: `wizard/src/topology/slices-splices.test.ts`

**Interfaces:**
- Consumes: `PipelineGridModel`, `SliceConfig` from `types.ts`
- Produces:
  `PipelineGridModel.setSliceConfig(repoId: string, config: SliceConfig): void`,
  `PipelineGridModel.addSplice(repoId: string, targetLevelId: string): void`,
  `PipelineGridModel.removeSplice(repoId: string, levelId: string): void`,
  `PipelineGridModel.getGhostClones(): GhostClone[]`

- [ ] **Step 1: Write tests for slices and splices**

```typescript
// wizard/src/topology/slices-splices.test.ts
import { describe, it, expect } from 'vitest';
import { PipelineGridModel } from './pipeline-grid-model.js';

describe('slices', () => {
  it('configures auto test slices on a repo', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addRepo('engine', 'L0');
    model.setSliceConfig('engine', { mode: 'auto', count: 3 });
    const levels = model.toLevels();
    const stack = levels[0].stacks.find(s => s.repos.includes('engine'));
    expect(stack?.testSlices?.mode).toBe('auto');
    expect(stack?.testSlices?.count).toBe(3);
  });

  it('configures manual test slices', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addRepo('work', 'L0');
    model.setSliceConfig('work', {
      mode: 'manual',
      slices: [
        { name: 'work-a', modules: 'api,core' },
        { name: 'work-b', modules: 'progress-api,progress-core' },
      ],
    });
    const levels = model.toLevels();
    const stack = levels[0].stacks.find(s => s.repos.includes('work'));
    expect(stack?.testSlices?.slices).toHaveLength(2);
  });

  it('removes slice config', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addRepo('engine', 'L0');
    model.setSliceConfig('engine', { mode: 'auto', count: 3 });
    model.setSliceConfig('engine', undefined);
    const levels = model.toLevels();
    const stack = levels[0].stacks.find(s => s.repos.includes('engine'));
    expect(stack?.testSlices).toBeUndefined();
  });
});

describe('splices (ghost clones)', () => {
  it('creates a ghost clone at another level', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    model.addRepo('qhorus', 'L0');
    model.addSplice('qhorus', 'L1');
    const clones = model.getGhostClones();
    expect(clones).toHaveLength(1);
    expect(clones[0].sourceId).toBe('qhorus');
    expect(clones[0].levelId).toBe('L1');
  });

  it('ghost clone appears in toLevels output', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    model.addRepo('qhorus', 'L0');
    model.addSplice('qhorus', 'L1');
    const levels = model.toLevels();
    expect(levels[0].stacks.some(s => s.repos.includes('qhorus'))).toBe(true);
    expect(levels[1].stacks.some(s => s.repos.includes('qhorus'))).toBe(true);
  });

  it('removes a ghost clone', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    model.addRepo('qhorus', 'L0');
    model.addSplice('qhorus', 'L1');
    model.removeSplice('qhorus', 'L1');
    expect(model.getGhostClones()).toHaveLength(0);
    const levels = model.toLevels();
    expect(levels[1].stacks.some(s => s.repos.includes('qhorus'))).toBe(false);
  });

  it('removing primary cell removes all ghost clones', () => {
    const model = new PipelineGridModel();
    model.addLevel('L0');
    model.addLevel('L1');
    model.addLevel('L2');
    model.addRepo('qhorus', 'L0');
    model.addSplice('qhorus', 'L1');
    model.addSplice('qhorus', 'L2');
    model.removeRepo('qhorus');
    expect(model.getGhostClones()).toHaveLength(0);
    expect(model.getCells()).toHaveLength(0);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/topology/slices-splices.test.ts`
Expected: FAIL — missing methods

- [ ] **Step 3: Add slice and splice methods to PipelineGridModel**

Extend `PipelineGridModel` with:
- `sliceConfigs: Map<string, SliceConfig>` for per-repo slice config
- `ghostClones: GhostClone[]` array for splices
- `setSliceConfig()`, `addSplice()`, `removeSplice()`, `getGhostClones()`
- Update `toLevels()` to include slice config and ghost clone entries
- Update `removeRepo()` to also remove ghost clones for that repo

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/topology/slices-splices.test.ts`
Expected: PASS

- [ ] **Step 5: Add visual indicators to pipeline-grid**

Update `pipeline-grid.ts`:
- Cells with slices show a badge (e.g., "3sl")
- Ghost clones render with dashed border and reduced opacity
- Ghost clones share the same accent color as their source

- [ ] **Step 6: Commit**

```bash
git add wizard/src/topology/
git commit -m "feat(#45): add test slices and ghost clone splices to pipeline builder Refs #45"
```

---

## Batch 6: Review Screen & Wizard Flow

After this batch: the review screen shows generated YAML with diff view,
and the first-run wizard guides through setup. The app is feature-complete
for #45.

### Task 10: Review screen with YAML display and diff

**Files:**
- Create: `wizard/src/topology/topology-review.ts`

**Interfaces:**
- Consumes: `Topology` from `types.ts`,
  `generatePipelineYaml`, `generateOverunityYaml`, `generateWorkflowYaml`
  from `yaml-generator.ts`
- Produces: `<topology-review>` element with `topology` property

- [ ] **Step 1: Implement review screen**

```typescript
// wizard/src/topology/topology-review.ts
import { LitElement, html, css } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import type { Topology } from '../shared/types.js';
import {
  generatePipelineYaml, generateOverunityYaml, generateWorkflowYaml,
} from '../shared/yaml-generator.js';

@customElement('topology-review')
export class TopologyReview extends LitElement {
  @property({ attribute: false }) topology!: Topology;
  @state() private activeTab: 'pipeline' | 'overunity' | 'workflow' = 'pipeline';

  static override styles = css`
    :host { display: block; padding: 12px; }
    .tabs { display: flex; gap: 2px; margin-bottom: 12px; }
    .tab { padding: 6px 12px; font-size: 11px; cursor: pointer;
      border-radius: 4px 4px 0 0; background: var(--surface);
      border: 1px solid var(--border); border-bottom: none; color: var(--muted); }
    .tab.active { background: var(--surface2, #1c2128); color: var(--text);
      font-weight: 600; }
    .content { background: var(--surface2, #1c2128); border: 1px solid var(--border);
      border-radius: 0 8px 8px 8px; padding: 16px; }
    pre { font-size: 11px; line-height: 1.5; overflow-x: auto; white-space: pre-wrap; }
    .actions { display: flex; gap: 8px; margin-top: 12px; }
    .btn { padding: 6px 12px; border-radius: 4px; font-size: 11px; cursor: pointer;
      border: 1px solid var(--border); background: var(--surface); color: var(--text); }
    .btn:hover { background: var(--surface2, #1c2128); }
    .btn.primary { background: var(--blue); border-color: var(--blue); color: white; }
  `;

  private getYaml(): string {
    switch (this.activeTab) {
      case 'pipeline': return generatePipelineYaml(this.topology);
      case 'overunity': return generateOverunityYaml(this.topology);
      case 'workflow': return generateWorkflowYaml(this.topology);
    }
  }

  private getFilename(): string {
    switch (this.activeTab) {
      case 'pipeline': return 'pipeline.yaml';
      case 'overunity': return 'overunity.yaml';
      case 'workflow': return '.github/workflows/ci.yml';
    }
  }

  private async copyToClipboard() {
    await navigator.clipboard.writeText(this.getYaml());
  }

  private download() {
    const blob = new Blob([this.getYaml()], { type: 'text/yaml' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = this.getFilename().replace(/\//g, '-');
    a.click();
    URL.revokeObjectURL(url);
  }

  private downloadAll() {
    const files = [
      { name: 'pipeline.yaml', content: generatePipelineYaml(this.topology) },
      { name: 'overunity.yaml', content: generateOverunityYaml(this.topology) },
      { name: 'ci.yml', content: generateWorkflowYaml(this.topology) },
    ];
    for (const f of files) {
      const blob = new Blob([f.content], { type: 'text/yaml' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = f.name;
      a.click();
      URL.revokeObjectURL(url);
    }
  }

  override render() {
    return html`
      <div class="tabs">
        ${(['pipeline', 'overunity', 'workflow'] as const).map(tab => html`
          <div class="tab ${this.activeTab === tab ? 'active' : ''}"
            @click=${() => { this.activeTab = tab; }}>
            ${this.getFilename.call({ activeTab: tab } as any)}
          </div>
        `)}
      </div>
      <div class="content">
        <pre>${this.getYaml()}</pre>
      </div>
      <div class="actions">
        <div class="btn" @click=${this.copyToClipboard}>Copy</div>
        <div class="btn" @click=${this.download}>Download</div>
        <div class="btn primary" @click=${this.downloadAll}>Download All</div>
      </div>
    `;
  }
}
```

- [ ] **Step 2: Wire into app-shell routing**

Update `app-shell.ts` to render `<topology-review>` for the
`topology-review` route.

- [ ] **Step 3: Commit**

```bash
git add wizard/src/topology/topology-review.ts wizard/src/app-shell.ts
git commit -m "feat(#45): add review screen with tabbed YAML display and download Refs #45"
```

### Task 11: First-run setup wizard

**Files:**
- Create: `wizard/src/wizard/setup-wizard.ts`
- Create: `wizard/src/wizard/wizard-steps.ts`
- Create: `wizard/src/shared/capability-detect.ts`

**Interfaces:**
- Consumes: `WorkspaceStore` from `state.ts`,
  `createTopology`, `createRepoEntry` from `types.ts`,
  `autoSuggest` from `auto-suggest.ts`
- Produces: `<setup-wizard>` element that emits `wizard-complete`
  with the created `Topology`

- [ ] **Step 1: Implement capability detection**

```typescript
// wizard/src/shared/capability-detect.ts
import type { RuntimeMode } from './types.js';

export function detectRuntime(): RuntimeMode {
  if (typeof process !== 'undefined' && (process as any).versions?.electron) {
    return 'electron';
  }
  if (typeof window !== 'undefined' && 'showDirectoryPicker' in window) {
    return 'browser';
  }
  return 'download';
}
```

- [ ] **Step 2: Implement wizard step definitions**

```typescript
// wizard/src/wizard/wizard-steps.ts
import type { WizardStep } from '@casehubio/pages-step-wizard';

export const WIZARD_STEPS: WizardStep[] = [
  { id: 'connect', label: 'Connect', status: 'current' },
  { id: 'repos', label: 'Repos', status: 'upcoming' },
  { id: 'topology', label: 'Topology', status: 'upcoming' },
  { id: 'config', label: 'Configure', status: 'upcoming' },
  { id: 'review', label: 'Review', status: 'upcoming' },
  { id: 'apply', label: 'Apply', status: 'upcoming' },
];

export function advanceStep(steps: WizardStep[], currentId: string): WizardStep[] {
  const idx = steps.findIndex(s => s.id === currentId);
  return steps.map((s, i) => ({
    ...s,
    status: i < idx + 1 ? 'done' : i === idx + 1 ? 'current' : 'upcoming',
  }));
}
```

- [ ] **Step 3: Implement setup-wizard component**

```typescript
// wizard/src/wizard/setup-wizard.ts
import { LitElement, html, css } from 'lit';
import { customElement, state } from 'lit/decorators.js';
import type { WizardStep } from '@casehubio/pages-step-wizard';
import '@casehubio/pages-step-wizard';
import { WIZARD_STEPS, advanceStep } from './wizard-steps.js';
import { createTopology, createRepoEntry, type Topology, type RepoEntry } from '../shared/types.js';
import { autoSuggest, type DepEdge } from '../topology/auto-suggest.js';
import { detectRuntime } from '../shared/capability-detect.js';
import '../topology/topology-builder.js';
import '../topology/topology-review.js';

@customElement('setup-wizard')
export class SetupWizard extends LitElement {
  @state() private steps: WizardStep[] = [...WIZARD_STEPS];
  @state() private currentStep = 'connect';
  @state() private topology: Topology = createTopology({ name: '', org: '' });
  @state() private orgName = '';
  @state() private repoInput = '';
  @state() private repos: RepoEntry[] = [];

  static override styles = css`
    :host { display: block; max-width: 900px; margin: 0 auto; padding: 20px; }
    .step-content { margin-top: 20px; }
    .form-group { margin-bottom: 12px; }
    .form-group label { display: block; font-size: 10px; font-weight: 600;
      text-transform: uppercase; color: var(--muted); margin-bottom: 4px; }
    .form-group input, .form-group textarea { width: 100%; padding: 8px;
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 4px; color: var(--text); font-family: inherit;
      font-size: 12px; }
    .form-group textarea { height: 100px; resize: vertical; }
    .nav-buttons { display: flex; justify-content: space-between; margin-top: 20px; }
    .btn { padding: 8px 16px; border-radius: 4px; font-size: 12px; cursor: pointer;
      border: 1px solid var(--border); background: var(--surface); color: var(--text); }
    .btn:hover { background: var(--surface2, #1c2128); }
    .btn.primary { background: var(--blue); border-color: var(--blue); color: white; }
    .hint { font-size: 10px; color: var(--muted); margin-top: 4px; }
    .runtime-badge { font-size: 10px; padding: 2px 6px; border-radius: 8px;
      background: rgba(59,130,246,0.15); color: var(--blue); }
  `;

  private advance() {
    this.steps = advanceStep(this.steps, this.currentStep);
    const idx = this.steps.findIndex(s => s.status === 'current');
    if (idx >= 0) this.currentStep = this.steps[idx].id;
  }

  private back() {
    const idx = this.steps.findIndex(s => s.id === this.currentStep);
    if (idx > 0) {
      this.steps = this.steps.map((s, i) => ({
        ...s,
        status: i < idx - 1 ? 'done' : i === idx - 1 ? 'current' : 'upcoming',
      }));
      this.currentStep = this.steps[idx - 1].id;
    }
  }

  private handleStepSelect(e: CustomEvent) {
    const id = e.detail?.id;
    if (id) {
      const target = this.steps.find(s => s.id === id);
      if (target?.status === 'done') {
        this.currentStep = id;
      }
    }
  }

  private parseRepos() {
    const lines = this.repoInput.split('\n').map(l => l.trim()).filter(Boolean);
    this.repos = lines.map(name => {
      const provider = this.detectProvider(name);
      return createRepoEntry({ name, provider });
    });
    this.topology = { ...this.topology, repos: this.repos, org: this.orgName, name: this.orgName };
  }

  private detectProvider(name: string): string {
    return 'maven';
  }

  private handleAutoSuggest() {
    const levels = autoSuggest(this.repos, []);
    this.topology = { ...this.topology, levels };
  }

  private complete() {
    this.dispatchEvent(new CustomEvent('wizard-complete', {
      detail: { topology: this.topology }, bubbles: true, composed: true,
    }));
  }

  override render() {
    const runtime = detectRuntime();
    return html`
      <pages-step-wizard
        .steps=${this.steps}
        active-step-id=${this.currentStep}
        @pages-event=${this.handleStepSelect}
      ></pages-step-wizard>
      <div class="step-content">
        ${this.renderCurrentStep(runtime)}
      </div>
    `;
  }

  private renderCurrentStep(runtime: string) {
    switch (this.currentStep) {
      case 'connect': return this.renderConnect();
      case 'repos': return this.renderRepos();
      case 'topology': return this.renderTopology();
      case 'config': return this.renderConfig();
      case 'review': return html`<topology-review .topology=${this.topology}></topology-review>`;
      case 'apply': return this.renderApply(runtime);
      default: return html``;
    }
  }

  private renderConnect() {
    return html`
      <div class="form-group">
        <label>GitHub Organization</label>
        <input type="text" placeholder="e.g. casehubio"
          .value=${this.orgName}
          @input=${(e: InputEvent) => { this.orgName = (e.target as HTMLInputElement).value; }}>
        <div class="hint">Your GitHub org name. OAuth scanning comes in a future update.</div>
      </div>
      <div class="nav-buttons">
        <div></div>
        <div class="btn primary" @click=${() => { this.topology.org = this.orgName; this.advance(); }}>Next</div>
      </div>
    `;
  }

  private renderRepos() {
    return html`
      <div class="form-group">
        <label>Repository names (one per line)</label>
        <textarea placeholder="platform\nengine\nwork\n..."
          .value=${this.repoInput}
          @input=${(e: InputEvent) => { this.repoInput = (e.target as HTMLTextAreaElement).value; }}>
        </textarea>
        <div class="hint">Enter repo directory names. Auto-scanning from GitHub comes later.</div>
      </div>
      <div class="nav-buttons">
        <div class="btn" @click=${this.back}>Back</div>
        <div class="btn primary" @click=${() => { this.parseRepos(); this.handleAutoSuggest(); this.advance(); }}>
          Detect & Continue
        </div>
      </div>
    `;
  }

  private renderTopology() {
    return html`
      <topology-builder .topology=${this.topology}></topology-builder>
      <div class="nav-buttons">
        <div class="btn" @click=${this.back}>Back</div>
        <div class="btn primary" @click=${this.advance}>Next</div>
      </div>
    `;
  }

  private renderConfig() {
    return html`
      <div class="form-group">
        <label>Build Provider</label>
        <input type="text" .value=${this.topology.buildConfig.provider}
          @input=${(e: InputEvent) => {
            this.topology = {
              ...this.topology,
              buildConfig: { ...this.topology.buildConfig, provider: (e.target as HTMLInputElement).value },
            };
          }}>
      </div>
      <div class="nav-buttons">
        <div class="btn" @click=${this.back}>Back</div>
        <div class="btn primary" @click=${this.advance}>Next</div>
      </div>
    `;
  }

  private renderApply(runtime: string) {
    return html`
      <p>Runtime mode: <span class="runtime-badge">${runtime}</span></p>
      <div class="hint" style="margin-bottom: 12px;">
        ${runtime === 'download'
          ? 'Download the generated files and place them in your repo root.'
          : runtime === 'browser'
            ? 'File System Access API available — direct write coming soon.'
            : 'Electron native write coming soon.'}
      </div>
      <div class="nav-buttons">
        <div class="btn" @click=${this.back}>Back</div>
        <div class="btn primary" @click=${this.complete}>Finish</div>
      </div>
    `;
  }
}
```

- [ ] **Step 4: Wire setup-wizard into app-shell**

Update `app-shell.ts`:
- Import `setup-wizard.ts`
- Render `<setup-wizard>` for the `wizard` route
- Handle `wizard-complete` event: save topology to workspace, navigate
  to `#/topology/{id}`

- [ ] **Step 5: Run dev server and test the full wizard flow**

Run: `cd wizard && npm run dev`
Verify: first-run detects empty workspace → wizard → enter org → enter
repos → auto-assigns levels → pipeline builder → configure → review →
apply → topology saved → redirected to builder.

- [ ] **Step 6: Commit**

```bash
git add wizard/src/wizard/ wizard/src/shared/capability-detect.ts wizard/src/app-shell.ts
git commit -m "feat(#45): add first-run setup wizard with pages-step-wizard Refs #45"
```

---

## Batch 7: Integration & Polish

After this batch: live preview wired with `<overunity-pipeline>`,
build config editor, end-to-end tests with the casehub-all topology.
Feature-complete for #45.

### Task 12: Live preview with overunity-pipeline and build config editor

**Files:**
- Modify: `wizard/src/topology/topology-builder.ts`
- Create: `wizard/src/config/build-config.ts`

**Interfaces:**
- Consumes: `Topology`, `BuildConfig` from `types.ts`,
  existing `overunity-pipeline.js` web component
- Produces: `<build-config-editor>` element with `config` property
  emitting `config-changed`

- [ ] **Step 1: Copy overunity-pipeline.js into wizard build**

Copy the existing `scripts/backends/dashboard/cloudflare/overunity-pipeline.js`
into `wizard/src/` and add a `<script>` tag in `index.html`. The web
component registers itself globally.

- [ ] **Step 2: Wire live preview into topology-builder**

Replace the `<pre>` YAML preview in `topology-builder.ts` with
`<overunity-pipeline>`:

```typescript
private updatePreview() {
  const levels = this.model.toLevels();
  const pipeline = { levels: levels.map(l => ({
    ...l,
    stacks: l.stacks.map(s => s.repos),
  }))};
  this.pipelineData = pipeline;
}
```

Render:
```html
<overunity-pipeline .pipeline=${this.pipelineData}></overunity-pipeline>
```

- [ ] **Step 3: Implement build-config editor**

```typescript
// wizard/src/config/build-config.ts
import { LitElement, html, css } from 'lit';
import { customElement, property } from 'lit/decorators.js';
import type { BuildConfig } from '../shared/types.js';

@customElement('build-config-editor')
export class BuildConfigEditor extends LitElement {
  @property({ attribute: false }) config!: BuildConfig;

  static override styles = css`
    :host { display: block; padding: 12px; }
    .field { margin-bottom: 10px; }
    .field label { display: block; font-size: 10px; font-weight: 600;
      text-transform: uppercase; color: var(--muted); margin-bottom: 2px; }
    .field input, .field select { width: 100%; padding: 6px; font-size: 11px;
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 4px; color: var(--text); font-family: inherit; }
  `;

  private emit(partial: Partial<BuildConfig>) {
    this.dispatchEvent(new CustomEvent('config-changed', {
      detail: { ...this.config, ...partial },
      bubbles: true, composed: true,
    }));
  }

  override render() {
    if (!this.config) return html``;
    return html`
      <div class="field">
        <label>Provider</label>
        <select .value=${this.config.provider}
          @change=${(e: Event) => this.emit({ provider: (e.target as HTMLSelectElement).value })}>
          ${['maven', 'npm', 'gradle', 'rust', 'dotnet', 'custom'].map(p =>
            html`<option value=${p} ?selected=${this.config.provider === p}>${p}</option>`
          )}
        </select>
      </div>
      <div class="field">
        <label>Java Version</label>
        <input type="text" .value=${this.config.javaVersion ?? ''}
          @input=${(e: InputEvent) => this.emit({ javaVersion: (e.target as HTMLInputElement).value })}>
      </div>
      <div class="field">
        <label>Node Version</label>
        <input type="text" .value=${this.config.nodeVersion ?? ''}
          @input=${(e: InputEvent) => this.emit({ nodeVersion: (e.target as HTMLInputElement).value })}>
      </div>
      <div class="field">
        <label>Base Modules (comma-separated)</label>
        <input type="text" .value=${this.config.baseModules.join(', ')}
          @input=${(e: InputEvent) => this.emit({
            baseModules: (e.target as HTMLInputElement).value.split(',').map(s => s.trim()).filter(Boolean),
          })}>
      </div>
      <div class="field">
        <label>Artifact Group</label>
        <input type="text" .value=${this.config.artifactGroup}
          @input=${(e: InputEvent) => this.emit({ artifactGroup: (e.target as HTMLInputElement).value })}>
      </div>
      <div class="field">
        <label>Test Timing</label>
        <select .value=${this.config.testTiming}
          @change=${(e: Event) => this.emit({ testTiming: (e.target as HTMLSelectElement).value as any })}>
          ${['skip', 'per-level', 'after-pipeline'].map(t =>
            html`<option value=${t} ?selected=${this.config.testTiming === t}>${t}</option>`
          )}
        </select>
      </div>
    `;
  }
}
```

- [ ] **Step 4: Wire build-config into app-shell routing**

Update `app-shell.ts` to render `<build-config-editor>` for the
`topology-config` route.

- [ ] **Step 5: Run dev server and verify full flow**

Run: `cd wizard && npm run dev`
Verify:
- Pipeline builder shows live `<overunity-pipeline>` preview
- Preview updates when repos are dragged between levels
- Build config editor saves changes to topology
- Review screen shows correct YAML for the configured topology

- [ ] **Step 6: Commit**

```bash
git add wizard/src/ wizard/src/config/
git commit -m "feat(#45): wire live pipeline preview and build config editor Refs #45"
```

### Task 13: End-to-end test with casehub-all topology

**Files:**
- Create: `wizard/src/e2e/casehub-topology.test.ts`

**Interfaces:**
- Consumes: all modules

- [ ] **Step 1: Write integration test reproducing casehub-all**

```typescript
// wizard/src/e2e/casehub-topology.test.ts
import { describe, it, expect } from 'vitest';
import { createTopology, createRepoEntry } from '../shared/types.js';
import { autoSuggest, type DepEdge } from '../topology/auto-suggest.js';
import { generatePipelineYaml, parsePipelineYaml } from '../shared/yaml-generator.js';
import { PipelineGridModel } from '../topology/pipeline-grid-model.js';
import fs from 'fs';
import path from 'path';
import YAML from 'js-yaml';

describe('casehub-all topology', () => {
  it('reproduces casehub-all 8-level topology', () => {
    const fixture = fs.readFileSync(
      path.resolve(__dirname, '../../../../tests/fixtures/sample-pipeline.yaml'), 'utf8'
    );
    const original = YAML.load(fixture) as any;

    const levels = parsePipelineYaml(fixture);
    expect(levels).toHaveLength(original.levels.length);

    for (let i = 0; i < levels.length; i++) {
      expect(levels[i].id).toBe(original.levels[i].id);
      expect(levels[i].stacks.length).toBe(original.levels[i].stacks.length);
    }
  });

  it('roundtrips casehub-all through grid model', () => {
    const fixture = fs.readFileSync(
      path.resolve(__dirname, '../../../../tests/fixtures/sample-pipeline.yaml'), 'utf8'
    );
    const levels = parsePipelineYaml(fixture);

    const model = new PipelineGridModel();
    for (const level of levels) {
      model.addLevel(level.id);
      for (const stack of level.stacks) {
        for (const repo of stack.repos) {
          model.addRepo(repo, level.id);
        }
      }
    }

    const rebuilt = model.toLevels();
    expect(rebuilt).toHaveLength(levels.length);
    for (let i = 0; i < levels.length; i++) {
      const originalRepos = levels[i].stacks.flatMap(s => s.repos).sort();
      const rebuiltRepos = rebuilt[i].stacks.flatMap(s => s.repos).sort();
      expect(rebuiltRepos).toEqual(originalRepos);
    }
  });

  it('auto-suggest assigns repos with linear deps to sequential levels', () => {
    const repos = ['platform', 'engine', 'work', 'ops'].map(n =>
      createRepoEntry({ name: n, provider: 'maven' })
    );
    const edges: DepEdge[] = [
      { from: 'engine', to: 'platform' },
      { from: 'work', to: 'engine' },
      { from: 'ops', to: 'work' },
    ];
    const levels = autoSuggest(repos, edges);
    expect(levels).toHaveLength(4);
    expect(levels[0].stacks[0].repos).toEqual(['platform']);
    expect(levels[1].stacks[0].repos).toEqual(['engine']);
    expect(levels[2].stacks[0].repos).toEqual(['work']);
    expect(levels[3].stacks[0].repos).toEqual(['ops']);
  });
});
```

- [ ] **Step 2: Run all tests**

Run: `cd wizard && npx vitest run`
Expected: all tests PASS

- [ ] **Step 3: Commit**

```bash
git add wizard/src/e2e/
git commit -m "feat(#45): add e2e test reproducing casehub-all topology roundtrip Refs #45"
```

---

## References

- `docs/specs/issue-51-setup-wizard/2026-12-08-setup-wizard-core-ui-design.md` — design spec
- `scripts/backends/dashboard/cloudflare/overunity-pipeline.js` — existing pipeline web component
- `scripts/backends/dashboard/cloudflare/index.html` — existing dashboard (style reference)
- `docs/configuration.md` — overunity.yaml reference
- `docs/pipeline-format.md` — pipeline.yaml format
- `tests/fixtures/sample-pipeline.yaml` — casehub-all 8-level topology fixture
- casehub pages packages:
  - `pages-step-wizard` — wizard flow component
  - `pages-component/src/renderer/grid-compaction.ts` — gravity grid math
  - `pages-component/src/renderer/grid-edit-controller.ts` — drag controller
  - `pages-diagram-palette` — palette component
  - `pages-property-palette` — schema-driven property editor
  - `pages-ui-tokens` — design tokens
- GitHub #45, #51
