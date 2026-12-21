# Maintenance state

## Baseline 2026-11-06

- Repository: `openscad_build`, published package `ghcr.io/miloszkolber/openscad`.
- Image: Node 26 on distroless `cc-debian12`, UID 1000, linux/amd64.
- Current digest: `sha256:2c79e4ba21d9546d9892864cd63372c75712e819569e82130e2097e04ec7ac33`.
- Host deployment: healthy at the same digest; previous GHCR digests `sha256:24f367f7...` and `sha256:bb38aade...` and local `core/openscad-mcp:lean-65e38dc` retained for rollback.
- Runtime dependencies: `@modelcontextprotocol/sdk`, `express`, `mime-types`, `openscad-wasm`, `sharp`, `zod`; production audit 0.
- Web dependencies: React 19.3.1, monaco-editor 0.57.0, `@gltf-transform` 4.5.1; `dompurify` override `^3.4.17`; audit 0.
- Tooling: TypeScript 7.0.2 via `typescript7` for typecheck and MCP builds; TypeScript 6.0.3 for ESLint and ts-loader; Vitest 5.1.0.
- Browser 3D interaction was operator-confirmed on 2026-11-06; the sandbox Obscura `importScripts` limit is an engine restriction, not an application defect.
- Open items are tracked in [backlog.md](backlog.md).

The weekly OpenChamber maintenance task owns later entries: run date, local revision, reviewed dependency versions and advisories, published digest, host rollout and verification, and any blocker. Do not record host credentials or unrelated project state here.

## Run 2026-11-09

- Local revision: `f37b26a6c1d51a6824302220ef902142e526fa8e`, clean and tracking `origin/main`. `f37b26a` and `78bff9e` touch only `openspec/**`, so the build workflow's `paths-ignore` correctly skipped a rebuild.
- Dependencies and advisories: zero open PRs. Last merges remain vitest 5.1.0, `@types/node` 26.6.6 and ESLint 10.14.0 (2026-11-06). Dependabot alert 1 (minimatch medium) is `fixed`. The `typescript >= 7` ignore stays intentional for the TypeScript 7 typecheck / TypeScript 6 lint split.
- Sandbox checks: `npm ci` (0 vulnerabilities), `prepare:assets`, `typecheck`, `lint`, `npm test` (73 passed), `npm run build`, `check:docs`, `test:docs` (8 passed) and `validate:openspec` (3 specs passed). No image-input changes, so no local `docker build` was needed.
- Published: `ghcr.io/miloszkolber/openscad:latest` and `sha-940e00c05bae` both resolve to `sha256:2c79e4ba21d9546d9892864cd63372c75712e819569e82130e2097e04ec7ac33`. The package is public and an anonymous `docker pull` succeeds. No new publication was needed.
- Host: digest `sha256:2c79e4ba21d9546d9892864cd63372c75712e819569e82130e2097e04ec7ac33`, container healthy for 2 days, `docker compose config --quiet` passes. Verified `/healthz`, MCP `tools/list`, browser index 200 with model route 200, one `openscad_screenshot` PNG and one workspace write/read/delete round trip. No redeploy was needed. Rollback images retained: `sha256:24f367f7...`, `sha256:bb38aade...` and local `core/openscad-mcp:lean-65e38dc`.
- Blocker: none. Follow-up review: the Monday 04:00 Europe/Warsaw scheduled `Build image` run 42605446661 succeeded on `f94991d` (`check` plus `image` jobs: build, smoke test, publish). Unchanged inputs reproduced the same digest, now also tagged `sha-f94991df3959`. The review re-ran the full sandbox suite green (73 tests) and verified the TypeScript 7 lint split is still upstream-blocked (latest `typescript-eslint` peers `typescript < 6.1.0`).

## Run 2026-11-16

- Local revision: `df2f6b6` (squash-merge of Dependabot PR #14), clean and tracking `origin/main`.
- Dependencies and advisories: reviewed the one open Dependabot PR #14 (`typescript-eslint` 8.72.1 to 8.72.2 patch, `puppeteer-core` 25.16.0 to 25.17.0 minor; additive feature only, used solely by the optional CDP check). PR `check` and `image` jobs passed, merge state clean, so merged with `--squash`. Zero open PRs remain. Dependabot alert 1 (minimatch medium) stays `fixed`. The `typescript >= 7` ignore stays intentional for the TypeScript 7 typecheck / TypeScript 6 lint split.
- Sandbox checks on the merged tree: `npm ci`, `prepare:assets`, `typecheck`, `lint`, `npm test` (10 files, 73 passed), `npm run build`, `check:docs`, `test:docs` (8 passed) and `validate:openspec` (3 specs passed); production audit 0 vulnerabilities. No image-input changes beyond the dependency bump, so no separate local `docker build` was needed.
- Published: post-merge `Build image` run 43807534076 green (`check` plus `image` jobs). `ghcr.io/miloszkolber/openscad:latest` and `sha-df2f6b605a34` both resolve to `sha256:48c6fa8b923ee43786a3a56aa4d323d5c8580849fede3fa46e71a397063c20eb`. The package is public (anonymous manifest inspect succeeds).
- Host: outgoing digest `sha256:2c79e4ba...` recorded, then `config --quiet`, `pull` and `up -d --wait` in the idle window. New digest `sha256:48c6fa8b...` healthy; verified `/healthz`, MCP `tools/list` (all 8 tools), browser index 200 with `index.js`, `model-viewer.min.js` and `favicon.ico` 200, one `openscad_screenshot` PNG and one workspace write/read/delete round trip. Host README updated. Rollback images retained: `sha256:2c79e4ba...`, `sha256:24f367f7...`, `sha256:bb38aade...` and local `core/openscad-mcp:lean-65e38dc`.
- Blocker: none.

## Run 2026-11-23

- Local revision: `bab680c` (OpenSpec CLI 2.0.0 pin), clean and tracking `origin/main`. Also includes `7b8cef9` (squash-merge of Dependabot PR #15) from earlier in the week.
- Dependencies and advisories: reviewed the one open Dependabot PR #15 (`eslint` 10.14.0 to 10.15.0, `prettier` 3.9.10 to 3.10.1, `typescript-eslint` 8.72.2 to 8.73.0, `puppeteer-core` 25.17.0 to 25.18.1; all patch/minor with passing checks). PR `check` and `image` jobs passed, merge state clean, so merged with `--squash`. Zero open PRs remain. Dependabot alert 1 (minimatch medium) stays `fixed`. The `typescript >= 7` ignore stays intentional for the TypeScript 7 typecheck / TypeScript 6 lint split.
- Uncommitted work found and completed: a prior session's OpenSpec 2.0 migration (`@fission-ai/openspec` 1.16.0 to 2.0.0 in `package.json`, `.github/workflows/docs.yml` and `openspec/README.md`) was left uncommitted. Verified it in the sandbox (2.0.0 strict validation passes unchanged) and committed it as `bab680c`.
- Sandbox checks on the final tree: `npm ci`, `prepare:assets`, `typecheck`, `lint`, `npm test` (10 files, 73 passed), `npm run build`, `check:docs` (14 files, 0 failures), `test:docs` (8 passed) and `validate:openspec` under 2.0.0 (3 specs passed); production audit 0 vulnerabilities. No image-input changes beyond the dependency bump and version pin, so no separate local `docker build` was needed.
- Published: post-push `Build image` runs green for both `7b8cef9` and `bab680c` (`check` plus `image` jobs). `ghcr.io/miloszkolber/openscad:latest` and `sha-bab680cc3cf2` both resolve to `sha256:1f46f3eb2e4676381839ee84f3d769a7f5d4d5760936c48c6b35857d2b60c17c`. The package is public (anonymous `docker pull` succeeds with the new digest).
- Host: outgoing digest `sha256:48c6fa8b...` recorded, then `config --quiet`, `pull` and `up -d --wait` in the idle window. New digest `sha256:1f46f3eb...` healthy; verified `/healthz`, MCP `tools/list` (all 8 tools), browser index 200 with `index.js`, `model-viewer.min.js` and `favicon.ico` 200, one `openscad_screenshot` PNG and one workspace write/read/delete round trip. Host README updated. Rollback images retained: `sha256:48c6fa8b...`, `sha256:2c79e4ba...`, `sha256:24f367f7...`, `sha256:bb38aade...` and local `core/openscad-mcp:lean-65e38dc`.
- Blocker: none.

## Run 2026-11-30

- Local revision: `aae0efc` (squash-merge of Dependabot PR #16), clean and tracking `origin/main`.
- Dependencies and advisories: reviewed the one open Dependabot PR #16 (`@types/node` 26.6.6 to 26.6.7, `typescript-eslint` 8.73.0 to 8.74.0, `vitest` 5.1.0 to 5.1.1, `@types/react` 19.3.0 to 19.3.1, `monaco-editor` 0.57.0 to 0.58.0, `webpack` 5.112.2 to 5.113.0; all patch/minor with passing checks). PR `check` and `image` jobs passed, merge state clean, so merged with `--squash`. Zero open PRs remain. Dependabot alert 1 (minimatch medium) stays `fixed`. The `typescript >= 7` ignore stays intentional for the TypeScript 7 typecheck / TypeScript 6 lint split.
- Sandbox checks on the merged tree: `npm ci`, `prepare:assets`, `typecheck`, `lint`, `npm test` (10 files, 73 passed), `npm run build`, `check:docs` (14 files, 0 failures), `test:docs` (8 passed) and `validate:openspec` under 2.0.0 (3 specs passed); production audit 0 vulnerabilities. No image-input changes beyond the dependency bump, so no separate local `docker build` was needed.
- Published: post-merge `Build image` run green (`check` plus `image` jobs). `ghcr.io/miloszkolber/openscad:latest` and `sha-aae0efcfce33` both resolve to `sha256:5e30f6913ab33fd306ab4b293960876c41f368237de5426eb94891d03ce92b06`. The package is public (anonymous `docker pull` succeeds with the new digest).
- Host: outgoing digest `sha256:1f46f3eb...` recorded, then `config --quiet`, `pull` and `up -d --wait` in the idle window. New digest `sha256:5e30f691...` healthy; verified `/healthz`, MCP `tools/list` (all 8 tools), browser index 200 with `index.js`, `model-viewer.min.js` and `favicon.ico` 200, one `openscad_screenshot` PNG and one workspace write/read/delete round trip. Host README updated. Rollback images retained: `sha256:1f46f3eb...`, `sha256:48c6fa8b...`, `sha256:2c79e4ba...`, `sha256:24f367f7...`, `sha256:bb38aade...` and local `core/openscad-mcp:lean-65e38dc`.
- Blocker: none.

## Run 2026-12-09

- Local revision: `84f566c` plus this ledger commit, clean and tracking `origin/main`. This run covers the missed week of 2026-12-07.
- Dependencies and advisories: the scheduled `Build image` run 47824070275 on `42aad60` succeeded on 2026-12-07 (`check` plus `image` jobs). The two 2026-12-06 failures were Dependabot security-update jobs for `dompurify` (47603617235 and 47632953516): Monaco 0.58.0 pins DOMPurify 3.4.17 and imports its own vendored copy, so Dependabot could not resolve past the pin. Merged PR #17 (minimatch 11.0.5 to 11.0.10) and PR #19 (terser 5.51.2 to 5.51.4). PR #18 (grouped npm-minor-patch) stays open because it adds the Windows-native optional package `napi-windows-process-start-time`, which needs operator approval and does not affect Linux builds. Advisories: `dompurify` 3.5.x (Monaco `SAFE_FOR_TEMPLATES` and `IN_PLACE` bypasses), `terser`, `minimatch`, plus dependency refreshes `cross-spawn` 7.0.6 to 7.1.2 and `ws` 8.22.1 to 8.23.1. Dependabot alerts 1–10 are now `fixed`; audit 0 vulnerabilities.
- Fix: raised the `dompurify` override to `^3.5.0` (locked 3.5.1) and aliased Monaco's vendored `./dompurify/dompurify.js` to the patched npm package in `web/webpack.config.js`, because the override alone left 3.4.17 in the browser bundle. Verify with `web/dist/index.js.LICENSE.txt`, which now records DOMPurify 3.5.1. Revisit the alias when a stable Monaco release vendors a patched version.
- Sandbox checks: `npm ci`, `prepare:assets`, `typecheck`, `lint`, `npm test` (10 files, 73 passed), `npm run build` (bundle contains 3.5.1, not 3.4.17), `check:docs` (14 files, 0 failures), `test:docs` (8 passed) and `validate:openspec` under 2.0.0 (3 specs passed); audit 0 vulnerabilities. Local `docker build` plus the workflow smoke script passed.
- Published: post-push `Build image` run 48321785598 on `84f566c` green (`check` plus `image` jobs). `ghcr.io/miloszkolber/openscad:latest` and `sha-84f566c8a617` both resolve to `sha256:a8694af7dac9a9a2f252d19a858c2c43c32dab87cf74e78b7e457bde62a7641e`. The package is public (anonymous `docker pull` succeeds with the new digest).
- Host: outgoing digest `sha256:5e30f691...` recorded, then `config --quiet`, anonymous-tag and digest `pull` and `up -d --wait` in the idle window. New digest `sha256:a8694af7...` healthy; verified `/healthz`, `/api/files`, browser index and assets 200, a bundle license showing DOMPurify 3.5.1, MCP `tools/list` (all 8 tools), one `openscad_screenshot` PNG and one workspace write/read/delete round trip. Host README updated. The outgoing image is cached under `ghcr.io/miloszkolber/openscad:pre-20261209`; the host cleanup keeps only `pre-*` tags, so earlier digest and `sha-*` references were already gone locally. Earlier images remain published on GHCR and can be pulled by `sha-<commit>` tag.
- Blocker: none.

## Run 2026-12-14

- Local revision: `d2d32fc` plus this ledger commit. PR #18 had already been merged as `cd42ed7` after the previous run. Its post-merge image workflow 48416909495 succeeded.
- Dependencies and advisories: reviewed and merged PR #20 after its check and image jobs passed: prettier 3.10.1 to 3.10.2, typescript-eslint 8.74.0 to 8.75.0 and webpack-cli 7.3.1 to 7.3.3, with no added lockfile packages. PR #21 remains open for operator input: puppeteer-core 25.19.0 to 26.0.0 is a major with breaking behavior changes, despite passing checks. All ten Dependabot alerts are fixed. The TypeScript 7 typecheck / TypeScript 6 lint split remains.
- Checks: sandbox `npm ci`, `prepare:assets`, `typecheck`, `lint`, `npm test` (10 files, 73 tests), `build`, `check:docs` (14 files), `test:docs` (8 tests), `validate:openspec` (3 specs) and `npm audit` (0 vulnerabilities) passed. Local Docker build and workflow image smoke passed.
- Published: post-merge workflow 49360606487 passed check and image jobs. Public `latest` and `sha-d2d32fc56a41` resolve to `sha256:94058e59fbadf675d8a793d47ebd66a3c54a75d8e1101562509f5e9f2275ab1b` and anonymous pulls succeeded.
- Host: outgoing `sha256:a8694af7dac9a9a2f252d19a858c2c43c32dab87cf74e78b7e457bde62a7641e` retained under `ghcr.io/miloszkolber/openscad:pre-20261214`. Compose validation, pull and idle-window recreation completed. New digest healthy. Verified health, file index, browser index and assets, eight MCP tools, a screenshot PNG and workspace write/read/delete. Host README updated.
- Blocker: PR #21 requires operator input; no deployment blocker.

## Run 2026-12-21

- Reviewed revision: `5cf2e89` plus this ledger commit. Merged Dependabot PR #22 as `85c884e` after its check and image jobs passed: `@types/node` 26.6.12, `eslint` 10.17.0, `prettier` 3.10.3, `typescript-eslint` 8.76.0, `tsx` 4.23.16 and `@types/react` 19.3.4. Merged PR #23 as `7fd77db`: `puppeteer-core` 25.19.0 to 26.2.0. Its breaking keyboard and covered-click fixes were reviewed against the optional CDP check, which does not hold Shift, and PR check and image jobs passed. The optional end-to-end CDP check was not run because no authorized endpoint was supplied.
- Updated OpenSpec validation from 2.0.0 to 2.4.1 in the project script, documentation workflow and examples. All ten Dependabot alerts are fixed. The `typescript-eslint` peer range remains `<6.1.0`, so TypeScript 6 stays the lint API.
- Upstream: the configured upstream HEAD was `61506fc73d25c5b5de132530045e13c4bef98db9`, dated 2026-10-11. No prior upstream review cursor was recorded, so interval coverage cannot be established. The scheduled build 50777637326 passed. Node 26's mutable base changed from `sha256:4a580776...` on the prior image run to `sha256:91800df0...`; the distroless base remained `sha256:9dac0a79...`.
- Checks: sandbox `npm ci`, `prepare:assets`, `typecheck`, `lint`, `npm test` (10 files, 73 tests), `build`, `check:docs` (14 files), `test:docs` (8 tests), `validate:openspec` (3 specs) and `npm audit` (0 vulnerabilities) passed. Local Docker build and workflow image smoke passed. The image workflow 50784138584 and documentation workflow 50784139135 passed on `5cf2e89`.
- Published: public `latest` and `sha-5cf2e89cd163` resolve to `sha256:036d129b5ea7a82cb2b4c1461e201b0593b3ff0f1a4e7849882e86b4cf40858c`. Anonymous pulls of both tags succeeded.
- Deployment: outgoing `sha256:94058e59fbadf675d8a793d47ebd66a3c54a75d8e1101562509f5e9f2275ab1b` retained as `ghcr.io/miloszkolber/openscad:pre-20261221`. Compose validation, pull and idle-window recreation completed. The new digest is healthy. Verified health, file index, browser index and assets, eight MCP tools, a screenshot PNG and workspace write/read/delete. The deployment runbook was updated.
- Blocker: none. Interactive browser and optional CDP checks were not run.
