# BUG_AUDIT_README

**Audit scope:** Every finding below is tied to a repository-relative file path and line number in `0xAdnan/openpapers repository`. Claims that lacked a specific line, contradicted the code, or depended on speculative runtime behavior were excluded. `node_modules` and `.generated` are absent, so installs/builds/tests were not executed; this is a static line-level audit.

## 1. Repository Overview

**Project:** Open Papers — a MIT-licensed, private TypeScript/React application (`package.json:1-6`). Runtime is Node `^22.19.0` (`package.json:7-9`) with ES modules (`"type": "module"`, `package.json:5`).

### Verified tech stack

| Layer | Verified versions / configuration | Evidence |
|---|---|---|
| Runtime / module system | Node `^22.19.0`; ESM (`"type": "module"`) | `package.json:5-9` |
| Language / type checking | TypeScript `^5.9.3`; target `ES2022`; `strict: true`; `moduleResolution: "Bundler"`; `allowImportingTsExtensions: true`; `noEmit: true` | `package.json:49-50`, `tsconfig.json:2-15` |
| Frontend | React `^19.2.0`, React DOM `^19.2.0`, React Router DOM `^7.9.4`, Vite `^7.1.9`, `@vitejs/plugin-react` `^5.0.4` | `package.json:32-34,46,50` |
| Backend | Express `^5.1.0`, `pg` `^8.16.3`, Zod `^4.1.12`, Helmet `^8.1.0`, Cheerio `1.2.0`, `ipaddr.js` `2.3.0`, `@vercel/functions` `^2.2.13` | `package.json:23-31` |
| Client libraries | `d3-force` `^3.0.0`, `pdfjs-dist` `6.4.299`, `lucide-react` `^0.468.0`, `@fontsource/roboto` `^5.2.8` | `package.json:22,25,29-30` |
| Tooling | `tsx` `^4.20.6` (listed under dependencies, not devDependencies), `esbuild` `^0.25.12`, `concurrently` `^9.2.1`, `@playwright/test` `^1.56.0` | `package.json:35,39,47-49` |

### NPM scripts

| Script | Command |
|---|---|
| `dev` | `concurrently -k "tsx watch server/index.ts" "vite --host 0.0.0.0"` |
| `build` | `tsc --noEmit && vite build` |
| `build:vercel` | `npm run build && node scripts/build-vercel.mjs` |
| `graph:migrate` | `node --env-file=.env --import tsx scripts/migrate-graph-jobs.ts` |
| `graph:worker` | `node --env-file=.env --import tsx server/worker.ts` |
| `start` | `tsx server/index.ts` |
| `test` | `tsx --test server/*.test.ts` |
| `test:e2e` | `playwright test` |
| `data:refresh` | `tsx scripts/refresh-data.ts` |

There is no `lint`, format, or `npm audit` script (`package.json:10-20`).

### Entry points and runtime layout

- **Backend entry:** `server/index.ts:34` exports `createApp`; `server/index.ts:276-287` starts the HTTP server when run directly.
- **Frontend entry:** `src/main.tsx:10` creates the React root and renders `App`.
- **Vercel API entry:** `api/index.mjs:3` imports `../.generated/server.mjs`, which is produced by `scripts/build-vercel.mjs:4-12` from `server/index.ts`.
- **Graph worker:** `server/worker.ts:31-52` reads `DATABASE_URL` and runs `GraphJobRunner`.
- **Research backend:** `server/research/service.ts:164` defines `ResearchService`; routes are mounted at `server/index.ts:250`.
- **Tests:** backend tests run with `tsx --test server/*.test.ts` (`package.json:17`); browser tests run with Playwright (`package.json:18`, `playwright.config.ts`).

### Data and assets

- Bundled data lives in `data/` (`featured.json`, `snapshot.json`, `manifest.json`, etc.) and `src/featured-previews.json`.
- `public/favicon.svg` exists and is referenced by `index.html:18`.
- `api/index.mjs` requires the build output `.generated/server.mjs`; that directory is not present in a fresh checkout.

### Verification limitation

`node_modules` and `.generated` are both absent. Therefore `npm ci`, `tsc --noEmit`, `npm run build:vercel`, and the test suites could not be run. All versions and behaviors above were read from the repository files, not executed.

## 2. Confirmed Bugs & Errors

### Critical

None identified. No issue met the evidence bar for Critical severity.

### Medium

#### M1 — File-backed daily quota can lose increments and exceed its limit

- **File:** `server/auth-sessions.ts:683-706`
- **Code:**
  ```ts
  const store = await this.readFileStore();
  const todayMap = store[day] ?? {};
  const current = todayMap[userId] ?? 0;
  ...
  const nextUsed = current + 1;
  ...
  await this.writeFileStore(trimmed);
  ```
- **Description:** When `DATABASE_URL` is unset, `DailyQuotaStore.consume()` reads the quota JSON, checks the per-user and global limits, and writes the file back without a lock or compare-and-swap. Two concurrent requests can read the same `current` (or the same global total), both increment, and the last writer wins. The persisted count can therefore be lower than the number of consumed messages, allowing the configured per-user or global limit to be exceeded. The PostgreSQL path uses an atomic `INSERT ... ON CONFLICT ... DO UPDATE ... WHERE used_count < $3` (`server/auth-sessions.ts:655-672`), so this is confined to file mode.

### Low

#### L1 — Background graph-job steps and generic background tasks reject silently

- **File:** `server/index.ts:45,177`
- **Code:**
  ```ts
  const background = options.background ?? ((task: Promise<unknown>) => { void task.catch(() => {}); });
  ...
  if (job.state !== 'completed' && job.state !== 'failed') background(jobRunner.runStep(job.id).catch(() => {}));
  ```
- **Description:** Failures in background graph-job steps are not logged or surfaced. The job remains in its prior state and depends on lease expiry and a worker to retry; if no worker is running, it can remain stalled while the API client receives no error. The default `background` is also a silent no-op for any rejected promise.

#### L2 — `close()` swallows readiness failures

- **File:** `server/postgres-store.ts:439-441`
- **Code:**
  ```ts
  return this.closing ??= (this.readiness ?? Promise.resolve()).catch(() => {}).then(() => this.pool.end());
  ```
- **Description:** If the readiness probe fails, `close()` ignores the failure and still ends the pool. During shutdown this is arguably acceptable, but migration/database problems are hidden from shutdown diagnostics.

#### L3 — Cache write and cleanup failures are silent

- **File:** `server/cache.ts:82-92`
- **Code:**
  ```ts
  } catch {
    await unlink(temporary).catch(() => {});
  }
  ...
  await this.writes;
  ```
- **Description:** If writing or renaming the cache file fails, `set()` resolves successfully. The in-memory entry may remain current while the on-disk cache is not updated, and callers cannot distinguish a durable write from a lost one. Temp-file cleanup failures are also ignored. This is a best-effort cache, so the impact is bounded.

#### L4 — PostgreSQL pool errors are invisible

- **File:** `server/auth-sessions.ts:370`
- **Code:**
  ```ts
  this.pool.on('error', () => {});
  ```
- **Description:** Idle/client errors emitted by the `pg` pool are swallowed, so database connectivity failures are not logged. The same pattern exists at `server/auth-sessions.ts:592` for the quota pool.

#### L5 — Malformed `featured.json` is silently ignored

- **File:** `server/service.ts:112-113`
- **Code:**
  ```ts
  const featured = await readFile(...).then(text => JSON.parse(text) as { pools?: unknown }, () => undefined);
  for (const value of Array.isArray(featured?.pools) ? featured.pools : []) {
  ```
- **Description:** A corrupt or non-JSON `featured.json` yields `undefined` and no homepage examples are loaded from it, with no error or log. The impact is missing bundled homepage examples.

#### L6 — Prune/cleanup read failures and failed removals are ignored or misreported

- **File:** `server/research/service.ts:102,133-134,146-147`
- **Code:**
  ```ts
  const sub = await readdir(auditsParent, { withFileTypes: true }).catch(() => []);
  ...
  await rm(ws.dir, { recursive: true, force: true }).catch(() => {});
  removed.push(ws.id);
  ```
- **Description:** Failures to read the standalone-audit directory are ignored. Failed workspace removals are also ignored, but the workspace id is still pushed to `removed`, so the prune return value can report data as deleted when it still exists and disk space is not reclaimed.

#### L7 — Background prune failures are ignored

- **File:** `server/research/service.ts:180-187`
- **Code:**
  ```ts
  void pruneResearchCache({ rootDir: this.rootDir, activeIds })
    .catch(() => {})
    .finally(() => { this.pruning = false; });
  ```
- **Description:** Prune failures are not surfaced; cache growth or cleanup is silently skipped.

#### L8 — Graphify rebuild failure leaves manifest and graph out of sync

- **File:** `server/research/service.ts:592-607`
- **Code:**
  ```ts
  manifest.papers[idx] = paper;
  await writeFile(join(dir, 'manifest.json'), JSON.stringify(manifest, null, 2), 'utf8');
  ...
  const updated = await this.bridge.build({ ... }).catch(() => null);
  if (updated) {
    await writeFile(this.topicPayloadPath(dir), JSON.stringify(updated, null, 2), 'utf8');
  }
  ```
- **Description:** After a paper is deepened, `manifest.json` is updated with the new paper metadata, but if the graphify rebuild fails the existing `topic-graph.json` is kept. The manifest and graph can then describe different paper sets or metadata, and the failure is not surfaced to the caller.

#### L9 — Stale model catalog is served when model loading fails

- **File:** `server/research/auth.ts:154-159`
- **Code:**
  ```ts
  let models: Array<{ id: string; label: string }> = this.catalog?.models ?? [];
  if (account && (!this.catalog || Date.now() - this.catalog.at > 5 * 60_000)) {
    models = await this.loadModels().catch(() => models);
  }
  ```
- **Description:** If loading the model list fails, the previous catalog (possibly empty or stale) is returned without an error flag. The UI may show an outdated model list.

#### L10 — Ephemeral audit cleanup failure is ignored

- **File:** `server/research/audit.ts:728-731`
- **Code:**
  ```ts
  await rm(ephemeralAuditDir, { recursive: true, force: true }).catch(() => {});
  ```
- **Description:** If cleanup of a temporary audit directory fails, the error is swallowed and disk space is leaked.

#### L11 — Auth persistence errors are ignored

- **File:** `src/lib/auth.ts:145-161`
- **Code:**
  ```ts
  try {
    ...
  } catch {
    // Ignore
  }
  ```
- **Description:** `saveStoredAuth` swallows `localStorage` read/write/remove errors, including quota or privacy-mode failures, and also mishandles a corrupt prior value by treating the previous user id as null. The application cannot tell the user that a session was not persisted.

#### L12 — Graph job config fetch failure is silent

- **File:** `src/hooks/useGraphJob.ts:84-90`
- **Code:**
  ```ts
  configRequest.current ??= requestJson('/api/graph-jobs/config', new AbortController().signal).then(body => ConfigSchema.parse(body));
  configRequest.current.then(value => { if (active) setConfig(value); }).catch(() => {});
  ```
- **Description:** If the config request fails, `config` remains undefined, `available` becomes false, and the research-expansion UI silently disables itself with no error state.

#### L13 — Post-answer graph refresh failure is silent

- **File:** `src/components/ResearchPage.tsx:1407-1415`
- **Code:**
  ```ts
  fetch(`/api/research/topics/${encodeURIComponent(graph.meta.topicId)}`)
    .then(r => r.json())
    .then(body => { ... setGraph(updated.data); })
    .catch(() => {});
  ```
- **Description:** After a successful answer, the topic-graph refetch failure is swallowed; the UI keeps the previous graph with no error indication.

#### L14 — Avatar URL is rendered without validation or error handling

- **File:** `src/components/ResearchPage.tsx:1782,1851`
- **Code:**
  ```tsx
  {userSession.user.avatarUrl ? <img src={userSession.user.avatarUrl} alt="" /> : userInitial}
  ```
- **Description:** A truthy but malformed, unreachable, or blocked avatar URL renders a broken image with no `onError` fallback. Only a falsy URL falls back to the user initial. Impact is cosmetic.

#### L15 — Brittle camera transform assertion

- **File:** `tests/graph-jobs.spec.ts:141`
- **Code:**
  ```ts
  expect((await page.locator('svg.graph-svg > g').getAttribute('transform')!).split('scale(')[1]).toBe(camera!.split('scale(')[1]);
  ```
- **Description:** The test parses a CSS transform string and compares the substring after `scale(`. Any change to transform format or whitespace breaks the test without indicating a behavioral regression.

#### L16 — Brittle bundled-preview geometry assertion

- **File:** `tests/graph-relations.spec.ts:130-155`
- **Code:**
  ```ts
  expect(preview.nodes.map(n => [n.x, n.y, n.r])).toEqual(sorted.map(n => [
    round(n.x * scale + offsetX), round(n.y * scale + offsetY), round(Math.max(1.5, n.radius * scale)),
  ]));
  ```
- **Description:** The test compares exact rounded `x`, `y`, and `r` values between `src/featured-previews.json` and a live d3 layout. Any layout, radius, or canvas-size change fails the test even if the visual output is acceptable.

#### L17 — 15-second delay after every E2E test

- **File:** `tests/app.spec.ts:7-8`
- **Code:**
  ```ts
  test.afterEach(async () => { await new Promise(resolve => setTimeout(resolve, 15000)); });
  ```
- **Description:** Every test waits 15 seconds to respect a 60-requests/minute limit. With 20+ tests, the suite pays several minutes of idle time.

#### L18 — CI has no lint step and no dependency/secret scanning

- **File:** `.github/workflows/ci.yml:37-44`; `package.json:10-20`
- **Code:**
  ```yaml
  - run: npm test
  - run: npm run build:vercel
  - run: npm run test:e2e
  ```
  `package.json` defines no `lint` script.
- **Description:** CI runs tests and the Vercel build but no linter/format check. `npm run build` includes `tsc --noEmit` (`package.json:12`), and `build:vercel` invokes it (`package.json:13`), so type errors are indirectly covered; style/lint issues and dependency/secret scanning are not.

#### L19 — Missing `GRAPH_WORKER_TOKEN` fails at call time, not startup

- **File:** `server/index.ts:186-192`
- **Code:**
  ```ts
  const secret = process.env.GRAPH_WORKER_TOKEN;
  ...
  if (!secret || Buffer.byteLength(actual) !== Buffer.byteLength(expected) || !timingSafeEqual(...)) {
    throw new ApiError(401, 'Worker authentication required');
  }
  ```
- **Description:** If the token is unset, the server starts successfully and every internal worker request returns 401. Misconfiguration is only discovered when the worker runs, rather than at startup.

## 3. Documentation & Setup Discrepancies

### D1 — README has no setup or installation instructions

- **File:** `README.md:1-74`
- **Description:** The README is product/marketing content only. It contains no `npm install`, `npm run dev`, `npm run build`, `docker compose`, environment-variable, or testing instructions. A new contributor cannot set up the application from the README alone. The available commands are defined in `package.json:10-20`; `.env.example` is the local configuration template.
- The README does reference `docs/logo.svg` (line 2) and `LICENSE` (line 74), both of which exist, and it mentions no environment variables by name.

### D2 — `.env.example` omits variables read by application code

`.env.example` contains 13 keys and all are referenced by the app. It omits the following additional variables, several of which are present in `.env.docker.example` or set by the Docker image:

| Variable | Code usage | Documentation status |
|---|---|---|
| `AUTH_JWT_SECRET` | `server/research/routes.ts:103`, `server/auth-sessions.ts:121` | Absent from `.env.example`; present in `.env.docker.example:32` |
| `GRAPHIFY_PYTHON` | `server/research/audit-repo.ts:399`, `server/research/audit.ts:62`, `server/research/graphify-bridge.ts:86` | Absent from `.env.example`; not in `.env.docker.example`, but set to `/app/.venv/bin/python` in `Dockerfile:25` |
| `GITHUB_TOKEN` | `server/research/audit-repo.ts:359` | Absent from `.env.example`; present in `.env.docker.example:45` |
| `CLAUDE_BIN` | `server/research/auth.ts:420` | Absent from both examples |
| `RESEARCH_CACHE_MAX_MB` | `server/research/service.ts:83` | Absent from `.env.example`; present in `.env.docker.example:23` |
| `RESEARCH_CACHE_MAX_AGE_DAYS` | `server/research/service.ts:84` | Absent from `.env.example`; present in `.env.docker.example:24` |
| `GRAPH_WORKER_STEP_MS` | `server/worker.ts:32` | Absent from both examples |
| `GRAPH_TOTAL_METADATA_BYTES` | `server/postgres-store.ts:120` | Absent from both examples |
| `GRAPH_DATABASE_CA` | `server/postgres-store.ts:127`, `server/semantic-database-cache.ts:48`, `server/semantic-rate-limit.ts:46`, `scripts/migrate-graph-jobs.ts:11` | Absent from both examples |

These are optional/advanced variables with in-code defaults, so their absence does not break startup. The discrepancy is that an operator copying `.env.example` will not discover them. By contrast, `AUTH_JWT_SECRET` has a safe generated fallback when absent (`server/auth-sessions.ts:134-161`), and `server/research/routes.ts:103` does fall back to `process.env.AUTH_JWT_SECRET`; this is a documentation gap, not an empty-secret vulnerability.

### D3 — CI supplies the PostgreSQL test URL, so PG-backed tests run in CI

- **Files:** `.github/workflows/ci.yml:38-41`, `server/postgres-store.test.ts:52`, `server/graph-jobs.integration.test.ts:152`
- **Description:** CI sets `GRAPH_TEST_DATABASE_URL` to the service-provided PostgreSQL instance. The tests skip only when that variable is absent (`{ skip: !process.env.GRAPH_TEST_DATABASE_URL }`). Thus the durability tests do run in CI; the skip applies to local runs without an external PostgreSQL instance. This is intended behavior, not a broken CI setup.

### D4 — `api/index.mjs` requires a prior build

- **Files:** `api/index.mjs:3`, `scripts/build-vercel.mjs:4-12`
- **Description:** `api/index.mjs` imports `../.generated/server.mjs`, which `scripts/build-vercel.mjs` produces by bundling `server/index.ts`. In a fresh checkout (and with `node_modules`/`.generated` absent) the Vercel entry cannot run before `npm run build:vercel`. `npm start` (`package.json:16`) runs `server/index.ts` directly and does not need that artifact. There is no test for `api/index.mjs` itself. This is a build-order/setup note, not a runtime bug in the server.

### D5 — No lint/format step and no frontend unit-test runner

- **Files:** `package.json:10-20`, `.github/workflows/ci.yml:37-44`
- **Description:** There is no `lint` or format script, and CI runs only `npm test`, `npm run build:vercel`, and `npm run test:e2e`. `tsc --noEmit` runs inside `npm run build` (`package.json:12`) and is therefore covered indirectly by `build:vercel` (`package.json:13`). Testing consists of backend `tsx --test server/*.test.ts` (`package.json:17`) plus Playwright end-to-end tests (`package.json:18`). No vitest/jest/frontend unit-test runner or component test configuration is present. There is also no `npm audit` or secret-scanning step. These are process/coverage gaps, not runtime defects.

### D6 — Hardcoded external deployment/analytics identifiers

- **Files:** `index.html:9`, `Makefile:180-181`, `src/components/ResearchPage.tsx:2444`, `vite.config.ts:10`
- **Code:**
  ```html
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-5ZFBGLXNXP"></script>
  ```
  ```make
  $(VERCEL) logs https://openpapers-psi.vercel.app --no-follow --scope $(VERCEL_SCOPE)
  ```
  ```tsx
  <a href="https://github.com/0xAdnan/openpapers" ...>GitHub</a>
  ```
  ```ts
  '/api': 'http://127.0.0.1:3001',
  ```
- **Description:** These are hardcoded external identifiers. The Google Analytics ID is a tracking dependency; the Makefile URL is pinned to one Vercel deployment; the GitHub link assumes the current repository path; and the Vite proxy assumes the default local backend port. They are maintenance/privacy liabilities rather than runtime defects: a rename, redeploy, analytics change, or non-default port requires code edits. The localhost proxy is dev-only and expected.

### D7 — Docker template coverage is otherwise accurate

- **Files:** `.env.docker.example:15-19,23-24,27-29,32,39-55`, `docker-compose.yml:11-13,38-55`
- **Description:** The variables referenced by `docker-compose.yml` have matching entries in `.env.docker.example`, including `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `TRUST_PROXY`, `PUBLIC_ORIGIN`, `GRAPHIFY_MAX_CONCURRENCY`, `RESEARCH_CACHE_MAX_MB`, `RESEARCH_CACHE_MAX_AGE_DAYS`, `AUTH_JWT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `PAPERS_API_KEY`, `S2_API_KEY`, `GITHUB_TOKEN`, model keys, and the daily-quota variables. Docker Compose does not pass the optional advanced tunables (`GRAPH_DATABASE_CA`, `GRAPH_WORKER_STEP_MS`, `GRAPH_TOTAL_METADATA_BYTES`); those retain their in-code defaults. This is not a defect.
