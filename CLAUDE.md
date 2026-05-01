# CLAUDE.md — Project context for Claude Code

This file mirrors `GEMINI.md` so that Claude Code sessions in this repository
have the same project-specific context (architecture, build/test commands,
conventions). When project conventions change, keep `CLAUDE.md` and `GEMINI.md`
in sync — `GEMINI.md` is the canonical source.

## Project overview

**Gemini CLI** is an open-source, terminal-first AI agent that brings Gemini
models into the terminal. It is a TypeScript / Node.js (>=20.0.0) monorepo,
managed with npm workspaces, with a React +
[Ink](https://github.com/vadimdemedes/ink) TUI, Vitest tests, and esbuild
bundling.

## Repository layout

### `packages/` (npm workspaces)

| Package                                                             | Role                                                                                                                           |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `packages/cli` (`@google/gemini-cli`)                               | User-facing terminal UI, command parsing, Ink rendering. Entry point of the published `gemini` binary.                         |
| `packages/core` (`@google/gemini-cli-core`)                         | Backend engine: Gemini API orchestration, prompt construction, tool execution, MCP integration, OpenTelemetry, config, agents. |
| `packages/sdk` (`@google/gemini-cli-sdk`)                           | Public SDK exposing core capabilities and Zod schemas for programmatic use.                                                    |
| `packages/a2a-server` (`@google/gemini-cli-a2a-server`)             | Experimental Agent-to-Agent (A2A) HTTP server (Express + GCS).                                                                 |
| `packages/devtools` (`@google/gemini-cli-devtools`)                 | Browser-based DevTools UI (Network/Console inspector) over WebSocket.                                                          |
| `packages/test-utils` (`@google/gemini-cli-test-utils`)             | Private package: shared test utilities (PTY helpers, ASCII chart rendering, assertions).                                       |
| `packages/vscode-ide-companion` (`gemini-cli-vscode-ide-companion`) | VS Code extension that pairs with the CLI (diff editor, commands, keybindings).                                                |

### Top-level directories

- `docs/` — User and developer documentation. TOC in `docs/sidebar.json`.
- `integration-tests/` — End-to-end tests (sandboxed and sandboxless).
- `evals/` — LLM behavior evaluations (matches `**/*.eval.ts`).
- `memory-tests/` — Memory regression tracking against `baselines.json`.
- `perf-tests/` — Performance benchmarks against baselines.
- `sea/` — Node.js Single Executable Application launcher.
- `schemas/` — JSON Schemas (e.g. `settings.schema.json`, generated from core).
- `scripts/` — Build, release, sandbox, telemetry, and pre-commit scripts.
- `third_party/` — Vendored binaries (e.g. ripgrep) and licensing.

## Entry point trace

1. `package.json` → `"bin": { "gemini": "bundle/gemini.js" }`
2. `bundle/gemini.js` is the esbuild output of `packages/cli/index.ts`, which
   uses a **two-process architecture**: the parent process auto-sizes Node heap
   based on system memory and respawns the child on exit code `199`; the child
   imports `packages/cli/src/gemini.tsx` (the real app entry) and runs the
   interactive Ink UI.
3. `packages/cli` and `packages/sdk` and `packages/a2a-server` all depend on
   `packages/core`. `packages/devtools` and `packages/vscode-ide-companion` are
   independent of the CLI runtime.

## Build & bundle

- **Bundler:** esbuild (`esbuild.config.js`), platform `node`, format `esm`,
  splitting enabled. Externals include `node-pty*`, `keytar`, and the devtools
  package (loaded dynamically). `.node` native bindings preserved via loader.
- **Outputs:** `bundle/gemini.js` (CLI), and a standalone `.mjs` for the A2A
  server.
- **Root TS config:** `tsconfig.json` — ES2022, `module: NodeNext`, strict mode,
  composite + incremental. Each package has its own `tsconfig.json` extending
  the root.

## Common commands

Run from the repo root unless noted.

```bash
npm install                    # install all workspace dependencies
npm run build                  # build all packages
npm run bundle                 # esbuild bundle + copy assets
npm run start                  # run the CLI from source (NODE_ENV=development)
npm run debug                  # run with --inspect-brk for debugger attach
npm run clean                  # remove build artifacts

npm run lint                   # ESLint (with cache)
npm run format                 # Prettier --write
npm run typecheck              # tsc across all workspaces
npm run test                   # Vitest unit tests across all packages
npm run test:e2e               # integration / end-to-end tests
npm run preflight              # clean + ci + format + build + lint:ci + typecheck + test:ci
```

### Workspace-scoped tests

```bash
# path is RELATIVE TO THE WORKSPACE ROOT, not the repo root
npm test -w @google/gemini-cli-core -- src/routing/modelRouterService.test.ts
```

### Integration test sandbox modes

The integration suite respects `GEMINI_SANDBOX`:

```bash
npm run test:integration:sandbox:none     # GEMINI_SANDBOX=false
npm run test:integration:sandbox:docker   # GEMINI_SANDBOX=docker
npm run test:integration:sandbox:podman   # GEMINI_SANDBOX=podman
```

## Testing conventions

- **Runner:** Vitest. Tests are co-located with source as `*.test.ts` /
  `*.test.tsx`. Per-package `vitest.config.ts`. Default unit-test timeout 60s
  (forks pool); integration tests 300s with 8–16 threads and `retry=2`.
- **Env vars in tests:** use `vi.stubEnv('NAME', 'value')` in `beforeEach` and
  `vi.unstubAllEnvs()` in `afterEach`. Do **not** mutate `process.env` directly
  — it leaks across tests. To unset, stub with empty string:
  `vi.stubEnv('NAME', '')`.
- **Mocks:** MSW for HTTP, `mock-fs`/`memfs` for filesystem.
- **Memory & perf:** skip `npm run test:memory` / `npm run test:perf` locally
  unless your change affects those areas — they run in nightly CI. Pass
  `UPDATE_*_BASELINES=true` to refresh baselines when intentionally changing
  perf characteristics.
- **Evals:** `**/*.eval.ts` files. Default suite (`test:always_passing_evals`)
  runs in CI; full suite via `RUN_EVALS=1 npm run test:all_evals`.
- **`preflight` is heavy** — only run it at the very end of a coding task.
  Iterate with `npm run lint`, `npm run typecheck`, and workspace-scoped tests.

## Code conventions

### License header (enforced by ESLint)

Every new `.ts` / `.tsx` / `.js` file must start with the Apache-2.0 header
using the **current year** (2026):

```ts
/**
 * @license
 * Copyright 2026 Google LLC
 * SPDX-License-Identifier: Apache-2.0
 */
```

### Formatting

Driven by Prettier (`.prettierrc.json`) and `.editorconfig`:

- 80-column line width
- 2-space indentation, LF line endings
- Single quotes, semicolons, trailing commas (where valid)
- Markdown `proseWrap: always`

Run `npm run format` to apply.

### Imports & module hygiene (ESLint-enforced)

- Use the `node:` protocol for built-ins: `import { join } from 'node:path'`.
- Use `import type { Foo } from '...'` for type-only imports.
- **No cross-package relative imports.** Import other workspaces by their
  package name (e.g. `@google/gemini-cli-core`).
- Do **not** call `os.homedir()` / `os.tmpdir()` directly — use the helpers
  exported from `@google/gemini-cli-core`.
- Prefer specific named imports over namespace (`import * as`) imports.

### Errors

Always `throw new Error('...')` — never throw strings or non-Error values
(ESLint `no-restricted-syntax`).

### UI (Ink + React)

Functional components with hooks. React 17+ JSX runtime (no
`React.createElement` wrapper needed). `react-hooks/recommended-latest` is
enforced. Wrap the root in `<React.StrictMode>` (see
`packages/cli/src/interactiveCli.tsx`).

### Pre-commit

`.husky/pre-commit` runs `scripts/pre-commit.js` → `lint-staged`, which runs
Prettier and `eslint --fix` on staged `*.{js,jsx,ts,tsx,json,md}`. The escape
hatch is `git commit --no-verify`, but only use it if the user explicitly asks.

## CI

`.github/workflows/ci.yml` runs on push to `main`/`release/*`, on PRs, and in
the merge queue. Key jobs: lint (ESLint, actionlint, shellcheck), typecheck,
unit tests, integration tests. Additional workflows: `perf-nightly.yml`,
`eval-pr.yml`, `smoke-test.yml`, and the release workflows.

## Pull requests & commits

- **Conventional Commits** (`feat(cli): ...`, `fix(core): ...`, `docs: ...`,
  `chore: ...`, `refactor: ...`, `test: ...`).
- Keep PRs small, focused, and **linked to an existing issue**.
- Run `npm run preflight` before opening a non-draft PR.
- Update affected `docs/` pages alongside user-facing code changes.
- A signed Google CLA is required for external contributions.
- When generating PRs, prefer the `pr-creator` skill (per `GEMINI.md`).

## Documentation

- All user/developer docs live under `docs/`, with the table of contents in
  `docs/sidebar.json`.
- Style:
  [Google Developer Documentation Style Guide](https://developers.google.com/style)
  — sentence case, second person ("you"), present tense.
- When code changes make a doc obsolete, update or flag the doc in the same PR.

## Pointers

- Canonical AI-context file: `GEMINI.md` (this file mirrors it).
- Contributor guide: `CONTRIBUTING.md`.
- Roadmap: `ROADMAP.md`.
- Security policy: `SECURITY.md`.
