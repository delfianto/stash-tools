# Coding agent guide — stash-tools

This file is the canonical instruction set for all coding agents (Claude Code, Gemini CLI, Copilot, etc.). `CLAUDE.md` is a symlink to this file.

---

## Toolchain

This project uses **Vite+** (`vp`), the unified toolchain from VoidZero. It wraps Vite (Rolldown-backed), Oxlint, Oxfmt, and Vitest behind a single CLI.

```bash
vp install          # install / sync dependencies (replaces bun install for frontend)
vp dev              # Vite dev server only (:5173)
vp build            # production build → static/
vp check            # format + lint + type-check (read-only)
vp check --fix      # format + lint with auto-fix
vp lint src         # lint only
```

The **API server** (Bun/Hono) is separate from the Vite frontend:

```bash
bun --watch server/index.ts   # API on :8000
./run.sh dev                  # both together (recommended)
```

## Before you start

```bash
vp install          # always run after pulling
```

## Validation checklist

Run these before marking any task done:

```bash
vp check            # must pass with zero errors
bun run build       # native TypeScript Vue check + vp build — must succeed clean
```

No test suite exists yet. Manual verification against a live Stash instance is required for server-side changes.

## Code style

- **Formatter**: Oxfmt (Prettier-compatible). `vp check --fix` auto-formats. Never hand-format.
- **Linter**: Oxlint. Fix all warnings — don't suppress with inline comments unless truly unavoidable.
- **TypeScript**: strict mode, no `any`, no unused vars/params. `noEmit` type-check via `tsc --runExternalCode`.
- **Vue SFCs**: `<script setup lang="ts">` always. No Options API.
- **Pinia stores**: composition-style (`defineStore(() => { ... })`), one store per feature.
- **Comments**: only when the _why_ is non-obvious. No JSDoc, no block comments describing what code does.
- **No new dependencies** without a clear reason — the bundle is intentionally lean.

## Architecture

```
server/        Bun + Hono API (runs standalone, not through Vite)
src/           Vue 3 SPA
  pages/       One component per route
  stores/      Pinia store per feature (tagger, renamer, bulkTagger)
  components/  Shared UI primitives
shared/        Types imported by both server and frontend
static/        Built SPA output — git-ignored, served by Hono in prod
```

Key constraint: `shared/` must only contain types — no runtime imports from either side.

## Adding a new page

1. Create `src/pages/MyPage.vue`
2. Create `src/stores/myFeature.ts` if the page needs state
3. Add the route in `src/main.ts`
4. Add a sidebar entry in `src/components/AppSidebar.vue`

## API / SSE pattern

- JSON endpoints live under `/api/` and are proxied by Vite dev server to `:8000`
- Long-running operations (tagging) stream results via SSE from `POST /tagger/tag` using Hono's `streamSSE`
- The frontend reads SSE with `ReadableStream` + `TextDecoder` — no `EventSource` (POST body needed)

## Environment

Config is validated at startup via Zod in `server/config.ts`. All variables are prefixed `STASH_`. See `.env.example` for the full list. Never hard-code URLs or credentials.

## Vite+ internals

- `vite.config.ts` imports from `vite-plus`, not `vite`
- `vite` in `node_modules` is aliased to `@voidzero-dev/vite-plus-core` via `overrides`
- `.vite-hooks/` contains the pre-commit hook (`vp staged` → `vp check --fix`) — commit this directory, it's shared tooling
- `AGENTS.md` (this file) is the source of truth; `CLAUDE.md` is a symlink to it

<!--VITE PLUS START-->

# Using Vite+, the Unified Toolchain for the Web

This project is using Vite+, a unified toolchain built on top of Vite, Rolldown, Vitest, tsdown, Oxlint, Oxfmt, and Vite Task. Vite+ wraps runtime management, package management, and frontend tooling in a single global CLI called `vp`. Vite+ is distinct from Vite, and it invokes Vite through `vp dev` and `vp build`. Run `vp help` to print a list of commands and `vp <command> --help` for information about a specific command.

Docs are local at `node_modules/vite-plus/docs` or online at https://viteplus.dev/guide/.

## Built-in Commands vs Scripts

`vp <name>` runs a built-in command. `vp run <name>` runs a `package.json` script or a `vite.config.ts` task. Scripts cannot overwrite built-ins, so `vp dev` and `vp run dev` may do different things. Check `package.json` and `vite.config.ts` first, and run `vp run <name>` when the project defines a script or task with that name.

## Imports

Import `defineConfig` from `vite-plus` in `vite.config.ts`. Import test APIs (`describe`, `it`/`test`, `expect`, `vi`, hooks) from `vite-plus/test`, not from `vitest` or `@jest/globals`. A single `vite-plus` install provides them; `vp test` resolves its bundled Vitest 5 even if `vitest` is not in `package.json`, so run `tsc` and `vp lint` to catch leftover `vitest` imports that npm hoisting masks.

- Keep test configuration in the `test` block of `vite.config.ts` and remove `vitest.config.*` — Vitest loads `vitest.config.*` before `vite.config.ts` and ignores `test` settings in `vite.config.ts` while it exists.
- Custom matchers (`expect.extend`): declare methods directly on `interface Matchers<R extends void | Promise<void> = void | Promise<void>, T = unknown>` inside `declare module 'vite-plus/test'` with `import 'vite-plus/test'`. Keeping `declare module 'vitest'` requires a direct `vitest` dependency pinned to Vite+'s exact bundled version. Return `R` for synchronous matchers and `Promise<void>` for asynchronous matchers. Avoid legacy `Assertion<T>` declarations that return the received type, `unknown` or `any`. Keep generic defaults identical or `tsc` reports `TS2428`.
- Register jest-dom matchers with `import '@testing-library/jest-dom/vitest'` in a file listed in `test.setupFiles` or in each test file that uses them. The root entry targets Jest. For type checking, include the TypeScript setup file in `tsconfig.json` or add `@testing-library/jest-dom/vitest` to `compilerOptions.types`. The `types` entry loads declarations only. With jest-dom `<8` or `TS2428`/`TS2320` in `node_modules` `.d.ts` files, set `skipLibCheck: true` and verify matcher types in `.ts` files with `@ts-expect-error` probes. For global test types without a direct `vitest` dependency, use `"vite-plus/test/globals"` in `tsconfig.json` `types` instead of `"vitest/globals"`.
- Migrating from Jest? Follow `node_modules/vite-plus/docs/guide/migrate-jest.md`: `vp migrate` does not convert Jest tests or config. Move `jest.config.*` into `test` in `vite.config.ts` (merge `setupFiles` + `setupFilesAfterEnv` into `test.setupFiles`), convert `jest.*` to `vi` from `vite-plus/test`, rewrite `moduleNameMapper` aliases/extension regexes (anchor with `^.*` and absolute paths), remove `'jest'` from `tsconfig` `types`, and uninstall `jest`, `ts-jest`/`babel-jest`, `@types/jest`, and `jest-environment-*`.

## Running Scripts

Run TypeScript and JavaScript files with `vpx <file>`, for example `vpx ./scripts/seed.ts --dry-run`. It handles enums, decorators, JSX, and tsconfig `paths`, so do not add `tsx` or `ts-node` to run scripts. `vpx --watch <file>` reruns the file when a file it uses changes, in place of `tsx watch`. `vp node <file>` runs plain Node.js.

## Tool Versions

Run `vp toolchain` to show versions and relationships in the active Vite+
release. Add a tool name to select part of the graph. For example, run
`vp toolchain vite`. Use `--global` to ignore the local `vite-plus` package. Use
`vp why <package>` to show the package-manager dependency graph.

## Review Checklist

- [ ] Run `vp install` after pulling remote changes and before getting started.
- [ ] Run `vp check` and `vp test` to format, lint, type check and test changes.
- [ ] Check if there are `vite.config.ts` tasks or `package.json` scripts necessary for validation, run via `vp run <script>`.
- [ ] If setup, runtime, or package-manager behavior looks wrong, run `vp env doctor` and include its output when asking for help.

<!--VITE PLUS END-->
