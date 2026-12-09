# Schema-Driven Backend Config & Deployment — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-51-setup-wizard/2026-12-09-backend-config-deploy-design.md`
**Focal issue:** #47 — Setup wizard — backend configuration and deployment screens
**Issue group:** #47

**Goal:** Replace hard-coded backend/provider config forms with a
schema-driven system where each extension declares its own JSON Schema
and the wizard renders forms dynamically.

**Architecture:** Each extension folder ships a `config-schema.json`.
A webpack plugin composes per-implementation schemas into category-level
`oneOf` schemas with `const` discriminators. The pages `schema-form`
component renders forms from these schemas. Backends with deployable
infrastructure ship a TypeScript `DeployProvider` that the wizard
executes as a step-by-step deployment workflow.

**Tech Stack:** TypeScript, Lit, Webpack, JSON Schema, pages
(`schema-form`, `pages-property-palette`), IndexedDB (`idb`), Vitest

## Global Constraints

- Field names in `config-schema.json` use kebab-case matching
  `overunity.yaml` keys — no camelCase translation layer
- `InfraConfig.config` is `Record<string, unknown>` (not `string`)
  to support arrays and integers
- All `DeployProvider` steps must be idempotent by contract
- `BackendCategory` does NOT include `'cache'` — cache config lives
  under `build` section via provider schemas
- `debounce` unit is seconds (default 3), not milliseconds
- `java-version` and `node-version` are provider-specific, not
  base build fields

---

## Batch 1: Foundation — Types, schemas, manifest plugin

After this batch: all config-schema.json files exist, TypeScript types
are updated, and the webpack plugin composes schemas into the manifest.
Tests verify schema validity and composition correctness.

### Task 1: Deploy types and config-schema.json files

**Files:**
- Create: `wizard/src/shared/deploy-types.ts`
- Create: 22 `config-schema.json` files across `scripts/backends/` and
  `scripts/providers/` (see §Schema extensions deployed in spec)
- Test: `wizard/src/shared/deploy-types.test.ts`

**Produces:**
- `DeployStep`, `DeployProvider`, `DeployState`, `DeployStepStatus`
  interfaces
- All config-schema.json files for every backend implementation and
  every provider

- [ ] **Step 1: Write deploy-types.ts**

```typescript
// wizard/src/shared/deploy-types.ts
export interface DeployStep {
  id: string;
  name: string;
  description: string;
  requiresShell: boolean;
  shellCommand?: string;
}

export interface DeployProvider {
  steps(): DeployStep[];
  checkPrerequisites(): Promise<{ ok: boolean; missing: string[] }>;
  execute(
    stepId: string,
    config: Record<string, string>,
    context: Record<string, string>,
  ): Promise<{
    ok: boolean;
    output?: string;
    error?: string;
    context?: Record<string, string>;
  }>;
  verify(
    config: Record<string, string>,
    context: Record<string, string>,
  ): Promise<{ ok: boolean; url?: string }>;
  checkStep?(
    stepId: string,
    config: Record<string, string>,
    context: Record<string, string>,
  ): Promise<{ ok: boolean; error?: string }>;
}

export interface DeployStepStatus {
  id: string;
  status: 'pending' | 'running' | 'done' | 'error' | 'skipped';
  output?: string;
  error?: string;
}

export interface DeployState {
  steps: DeployStepStatus[];
  lastError?: string;
  lastDeployedAt?: string;
  deployContext?: Record<string, string>;
}
```

- [ ] **Step 2: Write type test**

```typescript
// wizard/src/shared/deploy-types.test.ts
import { describe, it, expect } from 'vitest';
import type { DeployProvider, DeployStep, DeployState, DeployStepStatus } from './deploy-types.js';

describe('deploy-types', () => {
  it('DeployStep shape is correct', () => {
    const step: DeployStep = {
      id: 'check-auth', name: 'Check auth',
      description: 'Verify wrangler is authenticated',
      requiresShell: true, shellCommand: 'wrangler whoami',
    };
    expect(step.id).toBe('check-auth');
    expect(step.requiresShell).toBe(true);
  });

  it('DeployState tracks step progress', () => {
    const state: DeployState = {
      steps: [
        { id: 'step-1', status: 'done' },
        { id: 'step-2', status: 'running' },
        { id: 'step-3', status: 'pending' },
      ],
      deployContext: { kvNamespaceId: 'abc123' },
    };
    expect(state.steps).toHaveLength(3);
    expect(state.deployContext?.kvNamespaceId).toBe('abc123');
  });
});
```

- [ ] **Step 3: Run tests**

Run: `npx vitest run src/shared/deploy-types.test.ts`
Expected: PASS

- [ ] **Step 4: Create all config-schema.json files**

Create each file with content from the spec's §Schema extensions
deployed table. Use the exact field names, types, and defaults from
the spec. Backends with no config get `{ "properties": {} }`.

Key files with non-empty schemas:
- `scripts/backends/dashboard/cloudflare/config-schema.json` — url
  (uri), token-secret (string), debounce (integer, default 3, seconds)
- `scripts/backends/publish/github-pages/config-schema.json` — repo
  (string), repos (array of string), token-secret (string)
- `scripts/backends/publish/r2/config-schema.json` — url (uri),
  token-secret (string)
- `scripts/backends/events/webhook/config-schema.json` — subscribers
  (array of objects: {name, url, filter, secret-name})
- `scripts/backends/storage/turso/config-schema.json` — url (uri),
  token-secret (string)
- `scripts/backends/counter/upstash/config-schema.json` — url (uri),
  token-secret (string)
- `scripts/providers/maven/config-schema.json` — java-version, maven-mirror,
  maven-proxy, mirror-seed, mirror-prime
- `scripts/providers/npm/config-schema.json` — node-version
- `scripts/providers/gradle/config-schema.json` — java-version

All other backends/providers get `{ "properties": {} }`.

- [ ] **Step 5: Write schema validation test**

```typescript
// wizard/src/shared/schema-validation.test.ts
import { describe, it, expect } from 'vitest';
import { readFileSync, readdirSync, existsSync } from 'fs';
import { join, resolve } from 'path';

const SCRIPTS_ROOT = resolve(__dirname, '../../../scripts');

function findSchemaFiles(dir: string): string[] {
  const results: string[] = [];
  for (const entry of readdirSync(dir, { withFileTypes: true })) {
    const full = join(dir, entry.name);
    if (entry.isDirectory()) results.push(...findSchemaFiles(full));
    else if (entry.name === 'config-schema.json') results.push(full);
  }
  return results;
}

describe('config-schema.json files', () => {
  const schemaFiles = findSchemaFiles(SCRIPTS_ROOT);

  it('finds at least 22 schema files', () => {
    expect(schemaFiles.length).toBeGreaterThanOrEqual(22);
  });

  it.each(schemaFiles)('%s is valid JSON with properties key', (file) => {
    const content = JSON.parse(readFileSync(file, 'utf-8'));
    expect(content).toHaveProperty('properties');
    expect(typeof content.properties).toBe('object');
  });

  it('cloudflare dashboard schema has required url and token-secret', () => {
    const file = join(SCRIPTS_ROOT, 'backends/dashboard/cloudflare/config-schema.json');
    const schema = JSON.parse(readFileSync(file, 'utf-8'));
    expect(schema.required).toContain('url');
    expect(schema.required).toContain('token-secret');
    expect(schema.properties.debounce.default).toBe(3);
    expect(schema.properties.debounce.title).toContain('seconds');
  });

  it('maven provider schema has java-version and mirror fields', () => {
    const file = join(SCRIPTS_ROOT, 'providers/maven/config-schema.json');
    const schema = JSON.parse(readFileSync(file, 'utf-8'));
    expect(schema.properties).toHaveProperty('java-version');
    expect(schema.properties).toHaveProperty('maven-mirror');
    expect(schema.properties).toHaveProperty('mirror-seed');
  });

  it('webhook events schema has subscribers array', () => {
    const file = join(SCRIPTS_ROOT, 'backends/events/webhook/config-schema.json');
    const schema = JSON.parse(readFileSync(file, 'utf-8'));
    expect(schema.properties.subscribers.type).toBe('array');
    expect(schema.properties.subscribers.items.properties).toHaveProperty('secret-name');
  });
});
```

- [ ] **Step 6: Run schema validation tests**

Run: `npx vitest run src/shared/schema-validation.test.ts`
Expected: PASS

- [ ] **Step 7: Commit**

```bash
git add wizard/src/shared/deploy-types.ts wizard/src/shared/deploy-types.test.ts
git add wizard/src/shared/schema-validation.test.ts
git add scripts/backends/*/config-schema.json scripts/backends/*/*/config-schema.json
git add scripts/providers/*/config-schema.json
git commit -m "feat(#47): add deploy types and config-schema.json for all extensions

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Data model type changes

**Files:**
- Modify: `wizard/src/shared/types.ts`
- Modify: `wizard/src/shared/types.test.ts`

**Interfaces:**
- Consumes: `DeployState` from `deploy-types.ts` (Task 1)
- Produces: Updated `InfraConfig`, `BackendRef`, `Topology.buildConfig`
  as `Record<string, unknown>`, `BackendCategory` type,
  `createTopology()` with kebab-case keys

- [ ] **Step 1: Write failing tests for new types**

```typescript
// Add to wizard/src/shared/types.test.ts
import { describe, it, expect } from 'vitest';
import { createTopology, createWorkspace } from './types.js';
import type { InfraConfig, BackendRef, BackendCategory } from './types.js';

describe('updated data model', () => {
  it('createTopology uses kebab-case buildConfig keys', () => {
    const t = createTopology({ name: 'test', org: 'myorg' });
    expect(t.buildConfig).toHaveProperty('provider');
    expect(t.buildConfig).toHaveProperty('base-modules');
    expect(t.buildConfig).toHaveProperty('artifact-group');
    expect(t.buildConfig).toHaveProperty('test-timing');
    expect(t.buildConfig).toHaveProperty('flaky-detection');
    expect(t.buildConfig).toHaveProperty('submodule-depth');
    // No camelCase keys
    expect(t.buildConfig).not.toHaveProperty('baseModules');
    expect(t.buildConfig).not.toHaveProperty('testTiming');
  });

  it('InfraConfig shape is correct', () => {
    const infra: InfraConfig = {
      id: 'infra-1', type: 'dashboard', implementation: 'cloudflare',
      name: 'My Dashboard', config: { url: 'https://...', 'token-secret': 'TOK' },
      status: 'configured',
    };
    expect(infra.type).toBe('dashboard');
    expect(infra.config['token-secret']).toBe('TOK');
  });

  it('BackendRef is a thin pointer', () => {
    const ref: BackendRef = { type: 'dashboard', infraId: 'infra-1' };
    expect(ref.infraId).toBe('infra-1');
    expect(ref).not.toHaveProperty('config');
  });

  it('BackendCategory does not include cache', () => {
    const categories: BackendCategory[] = ['dashboard', 'publish', 'events', 'storage', 'counter'];
    expect(categories).not.toContain('cache');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/shared/types.test.ts`
Expected: FAIL — `InfraConfig` and `BackendCategory` not exported,
`createTopology` still uses camelCase

- [ ] **Step 3: Update types.ts**

Changes to `wizard/src/shared/types.ts`:
1. Add `BackendCategory` type (without `'cache'`)
2. Replace `BuildConfig` interface with `Record<string, unknown>` on
   `Topology.buildConfig`
3. Update `BackendRef` to use `infraId: string` instead of
   `config: Record<string, string>`
4. Expand `InfraConfig` with `type: BackendCategory`,
   `implementation: string`, `config: Record<string, unknown>`,
   `status`, `deployState?: DeployState`
5. Update `createTopology()` to use kebab-case keys
6. Remove old `BuildConfig` interface
7. Import `DeployState` from `deploy-types.ts`

Key changes in `createTopology()`:
```typescript
buildConfig: {
  provider: 'maven',
  'base-modules': [],
  'artifact-group': '',
  'test-timing': 'skip',
  'flaky-detection': false,
  'submodule-depth': 50,
},
```

Key changes in `InfraConfig`:
```typescript
export type BackendCategory = 'dashboard' | 'publish' | 'events' | 'storage' | 'counter';

export interface InfraConfig {
  id: string;
  type: BackendCategory;
  implementation: string;
  name: string;
  config: Record<string, unknown>;
  status: 'configured' | 'deploying' | 'deployed' | 'error';
  deployState?: DeployState;
}
```

Key changes in `BackendRef`:
```typescript
export interface BackendRef {
  type: BackendCategory;
  infraId: string;
}
```

- [ ] **Step 4: Run tests**

Run: `npx vitest run src/shared/types.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/shared/types.ts wizard/src/shared/types.test.ts
git commit -m "feat(#47): restructure data model for schema-driven config

BuildConfig → Record<string, unknown> with kebab-case keys.
BackendRef → thin pointer with infraId.
InfraConfig expanded with implementation, deploy state.
BackendCategory excludes cache.

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 3: Webpack manifest plugin — schema composition

**Files:**
- Create: `wizard/src/build/schema-composer.ts`
- Create: `wizard/src/build/schema-composer.test.ts`
- Modify: `wizard/webpack.config.js`

**Interfaces:**
- Consumes: `config-schema.json` files from Task 1
- Produces: `composeBackendSchema(category, implementations[])`,
  `composeProviderSchema(providers[])`, `buildBaseSchema()` functions;
  `ExtensionManifest` type with `composedSchema` per category

- [ ] **Step 1: Write failing tests for schema composition**

```typescript
// wizard/src/build/schema-composer.test.ts
import { describe, it, expect } from 'vitest';
import { composeBackendSchema, composeProviderSchema, scanExtensions } from './schema-composer.js';

describe('schema-composer', () => {
  it('composeBackendSchema produces oneOf with const discriminator', () => {
    const impls = [
      { name: 'cloudflare', schema: { properties: { url: { type: 'string' } }, required: ['url'] } },
      { name: 'none', schema: { properties: {} } },
    ];
    const composed = composeBackendSchema('dashboard', 'backend', impls);
    expect(composed.properties.backend.enum).toEqual(['cloudflare', 'none']);
    expect(composed.oneOf).toHaveLength(2);
    expect(composed.oneOf[0].properties.backend.const).toBe('cloudflare');
    expect(composed.oneOf[0].properties.url).toBeDefined();
    expect(composed.oneOf[0].required).toContain('url');
  });

  it('composeProviderSchema uses provider as discriminator', () => {
    const providers = [
      { name: 'maven', schema: { properties: { 'java-version': { type: 'string' } } } },
      { name: 'npm', schema: { properties: { 'node-version': { type: 'string' } } } },
      { name: 'rust', schema: { properties: {} } },
    ];
    const composed = composeProviderSchema(providers);
    expect(composed.properties.provider.enum).toEqual(['maven', 'npm', 'rust']);
    expect(composed.oneOf).toHaveLength(3);
    expect(composed.oneOf[0].properties['java-version']).toBeDefined();
    expect(composed.oneOf[1].properties['node-version']).toBeDefined();
  });

  it('scanExtensions finds all schema files', () => {
    const result = scanExtensions('../../scripts');
    expect(Object.keys(result.backends)).toContain('dashboard');
    expect(Object.keys(result.backends)).toContain('publish');
    expect(result.backends.dashboard.implementations.length).toBeGreaterThanOrEqual(2);
    expect(result.providers.implementations.length).toBeGreaterThanOrEqual(5);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/build/schema-composer.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement schema-composer.ts**

```typescript
// wizard/src/build/schema-composer.ts
import { readFileSync, readdirSync, existsSync } from 'fs';
import { join } from 'path';

interface JSONSchema { properties?: Record<string, any>; required?: string[]; oneOf?: any[]; [key: string]: any; }
interface ImplSchema { name: string; schema: JSONSchema; }

const DISCRIMINATOR_KEYS: Record<string, string> = {
  dashboard: 'backend', publish: 'target',
  events: 'backend', storage: 'backend', counter: 'backend',
};

export function composeBackendSchema(
  category: string, discriminatorKey: string, implementations: ImplSchema[],
): JSONSchema {
  return {
    properties: {
      [discriminatorKey]: {
        type: 'string',
        enum: implementations.map(i => i.name),
        title: `${category.charAt(0).toUpperCase() + category.slice(1)} Backend`,
      },
    },
    oneOf: implementations.map(impl => {
      const variant: any = {
        properties: { [discriminatorKey]: { const: impl.name }, ...impl.schema.properties },
      };
      if (impl.schema.required?.length) variant.required = impl.schema.required;
      return variant;
    }),
  };
}

export function composeProviderSchema(providers: ImplSchema[]): JSONSchema {
  return {
    properties: {
      provider: {
        type: 'string',
        enum: providers.map(p => p.name),
        title: 'Build Provider',
      },
    },
    oneOf: providers.map(p => ({
      properties: { provider: { const: p.name }, ...p.schema.properties },
      ...(p.schema.required?.length ? { required: p.schema.required } : {}),
    })),
  };
}

function readSchema(dir: string): JSONSchema {
  const file = join(dir, 'config-schema.json');
  if (!existsSync(file)) return { properties: {} };
  return JSON.parse(readFileSync(file, 'utf-8'));
}

export function scanExtensions(scriptsRoot: string) {
  const backends: Record<string, { composedSchema: JSONSchema; implementations: { name: string; hasDeploy: boolean; deployModule?: string }[] }> = {};
  const backendsDir = join(scriptsRoot, 'backends');
  for (const category of readdirSync(backendsDir, { withFileTypes: true }).filter(d => d.isDirectory())) {
    if (category.name === 'cache' || category.name === 'turso') continue;
    const categoryDir = join(backendsDir, category.name);
    const impls: ImplSchema[] = [];
    const implInfos: { name: string; hasDeploy: boolean; deployModule?: string }[] = [];
    for (const impl of readdirSync(categoryDir, { withFileTypes: true }).filter(d => d.isDirectory())) {
      if (impl.name === 'INTERFACE.md' || !existsSync(join(categoryDir, impl.name, 'backend.sh'))) continue;
      impls.push({ name: impl.name, schema: readSchema(join(categoryDir, impl.name)) });
      const hasDeploy = existsSync(join(categoryDir, impl.name, 'deploy.ts'));
      implInfos.push({ name: impl.name, hasDeploy, deployModule: hasDeploy ? `backends/${category.name}/${impl.name}/deploy` : undefined });
    }
    const discKey = DISCRIMINATOR_KEYS[category.name] || 'backend';
    backends[category.name] = { composedSchema: composeBackendSchema(category.name, discKey, impls), implementations: implInfos };
  }

  const providersDir = join(scriptsRoot, 'providers');
  const provImpls: ImplSchema[] = [];
  const provInfos: { name: string }[] = [];
  for (const prov of readdirSync(providersDir, { withFileTypes: true }).filter(d => d.isDirectory())) {
    if (!existsSync(join(providersDir, prov.name, 'provider.sh'))) continue;
    provImpls.push({ name: prov.name, schema: readSchema(join(providersDir, prov.name)) });
    provInfos.push({ name: prov.name });
  }

  return {
    backends,
    providers: {
      composedSchema: composeProviderSchema(provImpls),
      implementations: provInfos,
    },
  };
}
```

- [ ] **Step 4: Run tests**

Run: `npx vitest run src/build/schema-composer.test.ts`
Expected: PASS

- [ ] **Step 5: Add webpack plugin to emit manifest**

Add a custom plugin to `wizard/webpack.config.js` that runs
`scanExtensions()` and emits `extensions-manifest.json` as a
webpack asset. Also add the base build schema as a static JSON
file: `wizard/src/build/base-build-schema.json`.

- [ ] **Step 6: Commit**

```bash
git add wizard/src/build/schema-composer.ts wizard/src/build/schema-composer.test.ts
git add wizard/src/build/base-build-schema.json wizard/webpack.config.js
git commit -m "feat(#47): webpack manifest plugin composes oneOf schemas from extensions

Scans config-schema.json files, composes category-level oneOf schemas
with const discriminators. Emits extensions-manifest.json.

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 2: Data layer — Migration, YAML generator, secrets

After this batch: existing workspaces migrate to the new model, YAML
generation resolves infraId → config, and secrets are derived from
InfraConfig. All roundtrip tests pass.

### Task 4: YAML generator and parser updates

**Files:**
- Modify: `wizard/src/shared/yaml-generator.ts`
- Modify: `wizard/src/shared/yaml-generator.test.ts`

**Interfaces:**
- Consumes: Updated `Topology`, `BackendRef`, `InfraConfig`,
  `Workspace` from types.ts (Task 2)
- Produces: `generateOverunityYaml(topology, workspace)`,
  `parseOverunityYaml(yaml)` returning kebab-case buildConfig

- [ ] **Step 1: Write failing tests for new YAML generation**

```typescript
// Add to yaml-generator.test.ts
describe('schema-driven YAML generation', () => {
  it('generates overunity.yaml from InfraConfig references', () => {
    const workspace = createWorkspace('test');
    workspace.infrastructure = [{
      id: 'infra-1', type: 'dashboard', implementation: 'cloudflare',
      name: 'Dashboard', config: { url: 'https://dash.workers.dev', 'token-secret': 'TOK' },
      status: 'deployed',
    }];
    const topology = createTopology({ name: 'test', org: 'myorg' });
    topology.backendRefs = [{ type: 'dashboard', infraId: 'infra-1' }];
    const yaml = generateOverunityYaml(topology, workspace);
    expect(yaml).toContain('backend: cloudflare');
    expect(yaml).toContain('url: https://dash.workers.dev');
    expect(yaml).toContain('token-secret: TOK');
  });

  it('generates build section with kebab-case keys', () => {
    const workspace = createWorkspace('test');
    const topology = createTopology({ name: 'test', org: 'myorg' });
    topology.buildConfig['java-version'] = '22';
    topology.buildConfig['maven-mirror'] = 'https://mirror.example.com';
    const yaml = generateOverunityYaml(topology, workspace);
    expect(yaml).toContain('java-version:');
    expect(yaml).toContain('maven-mirror:');
    expect(yaml).not.toContain('javaVersion');
  });

  it('roundtrips overunity.yaml through parse and generate', () => {
    const yamlInput = `org: testorg
build:
  provider: maven
  java-version: "22"
  base-modules: [parent, platform]
dashboard:
  backend: cloudflare
  url: https://test.workers.dev
  token-secret: CI_DASHBOARD_TOKEN
publish:
  target: github-pages
  repo: testorg/packages
events:
  backend: none
storage:
  backend: none
counter:
  backend: none`;
    const parsed = parseOverunityYaml(yamlInput);
    expect(parsed.buildConfig.provider).toBe('maven');
    expect(parsed.buildConfig['java-version']).toBe('22');
    expect(parsed.buildConfig['base-modules']).toEqual(['parent', 'platform']);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/shared/yaml-generator.test.ts`
Expected: FAIL — signature changed, kebab-case keys not matching

- [ ] **Step 3: Update yaml-generator.ts**

Replace `generateOverunityYaml(topology)` with
`generateOverunityYaml(topology, workspace)`. The build section
spreads `topology.buildConfig` directly (kebab-case keys, no
per-property mapping). Backend sections resolve `BackendRef.infraId`
→ `InfraConfig` and use `DISCRIMINATOR_KEY` map.

Replace `parseOverunityYaml(yaml)` to return kebab-case buildConfig
by copying `doc.build` entries directly instead of mapping 16
individual properties.

See spec §YAML generation for the exact `DISCRIMINATOR_KEY` map
and the `Object.assign` + discriminator-wins pattern.

- [ ] **Step 4: Run tests**

Run: `npx vitest run src/shared/yaml-generator.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/shared/yaml-generator.ts wizard/src/shared/yaml-generator.test.ts
git commit -m "feat(#47): YAML generator resolves infraId, uses kebab-case buildConfig

Replaces per-property camelCase mapping with direct spread.
Resolves BackendRef.infraId → InfraConfig → YAML section.

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 5: IndexedDB migration and state manager

**Files:**
- Modify: `wizard/src/shared/state.ts`
- Create: `wizard/src/shared/migration.ts`
- Create: `wizard/src/shared/migration.test.ts`
- Modify: `wizard/src/github/secrets-manager.ts`

**Interfaces:**
- Consumes: Updated types from Task 2, `DeployState` from Task 1
- Produces: `migrateWorkspace(old)` function, updated
  `WorkspaceStore` with DB_VERSION 2, updated
  `SecretsManager.getRequiredSecrets(topology, workspace)`

- [ ] **Step 1: Write failing migration tests**

```typescript
// wizard/src/shared/migration.test.ts
import { describe, it, expect } from 'vitest';
import { migrateWorkspace } from './migration.js';

describe('workspace migration v1→v2', () => {
  it('converts BackendRef with inline config to InfraConfig pointer', () => {
    const oldWorkspace = {
      id: 'ws1', name: 'Test', topologies: [{
        id: 't1', name: 'test', org: 'myorg', repos: [], levels: [],
        buildConfig: { provider: 'maven', javaVersion: '22', baseModules: [], artifactGroup: '', testTiming: 'skip', flakyDetection: false, submoduleDepth: 50 },
        backendRefs: [{ type: 'dashboard', config: { backend: 'cloudflare', url: 'https://...', tokenSecret: 'TOK' } }],
        overrides: {},
      }],
      infrastructure: [], dashboards: [], preferences: {},
    };
    const migrated = migrateWorkspace(oldWorkspace);
    // BackendRef now has infraId, no config
    expect(migrated.topologies[0].backendRefs[0]).toHaveProperty('infraId');
    expect(migrated.topologies[0].backendRefs[0]).not.toHaveProperty('config');
    // InfraConfig created
    expect(migrated.infrastructure).toHaveLength(1);
    expect(migrated.infrastructure[0].implementation).toBe('cloudflare');
    expect(migrated.infrastructure[0].config['token-secret']).toBe('TOK');
    expect(migrated.infrastructure[0].config).not.toHaveProperty('tokenSecret');
    // BuildConfig keys converted to kebab-case
    expect(migrated.topologies[0].buildConfig['java-version']).toBe('22');
    expect(migrated.topologies[0].buildConfig).not.toHaveProperty('javaVersion');
  });

  it('extracts discriminator as implementation', () => {
    const oldRef = { type: 'publish' as const, config: { target: 'github-pages', repo: 'org/repo' } };
    const oldWorkspace = {
      id: 'ws', name: 'T', topologies: [{
        id: 't', name: 't', org: 'o', repos: [], levels: [],
        buildConfig: { provider: 'maven', baseModules: [], artifactGroup: '', testTiming: 'skip', flakyDetection: false, submoduleDepth: 50 },
        backendRefs: [oldRef], overrides: {},
      }],
      infrastructure: [], dashboards: [], preferences: {},
    };
    const migrated = migrateWorkspace(oldWorkspace);
    expect(migrated.infrastructure[0].implementation).toBe('github-pages');
    expect(migrated.infrastructure[0].config).not.toHaveProperty('target');
    expect(migrated.infrastructure[0].config.repo).toBe('org/repo');
  });

  it('none backend creates InfraConfig with empty config', () => {
    const oldRef = { type: 'events' as const, config: { backend: 'none' } };
    const oldWorkspace = {
      id: 'ws', name: 'T', topologies: [{
        id: 't', name: 't', org: 'o', repos: [], levels: [],
        buildConfig: { provider: 'maven', baseModules: [], artifactGroup: '', testTiming: 'skip', flakyDetection: false, submoduleDepth: 50 },
        backendRefs: [oldRef], overrides: {},
      }],
      infrastructure: [], dashboards: [], preferences: {},
    };
    const migrated = migrateWorkspace(oldWorkspace);
    expect(migrated.infrastructure[0].implementation).toBe('none');
    expect(migrated.infrastructure[0].config).toEqual({});
  });

  it('skips BackendRef that already has infraId', () => {
    const ref = { type: 'dashboard' as const, infraId: 'existing-id' };
    const oldWorkspace = {
      id: 'ws', name: 'T', topologies: [{
        id: 't', name: 't', org: 'o', repos: [], levels: [],
        buildConfig: { provider: 'maven', 'base-modules': [] },
        backendRefs: [ref], overrides: {},
      }],
      infrastructure: [{ id: 'existing-id', type: 'dashboard' as const, implementation: 'cloudflare', name: 'Dash', config: {}, status: 'configured' as const }],
      dashboards: [], preferences: {},
    };
    const migrated = migrateWorkspace(oldWorkspace);
    expect(migrated.infrastructure).toHaveLength(1);
    expect(migrated.topologies[0].backendRefs[0].infraId).toBe('existing-id');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/shared/migration.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement migration.ts**

```typescript
// wizard/src/shared/migration.ts
import { v4 as uuid } from 'uuid';
import type { Workspace, InfraConfig, BackendCategory } from './types.js';

const DISCRIMINATOR_KEYS: Record<string, string> = {
  dashboard: 'backend', publish: 'target',
  events: 'backend', storage: 'backend', counter: 'backend',
};

function camelToKebab(key: string): string {
  return key.replace(/([a-z])([A-Z])/g, '$1-$2').toLowerCase();
}

export function migrateWorkspace(old: any): Workspace {
  const ws = { ...old };
  if (!ws.infrastructure) ws.infrastructure = [];

  for (const topology of ws.topologies) {
    // Migrate buildConfig camelCase → kebab-case
    const newBuildConfig: Record<string, unknown> = {};
    for (const [key, value] of Object.entries(topology.buildConfig)) {
      newBuildConfig[camelToKebab(key)] = value;
    }
    topology.buildConfig = newBuildConfig;

    // Migrate BackendRefs
    for (let i = 0; i < topology.backendRefs.length; i++) {
      const ref = topology.backendRefs[i];
      if (ref.infraId) continue; // already migrated

      const discKey = DISCRIMINATOR_KEYS[ref.type] || 'backend';
      const implementation = ref.config?.[discKey] || 'none';

      const config: Record<string, unknown> = {};
      if (ref.config) {
        for (const [key, value] of Object.entries(ref.config)) {
          if (key === discKey) continue;
          config[camelToKebab(key)] = value;
        }
      }

      const infraId = uuid();
      const infra: InfraConfig = {
        id: infraId,
        type: ref.type as BackendCategory,
        implementation,
        name: `${ref.type}: ${implementation}`,
        config: implementation === 'none' ? {} : config,
        status: 'configured',
      };
      ws.infrastructure.push(infra);
      topology.backendRefs[i] = { type: ref.type, infraId };
    }
  }
  return ws;
}
```

- [ ] **Step 4: Run migration tests**

Run: `npx vitest run src/shared/migration.test.ts`
Expected: PASS

- [ ] **Step 5: Update state.ts for DB version 2 and stale deploy detection**

Update `WorkspaceStore` in `wizard/src/shared/state.ts`:
- Bump `DB_VERSION` to 2
- In the `upgrade` callback, call `migrateWorkspace()` for v1→v2
- In `load()`, after loading, detect stale deployments: if any
  `InfraConfig` has `status === 'deploying'`, transition `running`
  steps to `'error'` and set status to `'error'`
- Add `getInfraReferences(infraId)` method

- [ ] **Step 6: Update secrets-manager.ts**

Change `getRequiredSecrets(topology)` to
`getRequiredSecrets(topology, workspace)`. The method resolves
`BackendRef.infraId` → `InfraConfig` via
`workspace.infrastructure.find()` and reads
`infra.config['token-secret']`.

- [ ] **Step 7: Run all tests**

Run: `npx vitest run`
Expected: PASS (all tests including existing ones adapted to new types)

- [ ] **Step 8: Commit**

```bash
git add wizard/src/shared/migration.ts wizard/src/shared/migration.test.ts
git add wizard/src/shared/state.ts wizard/src/github/secrets-manager.ts
git commit -m "feat(#47): workspace migration v1→v2 and secrets from InfraConfig

Migrates BackendRef inline config to InfraConfig pointers.
Converts buildConfig camelCase to kebab-case.
Detects stale deployments on load.
SecretsManager resolves through InfraConfig.

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 3: UI — Components and wizard integration

After this batch: the wizard renders schema-driven forms for all
backends and build config. The infrastructure sidebar is populated.
Deploy progress UI is functional.

### Task 6: Deploy progress and backend config components

**Files:**
- Create: `wizard/src/config/deploy-progress.ts`
- Create: `wizard/src/config/backend-config.ts`
- Create: `wizard/src/config/deploy-progress.test.ts`

**Interfaces:**
- Consumes: `DeployStep`, `DeployStepStatus`, `DeployProvider` from
  deploy-types.ts (Task 1); `RuntimeMode` from types.ts
- Produces: `<deploy-progress>` and `<backend-config>` Lit components

- [ ] **Step 1: Write deploy-progress component test**

Test that the component renders step items with correct statuses,
emits `step-retry` and `step-done` events, and shows shell commands
with copy buttons in browser mode.

- [ ] **Step 2: Implement deploy-progress.ts**

A Lit component rendering a list of deploy steps. Each step shows
an icon (✓/●/○/✗), name, and status. Failed steps show Retry/Skip
buttons. Shell steps in browser mode show the command with a copy
button and a "Done" confirmation button.

- [ ] **Step 3: Implement backend-config.ts**

A Lit component composing `schema-form` (from pages) and
`deploy-progress`. Props: `category`, `schema`, `config`,
`deployProvider?`, `runtimeMode`. Emits `config-changed` and
`deploy-requested` events.

- [ ] **Step 4: Run tests**

Run: `npx vitest run src/config/deploy-progress.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/config/deploy-progress.ts wizard/src/config/backend-config.ts
git add wizard/src/config/deploy-progress.test.ts
git commit -m "feat(#47): deploy progress and backend config UI components

<deploy-progress> renders step-by-step deployment workflow.
<backend-config> composes schema-form + deploy progress.

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 7: Wizard sub-steps, build config replacement, infrastructure sidebar

**Files:**
- Modify: `wizard/src/config/build-config.ts` (replace contents)
- Modify: `wizard/src/wizard/wizard-steps.ts`
- Modify: `wizard/src/wizard/setup-wizard.ts`
- Create: `wizard/src/config/infra-list.ts`
- Create: `wizard/src/config/infra-detail.ts`
- Modify: `wizard/src/sidebar/infra-list.ts` (was stub)
- Modify: `wizard/src/app-shell.ts` (add infra route)

**Interfaces:**
- Consumes: `<backend-config>` from Task 6, manifest schemas from
  Task 3, `WorkspaceStore` from Task 5
- Produces: Updated wizard step 4 with sub-steps, populated
  infrastructure sidebar, infra detail view

- [ ] **Step 1: Replace build-config.ts with schema-driven form**

Replace the hand-coded `<build-config-editor>` with a component that
renders two `schema-form` instances: base build schema (from manifest)
and provider `oneOf` schema (from manifest). The component reads
schemas from the imported manifest and passes them to `schema-form`.

- [ ] **Step 2: Update wizard-steps.ts for sub-steps**

The step 4 "Configure" becomes a parent with sub-steps: Build Config,
Dashboard, Publish, Events, Storage, Counter, Secrets. Each sub-step
renders a `<backend-config>` component with the appropriate composed
schema from the manifest.

- [ ] **Step 3: Update setup-wizard.ts**

Wire the sub-steps into the wizard flow. Each backend sub-step
creates/updates an `InfraConfig` in the workspace and links it via
`BackendRef` to the active topology.

- [ ] **Step 4: Implement infra-list.ts and infra-detail.ts**

`<infra-list>` renders the infrastructure sidebar section — lists
configured `InfraConfig` instances with status badges. Clicking
an item navigates to `#/infra/{id}`.

`<infra-detail>` renders the `<backend-config>` component for a
selected infrastructure instance, pre-filled with its current config.

- [ ] **Step 5: Update app-shell.ts for infra routing**

Add `#/infra/{id}` route to the app shell. Wire the sidebar's
Infrastructure section to use `<infra-list>` instead of the
"Coming soon" placeholder.

- [ ] **Step 6: Manual test the wizard flow**

Start the dev server (`npm start`), walk through the wizard,
verify that:
- Build config shows base + provider-specific fields
- Switching provider shows/hides provider-specific fields
- Backend sub-steps show the correct form per implementation
- Selecting "none" shows empty form
- Infrastructure sidebar lists configured backends

- [ ] **Step 7: Commit**

```bash
git add wizard/src/config/build-config.ts wizard/src/config/infra-list.ts
git add wizard/src/config/infra-detail.ts wizard/src/wizard/wizard-steps.ts
git add wizard/src/wizard/setup-wizard.ts wizard/src/sidebar/infra-list.ts
git add wizard/src/app-shell.ts
git commit -m "feat(#47): schema-driven wizard sub-steps and infrastructure sidebar

Wizard step 4 split into backend sub-steps with schema-form.
Infrastructure sidebar populated from InfraConfig instances.
Replaces hard-coded build-config-editor.

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 4: Deploy providers

After this batch: backends with deployable infrastructure have
functional deploy providers. The wizard can drive Cloudflare Worker
deployment, R2 Worker deployment, and Turso database creation.

### Task 8: Deploy providers — Cloudflare, R2, Turso

**Files:**
- Create: `scripts/backends/dashboard/cloudflare/deploy.ts`
- Create: `scripts/backends/publish/r2/deploy.ts`
- Create: `scripts/backends/storage/turso/deploy.ts`
- Create: `wizard/src/config/deploy-providers.test.ts`

**Interfaces:**
- Consumes: `DeployProvider` interface from deploy-types.ts (Task 1)
- Produces: Three `DeployProvider` implementations

- [ ] **Step 1: Write deploy provider tests**

Test that each provider returns correct steps, reports prerequisites,
and that `execute()` and `verify()` accept the correct parameters.
Mock HTTP calls for unit tests.

- [ ] **Step 2: Implement Cloudflare dashboard deploy provider**

Steps: check wrangler auth, create KV namespace, deploy Worker,
generate write token, verify endpoint. Each step is idempotent.
Context passes `kvNamespaceId` from create-KV to deploy-Worker.

- [ ] **Step 3: Implement R2 publish deploy provider**

Steps: deploy R2 Worker, verify endpoint. Simpler than Cloudflare
(no KV namespace needed).

- [ ] **Step 4: Implement Turso storage deploy provider**

Steps: create Turso database, get auth token, verify endpoint.
Context passes `databaseUrl` from create to verify. Includes
capacity estimate data for the storage sub-step panel.

- [ ] **Step 5: Run tests**

Run: `npx vitest run src/config/deploy-providers.test.ts`
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/deploy.ts
git add scripts/backends/publish/r2/deploy.ts
git add scripts/backends/storage/turso/deploy.ts
git add wizard/src/config/deploy-providers.test.ts
git commit -m "feat(#47): deploy providers for Cloudflare, R2, and Turso

Idempotent step-by-step deployment with context accumulation.
Browser mode shows shell commands with copy buttons.

Refs #47

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## References

- `docs/specs/issue-51-setup-wizard/2026-12-09-backend-config-deploy-design.md` — design spec
- `wizard/src/shared/types.ts` — existing data model types
- `wizard/src/shared/yaml-generator.ts` — existing YAML generation (lines 40-89: generateOverunityYaml, lines 155-193: parseOverunityYaml)
- `wizard/src/shared/state.ts` — existing IndexedDB store
- `wizard/src/config/build-config.ts` — existing hard-coded form (to be replaced)
- `wizard/src/github/secrets-manager.ts` — existing secrets resolution (lines 25-42)
- `wizard/src/wizard/wizard-steps.ts` — existing step definitions
- `wizard/webpack.config.js` — existing webpack config
- `scripts/backends/dashboard/INTERFACE.md` — dashboard backend contract
- `scripts/backends/publish/INTERFACE.md` — publish backend contract
- `scripts/backends/storage/INTERFACE.md` — storage backend contract
- `docs/configuration.md` — overunity.yaml reference
- GitHub #47 — focal issue
- GitHub #45 — core UI dependency
