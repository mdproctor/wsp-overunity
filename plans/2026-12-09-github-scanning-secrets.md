# GitHub Org Scanning & Secrets Automation — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** Brainstorming design approved 2026-12-09 (chat-based, no doc)
**Focal issue:** #46 — GitHub org scanning and build tool detection
**Issue group:** #46 (part of epic #51)

**Goal:** Replace the wizard's manual repo input with GitHub API-driven
org scanning, build tool detection, dependency parsing, and secrets
distribution. PAT-based auth, standalone TypeScript, no casehub deps.

**Architecture:** New `wizard/src/github/` module with a fetch-based
GitHub API client. Enhances existing wizard steps (Connect, Repos, Apply)
without changing the overall wizard flow. Existing `parseMavenDeps` and
`parseNpmDeps` from `auto-suggest.ts` are reused; Gradle parser added.

**Tech Stack:** TypeScript, fetch API (browser-native), libsodium-wrappers
(for GitHub secret encryption), vitest.

## Global Constraints

- No external HTTP libraries — browser `fetch` only
- PAT stored in memory only, never persisted to IndexedDB
- GitHub API v3 (REST), not GraphQL — simpler, fewer permissions
- Rate limit: 5000 req/hr with token (ample for org scanning)
- Secret encryption requires libsodium (GitHub Actions secrets API
  requires NaCl sealed-box encryption)

---

## Batch 1: GitHub API Client & Build Tool Detection

Pure TypeScript with no DOM dependencies. Fully testable with vitest.
After this batch: the GitHub client can list repos, read files, and
detect build tools.

### Task 1: GitHub API client

**Files:**
- Create: `wizard/src/github/github-client.ts`
- Test: `wizard/src/github/github-client.test.ts`

**Interfaces:**
- Produces: `GitHubClient` class with
  `listOrgRepos(org: string): Promise<GitHubRepo[]>`,
  `getFileContent(owner: string, repo: string, path: string): Promise<string | null>`,
  `fileExists(owner: string, repo: string, path: string): Promise<boolean>`,
  `validateToken(): Promise<TokenInfo>`,
  `GitHubRepo { name, full_name, default_branch, language, topics }`,
  `TokenInfo { login, scopes }`

- [ ] **Step 1: Write tests for GitHub client**

```typescript
// wizard/src/github/github-client.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { GitHubClient, type GitHubRepo } from './github-client.js';

const mockFetch = vi.fn();
vi.stubGlobal('fetch', mockFetch);

function jsonResponse(body: unknown, status = 200, headers: Record<string, string> = {}) {
  return { ok: status >= 200 && status < 300, status, json: () => Promise.resolve(body),
    text: () => Promise.resolve(JSON.stringify(body)),
    headers: new Headers(headers) };
}

describe('GitHubClient', () => {
  let client: GitHubClient;

  beforeEach(() => {
    client = new GitHubClient('ghp_test_token');
    mockFetch.mockReset();
  });

  it('validates token and returns login + scopes', async () => {
    mockFetch.mockResolvedValueOnce(jsonResponse(
      { login: 'mdproctor' }, 200,
      { 'x-oauth-scopes': 'repo, admin:org' }
    ));
    const info = await client.validateToken();
    expect(info.login).toBe('mdproctor');
    expect(info.scopes).toContain('repo');
  });

  it('rejects invalid token', async () => {
    mockFetch.mockResolvedValueOnce(jsonResponse({ message: 'Bad credentials' }, 401));
    await expect(client.validateToken()).rejects.toThrow(/401/);
  });

  it('lists org repos with pagination', async () => {
    const page1: Partial<GitHubRepo>[] = [{ name: 'engine', full_name: 'myorg/engine' }];
    const page2: Partial<GitHubRepo>[] = [{ name: 'work', full_name: 'myorg/work' }];
    mockFetch
      .mockResolvedValueOnce(jsonResponse(page1, 200, {
        link: '<https://api.github.com/orgs/myorg/repos?page=2>; rel="next"'
      }))
      .mockResolvedValueOnce(jsonResponse(page2, 200));
    const repos = await client.listOrgRepos('myorg');
    expect(repos).toHaveLength(2);
    expect(repos[0].name).toBe('engine');
    expect(repos[1].name).toBe('work');
  });

  it('reads file content via Contents API', async () => {
    mockFetch.mockResolvedValueOnce(jsonResponse({
      content: btoa('hello world'), encoding: 'base64'
    }));
    const content = await client.getFileContent('myorg', 'engine', 'pom.xml');
    expect(content).toBe('hello world');
  });

  it('returns null for missing file', async () => {
    mockFetch.mockResolvedValueOnce(jsonResponse({ message: 'Not Found' }, 404));
    const content = await client.getFileContent('myorg', 'engine', 'missing.txt');
    expect(content).toBeNull();
  });

  it('checks file existence', async () => {
    mockFetch
      .mockResolvedValueOnce(jsonResponse({}, 200))
      .mockResolvedValueOnce(jsonResponse({}, 404));
    expect(await client.fileExists('myorg', 'engine', 'pom.xml')).toBe(true);
    expect(await client.fileExists('myorg', 'engine', 'Cargo.toml')).toBe(false);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/github/github-client.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement GitHubClient**

```typescript
// wizard/src/github/github-client.ts

export interface GitHubRepo {
  name: string;
  full_name: string;
  default_branch: string;
  language: string | null;
  topics: string[];
}

export interface TokenInfo {
  login: string;
  scopes: string[];
}

const LINK_NEXT = /<([^>]+)>;\s*rel="next"/;

export class GitHubClient {
  private token: string;
  private baseUrl = 'https://api.github.com';

  constructor(token: string) {
    this.token = token;
  }

  async validateToken(): Promise<TokenInfo> {
    const res = await this.get('/user');
    const body = await res.json();
    const scopes = (res.headers.get('x-oauth-scopes') ?? '')
      .split(',').map(s => s.trim()).filter(Boolean);
    return { login: body.login, scopes };
  }

  async listOrgRepos(org: string): Promise<GitHubRepo[]> {
    const repos: GitHubRepo[] = [];
    let url: string | null = `/orgs/${org}/repos?per_page=100&type=all`;
    while (url) {
      const res = await this.get(url);
      const page = await res.json() as GitHubRepo[];
      repos.push(...page);
      const link = res.headers.get('link');
      const match = link ? LINK_NEXT.exec(link) : null;
      url = match ? match[1].replace(this.baseUrl, '') : null;
    }
    return repos;
  }

  async getFileContent(owner: string, repo: string, path: string): Promise<string | null> {
    try {
      const res = await this.get(`/repos/${owner}/${repo}/contents/${path}`);
      if (res.status === 404) return null;
      const body = await res.json();
      if (body.encoding === 'base64' && body.content) {
        return atob(body.content.replace(/\n/g, ''));
      }
      return body.content ?? null;
    } catch {
      return null;
    }
  }

  async fileExists(owner: string, repo: string, path: string): Promise<boolean> {
    try {
      const res = await fetch(`${this.baseUrl}/repos/${owner}/${repo}/contents/${path}`, {
        method: 'HEAD',
        headers: this.headers(),
      });
      return res.ok;
    } catch {
      return false;
    }
  }

  private async get(url: string): Promise<Response> {
    const fullUrl = url.startsWith('http') ? url : `${this.baseUrl}${url}`;
    const res = await fetch(fullUrl, { headers: this.headers() });
    if (!res.ok && res.status !== 404) {
      throw new Error(`GitHub API error: ${res.status} ${await res.text()}`);
    }
    return res;
  }

  private headers(): Record<string, string> {
    return {
      'Authorization': `Bearer ${this.token}`,
      'Accept': 'application/vnd.github+json',
      'X-GitHub-Api-Version': '2022-11-28',
    };
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/github/github-client.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/github/
git commit -m "feat(#46): add GitHub API client with token validation and pagination Refs #46"
```

### Task 2: Org scanner — build tool detection and dependency extraction

**Files:**
- Create: `wizard/src/github/org-scanner.ts`
- Test: `wizard/src/github/org-scanner.test.ts`

**Interfaces:**
- Consumes: `GitHubClient`, `GitHubRepo` from `github-client.ts`,
  `parseMavenDeps`, `parseNpmDeps`, `DepEdge` from `auto-suggest.ts`,
  `createRepoEntry` from `types.ts`
- Produces: `OrgScanner` class with
  `scanOrg(org: string): Promise<ScannedRepo[]>`,
  `scanDependencies(repos: ScannedRepo[]): Promise<DepEdge[]>`,
  `ScannedRepo { name, fullName, provider, selected, language }`,
  `parseGradleDeps(settingsGradle: string, repoName: string, knownRepos: Set<string>): DepEdge[]`

- [ ] **Step 1: Write tests for org scanner**

```typescript
// wizard/src/github/org-scanner.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { OrgScanner, type ScannedRepo, parseGradleDeps } from './org-scanner.js';
import type { GitHubClient, GitHubRepo } from './github-client.js';
import type { DepEdge } from '../topology/auto-suggest.js';

function mockClient(overrides: Partial<GitHubClient> = {}): GitHubClient {
  return {
    validateToken: vi.fn(),
    listOrgRepos: vi.fn().mockResolvedValue([]),
    getFileContent: vi.fn().mockResolvedValue(null),
    fileExists: vi.fn().mockResolvedValue(false),
    ...overrides,
  } as unknown as GitHubClient;
}

describe('OrgScanner', () => {
  it('detects maven repos', async () => {
    const client = mockClient({
      listOrgRepos: vi.fn().mockResolvedValue([
        { name: 'engine', full_name: 'myorg/engine', default_branch: 'main', language: 'Java', topics: [] },
      ] as GitHubRepo[]),
      fileExists: vi.fn().mockImplementation((_o: string, _r: string, path: string) =>
        Promise.resolve(path === 'pom.xml')),
    });
    const scanner = new OrgScanner(client);
    const repos = await scanner.scanOrg('myorg');
    expect(repos).toHaveLength(1);
    expect(repos[0].provider).toBe('maven');
  });

  it('detects npm repos', async () => {
    const client = mockClient({
      listOrgRepos: vi.fn().mockResolvedValue([
        { name: 'chat-app', full_name: 'myorg/chat-app', default_branch: 'main', language: 'TypeScript', topics: [] },
      ] as GitHubRepo[]),
      fileExists: vi.fn().mockImplementation((_o: string, _r: string, path: string) =>
        Promise.resolve(path === 'package.json')),
    });
    const scanner = new OrgScanner(client);
    const repos = await scanner.scanOrg('myorg');
    expect(repos[0].provider).toBe('npm');
  });

  it('detects gradle repos', async () => {
    const client = mockClient({
      listOrgRepos: vi.fn().mockResolvedValue([
        { name: 'android-app', full_name: 'myorg/android-app', default_branch: 'main', language: 'Kotlin', topics: [] },
      ] as GitHubRepo[]),
      fileExists: vi.fn().mockImplementation((_o: string, _r: string, path: string) =>
        Promise.resolve(path === 'build.gradle' || path === 'build.gradle.kts')),
    });
    const scanner = new OrgScanner(client);
    const repos = await scanner.scanOrg('myorg');
    expect(repos[0].provider).toBe('gradle');
  });

  it('falls back to custom for unknown repos', async () => {
    const client = mockClient({
      listOrgRepos: vi.fn().mockResolvedValue([
        { name: 'scripts', full_name: 'myorg/scripts', default_branch: 'main', language: null, topics: [] },
      ] as GitHubRepo[]),
      fileExists: vi.fn().mockResolvedValue(false),
    });
    const scanner = new OrgScanner(client);
    const repos = await scanner.scanOrg('myorg');
    expect(repos[0].provider).toBe('custom');
  });

  it('scans maven dependencies', async () => {
    const pomContent = `<project>
      <artifactId>engine</artifactId>
      <dependencies>
        <dependency>
          <groupId>io.casehub</groupId>
          <artifactId>platform</artifactId>
        </dependency>
      </dependencies>
    </project>`;
    const client = mockClient({
      getFileContent: vi.fn().mockImplementation((_o: string, repo: string, path: string) => {
        if (repo === 'engine' && path === 'pom.xml') return Promise.resolve(pomContent);
        return Promise.resolve(null);
      }),
    });
    const scanner = new OrgScanner(client);
    const repos: ScannedRepo[] = [
      { name: 'platform', fullName: 'myorg/platform', provider: 'maven', selected: true, language: 'Java' },
      { name: 'engine', fullName: 'myorg/engine', provider: 'maven', selected: true, language: 'Java' },
    ];
    const edges = await scanner.scanDependencies(repos);
    expect(edges).toHaveLength(1);
    expect(edges[0]).toEqual({ from: 'engine', to: 'platform' });
  });
});

describe('parseGradleDeps', () => {
  it('parses settings.gradle include directives', () => {
    const settings = `
      rootProject.name = 'my-app'
      include 'core'
      include 'api'
      include 'worker'
    `;
    const known = new Set(['core', 'api', 'worker', 'my-app']);
    const edges = parseGradleDeps(settings, 'my-app', known);
    expect(edges).toHaveLength(3);
    expect(edges[0]).toEqual({ from: 'my-app', to: 'core' });
  });

  it('ignores unknown modules', () => {
    const settings = `include 'core', 'external-lib'`;
    const known = new Set(['core', 'my-app']);
    const edges = parseGradleDeps(settings, 'my-app', known);
    expect(edges).toHaveLength(1);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/github/org-scanner.test.ts`
Expected: FAIL — module not found

- [ ] **Step 3: Implement OrgScanner and parseGradleDeps**

```typescript
// wizard/src/github/org-scanner.ts
import type { GitHubClient, GitHubRepo } from './github-client.js';
import { parseMavenDeps, parseNpmDeps, type DepEdge } from '../topology/auto-suggest.js';

export interface ScannedRepo {
  name: string;
  fullName: string;
  provider: string;
  selected: boolean;
  language: string | null;
}

interface BuildSignature {
  file: string;
  provider: string;
}

const BUILD_SIGNATURES: BuildSignature[] = [
  { file: 'pom.xml', provider: 'maven' },
  { file: 'build.gradle', provider: 'gradle' },
  { file: 'build.gradle.kts', provider: 'gradle' },
  { file: 'package.json', provider: 'npm' },
  { file: 'Cargo.toml', provider: 'rust' },
];

export class OrgScanner {
  constructor(private client: GitHubClient) {}

  async scanOrg(org: string): Promise<ScannedRepo[]> {
    const ghRepos = await this.client.listOrgRepos(org);
    const results: ScannedRepo[] = [];
    for (const repo of ghRepos) {
      const provider = await this.detectBuildTool(org, repo.name);
      results.push({
        name: repo.name,
        fullName: repo.full_name,
        provider,
        selected: provider !== 'custom',
        language: repo.language,
      });
    }
    return results;
  }

  private async detectBuildTool(owner: string, repo: string): Promise<string> {
    const checks = BUILD_SIGNATURES.map(sig =>
      this.client.fileExists(owner, repo, sig.file).then(exists => exists ? sig.provider : null)
    );
    const results = await Promise.all(checks);
    return results.find(r => r !== null) ?? 'custom';
  }

  async scanDependencies(repos: ScannedRepo[]): Promise<DepEdge[]> {
    const knownRepos = new Set(repos.filter(r => r.selected).map(r => r.name));
    const edges: DepEdge[] = [];
    for (const repo of repos) {
      if (!repo.selected) continue;
      const [owner] = repo.fullName.split('/');
      const repoEdges = await this.scanRepoDeps(owner, repo.name, repo.provider, knownRepos);
      edges.push(...repoEdges);
    }
    return edges;
  }

  private async scanRepoDeps(owner: string, repo: string, provider: string, knownRepos: Set<string>): Promise<DepEdge[]> {
    switch (provider) {
      case 'maven': {
        const pom = await this.client.getFileContent(owner, repo, 'pom.xml');
        return pom ? parseMavenDeps(pom, repo, knownRepos) : [];
      }
      case 'npm': {
        const pkg = await this.client.getFileContent(owner, repo, 'package.json');
        return pkg ? parseNpmDeps(pkg, repo, knownRepos) : [];
      }
      case 'gradle': {
        const settings = await this.client.getFileContent(owner, repo, 'settings.gradle')
          ?? await this.client.getFileContent(owner, repo, 'settings.gradle.kts');
        return settings ? parseGradleDeps(settings, repo, knownRepos) : [];
      }
      default:
        return [];
    }
  }
}

export function parseGradleDeps(settingsGradle: string, repoName: string, knownRepos: Set<string>): DepEdge[] {
  const edges: DepEdge[] = [];
  const includeRegex = /include\s+['"]([^'"]+)['"]/g;
  let match;
  while ((match = includeRegex.exec(settingsGradle)) !== null) {
    const module = match[1].replace(/^:/, '');
    if (knownRepos.has(module) && module !== repoName) {
      edges.push({ from: repoName, to: module });
    }
  }
  return edges;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/github/org-scanner.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add wizard/src/github/
git commit -m "feat(#46): add org scanner with build tool detection and dep parsing Refs #46"
```

---

## Batch 2: Secrets Manager & Token Encryption

After this batch: secrets can be encrypted and distributed to repos
via the GitHub API. Pure TypeScript, fully testable.

### Task 3: Secrets manager

**Files:**
- Create: `wizard/src/github/secrets-manager.ts`
- Test: `wizard/src/github/secrets-manager.test.ts`

**Interfaces:**
- Consumes: `GitHubClient` from `github-client.ts`
- Produces: `SecretsManager` class with
  `getRequiredSecrets(topology: Topology): SecretRequirement[]`,
  `distributeSecret(org: string, repos: string[], name: string, value: string): Promise<DistributeResult>`,
  `SecretRequirement { name, description, scope, repos }`,
  `DistributeResult { successes, failures }`

Note: GitHub's secrets API requires NaCl sealed-box encryption.
Add `libsodium-wrappers` to wizard/package.json devDependencies
(it's a pure JS implementation, no native deps). For testing, mock
the encryption — the GitHub API shape is what matters.

- [ ] **Step 1: Add libsodium-wrappers dependency**

```bash
cd wizard && npm install libsodium-wrappers
npm install --save-dev @types/libsodium-wrappers
```

- [ ] **Step 2: Write tests for secrets manager**

```typescript
// wizard/src/github/secrets-manager.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { SecretsManager, type SecretRequirement } from './secrets-manager.js';
import { createTopology, type Topology } from '../shared/types.js';
import type { GitHubClient } from './github-client.js';

function mockClient(): GitHubClient {
  return {
    validateToken: vi.fn(),
    listOrgRepos: vi.fn(),
    getFileContent: vi.fn(),
    fileExists: vi.fn(),
    getRepoPublicKey: vi.fn().mockResolvedValue({ key_id: 'key-1', key: btoa('fake-public-key') }),
    setRepoSecret: vi.fn().mockResolvedValue(undefined),
  } as unknown as GitHubClient;
}

describe('SecretsManager', () => {
  it('identifies GH_PAT as required for any topology', () => {
    const t = createTopology({ name: 'test', org: 'myorg' });
    t.repos = [
      { id: '1', name: 'engine', provider: 'maven', appearances: [{ levelId: 'L0' }] },
      { id: '2', name: 'work', provider: 'maven', appearances: [{ levelId: 'L1' }] },
    ];
    const mgr = new SecretsManager(mockClient());
    const secrets = mgr.getRequiredSecrets(t);
    expect(secrets.some(s => s.name === 'GH_PAT')).toBe(true);
    expect(secrets.find(s => s.name === 'GH_PAT')!.repos).toEqual(['engine', 'work']);
  });

  it('identifies DASHBOARD_TOKEN when dashboard backend configured', () => {
    const t = createTopology({ name: 'test', org: 'myorg' });
    t.repos = [{ id: '1', name: 'engine', provider: 'maven', appearances: [{ levelId: 'L0' }] }];
    t.backendRefs = [{ type: 'dashboard', config: { backend: 'cloudflare', tokenSecret: 'CI_DASHBOARD_TOKEN' } }];
    const mgr = new SecretsManager(mockClient());
    const secrets = mgr.getRequiredSecrets(t);
    expect(secrets.some(s => s.name === 'CI_DASHBOARD_TOKEN')).toBe(true);
  });

  it('distributes a secret to multiple repos', async () => {
    const client = mockClient();
    const mgr = new SecretsManager(client);
    const result = await mgr.distributeSecret('myorg', ['engine', 'work'], 'GH_PAT', 'ghp_abc123');
    expect(result.successes).toEqual(['engine', 'work']);
    expect(result.failures).toEqual([]);
    expect(client.setRepoSecret).toHaveBeenCalledTimes(2);
  });

  it('reports per-repo failures', async () => {
    const client = mockClient();
    (client.setRepoSecret as ReturnType<typeof vi.fn>)
      .mockResolvedValueOnce(undefined)
      .mockRejectedValueOnce(new Error('403 Forbidden'));
    const mgr = new SecretsManager(client);
    const result = await mgr.distributeSecret('myorg', ['engine', 'work'], 'GH_PAT', 'ghp_abc123');
    expect(result.successes).toEqual(['engine']);
    expect(result.failures).toHaveLength(1);
    expect(result.failures[0].repo).toBe('work');
  });
});
```

- [ ] **Step 3: Run test to verify it fails**

Run: `cd wizard && npx vitest run src/github/secrets-manager.test.ts`
Expected: FAIL — module not found

- [ ] **Step 4: Extend GitHubClient with secret methods**

Add `getRepoPublicKey` and `setRepoSecret` to `github-client.ts`:

```typescript
// Add to GitHubClient class:

async getRepoPublicKey(owner: string, repo: string): Promise<{ key_id: string; key: string }> {
  const res = await this.get(`/repos/${owner}/${repo}/actions/secrets/public-key`);
  return res.json();
}

async setRepoSecret(owner: string, repo: string, name: string, encryptedValue: string, keyId: string): Promise<void> {
  const url = `${this.baseUrl}/repos/${owner}/${repo}/actions/secrets/${name}`;
  const res = await fetch(url, {
    method: 'PUT',
    headers: { ...this.headers(), 'Content-Type': 'application/json' },
    body: JSON.stringify({ encrypted_value: encryptedValue, key_id: keyId }),
  });
  if (!res.ok) throw new Error(`GitHub API error: ${res.status} ${await res.text()}`);
}
```

- [ ] **Step 5: Implement SecretsManager**

```typescript
// wizard/src/github/secrets-manager.ts
import type { GitHubClient } from './github-client.js';
import type { Topology } from '../shared/types.js';
import sodium from 'libsodium-wrappers';

export interface SecretRequirement {
  name: string;
  description: string;
  scope: 'all-repos' | 'caller-repo';
  repos: string[];
}

export interface SecretFailure {
  repo: string;
  error: string;
}

export interface DistributeResult {
  successes: string[];
  failures: SecretFailure[];
}

export class SecretsManager {
  constructor(private client: GitHubClient) {}

  getRequiredSecrets(topology: Topology): SecretRequirement[] {
    const allRepos = topology.repos.map(r => r.name);
    const secrets: SecretRequirement[] = [
      { name: 'GH_PAT', description: 'Personal Access Token with repo scope for cross-repo dispatch',
        scope: 'all-repos', repos: allRepos },
    ];
    for (const ref of topology.backendRefs) {
      const tokenKey = ref.config.tokenSecret || ref.config['token-secret'];
      if (tokenKey) {
        secrets.push({
          name: tokenKey,
          description: `Auth token for ${ref.type} backend (${ref.config.backend ?? ref.config.target ?? 'unknown'})`,
          scope: 'caller-repo', repos: allRepos.slice(0, 1),
        });
      }
    }
    return secrets;
  }

  async distributeSecret(org: string, repos: string[], name: string, value: string): Promise<DistributeResult> {
    await sodium.ready;
    const successes: string[] = [];
    const failures: SecretFailure[] = [];
    for (const repo of repos) {
      try {
        const { key_id, key } = await this.client.getRepoPublicKey(org, repo);
        const encrypted = this.encrypt(value, key);
        await this.client.setRepoSecret(org, repo, name, encrypted, key_id);
        successes.push(repo);
      } catch (err) {
        failures.push({ repo, error: err instanceof Error ? err.message : String(err) });
      }
    }
    return { successes, failures };
  }

  private encrypt(value: string, publicKeyBase64: string): string {
    const publicKey = sodium.from_base64(publicKeyBase64, sodium.base64_variants.ORIGINAL);
    const messageBytes = sodium.from_string(value);
    const encrypted = sodium.crypto_box_seal(messageBytes, publicKey);
    return sodium.to_base64(encrypted, sodium.base64_variants.ORIGINAL);
  }
}
```

- [ ] **Step 6: Run test to verify it passes**

Run: `cd wizard && npx vitest run src/github/secrets-manager.test.ts`
Expected: PASS

- [ ] **Step 7: Commit**

```bash
git add wizard/src/github/
git commit -m "feat(#46): add secrets manager with encrypted distribution Refs #46"
```

---

## Batch 3: Wire Into Wizard Steps

After this batch: the wizard Connect step validates PAT + scopes,
Repos step auto-scans with build tool badges, Apply step distributes
secrets. Full end-to-end wizard flow enhanced.

### Task 4: Enhanced wizard steps — Connect, Repos, Apply

**Files:**
- Modify: `wizard/src/wizard/setup-wizard.ts`
- Create: `wizard/src/wizard/repo-selector.ts`
- Create: `wizard/src/wizard/secrets-setup.ts`

**Interfaces:**
- Consumes: `GitHubClient` from `github-client.ts`,
  `OrgScanner`, `ScannedRepo` from `org-scanner.ts`,
  `SecretsManager` from `secrets-manager.ts`,
  `autoSuggest`, `DepEdge` from `auto-suggest.ts`
- Produces: `<repo-selector>` element with `repos` property emitting
  `repos-changed`, `<secrets-setup>` element with `topology` property

- [ ] **Step 1: Create repo-selector component**

```typescript
// wizard/src/wizard/repo-selector.ts
import { LitElement, html, css } from 'lit';
import { customElement, property } from 'lit/decorators.js';
import type { ScannedRepo } from '../github/org-scanner.js';

@customElement('repo-selector')
export class RepoSelector extends LitElement {
  @property({ attribute: false }) repos: ScannedRepo[] = [];
  @property({ type: Boolean }) loading = false;

  static override styles = css`
    :host { display: block; }
    .repo-list { margin-top: 8px; }
    .repo-row { display: flex; align-items: center; gap: 8px; padding: 6px 8px;
      border-radius: 4px; margin-bottom: 2px; }
    .repo-row:hover { background: var(--surface2, #1c2128); }
    .repo-name { flex: 1; font-size: 12px; }
    .provider-badge { font-size: 9px; padding: 2px 6px; border-radius: 8px;
      background: rgba(59,130,246,0.15); color: var(--blue); text-transform: uppercase; }
    .language { font-size: 10px; color: var(--muted); }
    .loading { text-align: center; padding: 20px; color: var(--muted); font-size: 12px; }
    input[type="checkbox"] { accent-color: var(--blue); }
  `;

  private toggle(index: number) {
    const updated = [...this.repos];
    updated[index] = { ...updated[index], selected: !updated[index].selected };
    this.repos = updated;
    this.dispatchEvent(new CustomEvent('repos-changed', {
      detail: { repos: updated }, bubbles: true, composed: true,
    }));
  }

  override render() {
    if (this.loading) return html`<div class="loading">Scanning repos...</div>`;
    if (this.repos.length === 0) return html`<div class="loading">No repos found</div>`;
    return html`
      <div class="repo-list">
        ${this.repos.map((r, i) => html`
          <div class="repo-row">
            <input type="checkbox" ?checked=${r.selected} @change=${() => this.toggle(i)}>
            <span class="repo-name">${r.name}</span>
            <span class="provider-badge">${r.provider}</span>
            ${r.language ? html`<span class="language">${r.language}</span>` : ''}
          </div>
        `)}
      </div>
    `;
  }
}
```

- [ ] **Step 2: Create secrets-setup component**

```typescript
// wizard/src/wizard/secrets-setup.ts
import { LitElement, html, css } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import type { Topology } from '../shared/types.js';
import { SecretsManager, type SecretRequirement, type DistributeResult } from '../github/secrets-manager.js';
import type { GitHubClient } from '../github/github-client.js';

@customElement('secrets-setup')
export class SecretsSetup extends LitElement {
  @property({ attribute: false }) topology!: Topology;
  @property({ attribute: false }) client!: GitHubClient;
  @state() private requirements: SecretRequirement[] = [];
  @state() private values: Record<string, string> = {};
  @state() private results: Record<string, DistributeResult> = {};
  @state() private distributing = false;

  static override styles = css`
    :host { display: block; }
    .secret-row { margin-bottom: 16px; padding: 12px; background: var(--surface);
      border: 1px solid var(--border); border-radius: 8px; }
    .secret-name { font-size: 12px; font-weight: 600; margin-bottom: 4px; }
    .secret-desc { font-size: 10px; color: var(--muted); margin-bottom: 8px; }
    .secret-input { width: 100%; padding: 6px; font-size: 11px; font-family: inherit;
      background: var(--surface2, #1c2128); border: 1px solid var(--border);
      border-radius: 4px; color: var(--text); }
    .secret-repos { font-size: 9px; color: var(--muted); margin-top: 4px; }
    .result { font-size: 10px; margin-top: 4px; }
    .result.success { color: var(--green); }
    .result.failure { color: var(--red); }
    .distribute-btn { padding: 8px 16px; border-radius: 4px; font-size: 12px;
      cursor: pointer; border: 1px solid var(--green); background: transparent;
      color: var(--green); margin-top: 12px; }
    .distribute-btn:hover { background: rgba(34,197,94,0.1); }
    .distribute-btn:disabled { opacity: 0.5; cursor: not-allowed; }
    .link { font-size: 10px; color: var(--blue); text-decoration: underline; cursor: pointer; }
  `;

  override willUpdate(changed: Map<string, unknown>) {
    if (changed.has('topology') && this.topology) {
      const mgr = new SecretsManager(this.client);
      this.requirements = mgr.getRequiredSecrets(this.topology);
    }
  }

  private async distribute() {
    this.distributing = true;
    const mgr = new SecretsManager(this.client);
    for (const req of this.requirements) {
      const value = this.values[req.name];
      if (!value) continue;
      const result = await mgr.distributeSecret(this.topology.org, req.repos, req.name, value);
      this.results = { ...this.results, [req.name]: result };
    }
    this.distributing = false;
  }

  override render() {
    return html`
      <p style="font-size: 11px; color: var(--muted); margin-bottom: 12px;">
        These secrets need to be set on your repos for overunity to work.
        Enter values and click Distribute to set them via the GitHub API.
      </p>
      ${this.requirements.map(req => html`
        <div class="secret-row">
          <div class="secret-name">${req.name}</div>
          <div class="secret-desc">${req.description}</div>
          <input class="secret-input" type="password" placeholder="Enter value..."
            .value=${this.values[req.name] ?? ''}
            @input=${(e: InputEvent) => { this.values = { ...this.values, [req.name]: (e.target as HTMLInputElement).value }; }}>
          <div class="secret-repos">Repos: ${req.repos.join(', ')}</div>
          ${this.results[req.name] ? this.renderResult(this.results[req.name]) : ''}
        </div>
      `)}
      <button class="distribute-btn" ?disabled=${this.distributing}
        @click=${this.distribute}>
        ${this.distributing ? 'Distributing...' : 'Distribute Secrets'}
      </button>
    `;
  }

  private renderResult(result: DistributeResult) {
    return html`
      ${result.successes.length > 0 ? html`
        <div class="result success">Set on: ${result.successes.join(', ')}</div>` : ''}
      ${result.failures.map(f => html`
        <div class="result failure">Failed on ${f.repo}: ${f.error}</div>`)}
    `;
  }
}
```

- [ ] **Step 3: Update setup-wizard to use GitHub scanning**

Replace manual text input in Connect and Repos steps, add secrets
to Apply step. Changes to `setup-wizard.ts`:

- Add `GitHubClient` and `OrgScanner` imports
- Add state: `token`, `tokenValid`, `scannedRepos`, `scanning`, `depEdges`
- Connect step: add PAT input field + validate button
- Repos step: replace textarea with `<repo-selector>`, add scan button
- Apply step: add `<secrets-setup>` component
- Wire `autoSuggest` with real `depEdges` from scanning

- [ ] **Step 4: Verify build and all tests**

Run: `cd wizard && npx vitest run && npx webpack --mode production --config webpack.config.js`
Expected: all tests PASS, build succeeds

- [ ] **Step 5: Commit**

```bash
git add wizard/src/wizard/ wizard/src/github/
git commit -m "feat(#46): wire GitHub scanning and secrets into wizard steps Refs #46"
```

---

## Batch 4: Integration Test

After this batch: end-to-end test verifying the scan → detect → parse →
suggest → secrets flow with mocked GitHub API.

### Task 5: Integration test

**Files:**
- Create: `wizard/src/github/integration.test.ts`

**Interfaces:**
- Consumes: all github/ and wizard/ modules

- [ ] **Step 1: Write integration test**

```typescript
// wizard/src/github/integration.test.ts
import { describe, it, expect, vi } from 'vitest';
import { GitHubClient } from './github-client.js';
import { OrgScanner } from './org-scanner.js';
import { SecretsManager } from './secrets-manager.js';
import { autoSuggest } from '../topology/auto-suggest.js';
import { createRepoEntry } from '../shared/types.js';

describe('end-to-end: scan → detect → parse → suggest', () => {
  it('scans org, detects build tools, parses deps, suggests levels', async () => {
    const mockFetch = vi.fn();
    vi.stubGlobal('fetch', mockFetch);

    const client = new GitHubClient('ghp_test');
    const scanner = new OrgScanner(client);

    // Mock listOrgRepos
    mockFetch.mockResolvedValueOnce({
      ok: true, status: 200, json: () => Promise.resolve([
        { name: 'platform', full_name: 'myorg/platform', default_branch: 'main', language: 'Java', topics: [] },
        { name: 'engine', full_name: 'myorg/engine', default_branch: 'main', language: 'Java', topics: [] },
        { name: 'work', full_name: 'myorg/work', default_branch: 'main', language: 'Java', topics: [] },
      ]),
      headers: new Headers(),
    });

    // Mock fileExists for build tool detection (3 repos × 5 signatures = 15 HEAD requests)
    for (let i = 0; i < 15; i++) {
      const isPom = i % 5 === 0;
      mockFetch.mockResolvedValueOnce({ ok: isPom, status: isPom ? 200 : 404, headers: new Headers() });
    }

    const repos = await scanner.scanOrg('myorg');
    expect(repos).toHaveLength(3);
    expect(repos.every(r => r.provider === 'maven')).toBe(true);

    // Mock dependency scanning
    const platformPom = '<project><artifactId>platform</artifactId></project>';
    const enginePom = `<project><artifactId>engine</artifactId>
      <dependencies><dependency><groupId>io.myorg</groupId><artifactId>platform</artifactId></dependency></dependencies>
    </project>`;
    const workPom = `<project><artifactId>work</artifactId>
      <dependencies><dependency><groupId>io.myorg</groupId><artifactId>engine</artifactId></dependency></dependencies>
    </project>`;

    mockFetch
      .mockResolvedValueOnce({ ok: true, status: 200, json: () => Promise.resolve({ content: btoa(platformPom), encoding: 'base64' }), headers: new Headers() })
      .mockResolvedValueOnce({ ok: true, status: 200, json: () => Promise.resolve({ content: btoa(enginePom), encoding: 'base64' }), headers: new Headers() })
      .mockResolvedValueOnce({ ok: true, status: 200, json: () => Promise.resolve({ content: btoa(workPom), encoding: 'base64' }), headers: new Headers() });

    const edges = await scanner.scanDependencies(repos);
    expect(edges).toHaveLength(2);

    // Auto-suggest levels from edges
    const repoEntries = repos.map(r => createRepoEntry({ name: r.name, provider: r.provider }));
    const levels = autoSuggest(repoEntries, edges);
    expect(levels).toHaveLength(3);
    expect(levels[0].stacks[0].repos).toEqual(['platform']);
    expect(levels[1].stacks[0].repos).toEqual(['engine']);
    expect(levels[2].stacks[0].repos).toEqual(['work']);
  });
});
```

- [ ] **Step 2: Run all tests**

Run: `cd wizard && npx vitest run`
Expected: all tests PASS

- [ ] **Step 3: Commit**

```bash
git add wizard/src/github/integration.test.ts
git commit -m "feat(#46): add e2e integration test for scan-detect-parse-suggest flow Refs #46"
```

---

## References

- `wizard/src/shared/types.ts` — data model (Topology, RepoEntry, BackendRef)
- `wizard/src/topology/auto-suggest.ts` — existing parseMavenDeps, parseNpmDeps, autoSuggest
- `wizard/src/wizard/setup-wizard.ts` — existing wizard component (Connect, Repos, Apply steps)
- `docs/getting-started.md:120-134` — GH_PAT secret setup procedure
- `docs/getting-started.md:394-428` — backend token-secret configuration
- GitHub REST API: repos, contents, secrets endpoints
- GitHub #46, #51
