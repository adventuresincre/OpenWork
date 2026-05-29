# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

OpenWork is an open-source alternative to Claude Cowork/Codex: a desktop app (and server/CLI) for running agents, skills, and MCP. It is a control surface on top of **OpenCode** — anything OpenCode can do is available in OpenWork even before a dedicated UI exists ("ejectable"). See `AGENTS.md` for product philosophy.

## Toolchain & Setup

This is a **pnpm + Turbo monorepo**. The toolchain is strict:

- **pnpm** only — never npm or yarn. Version pinned to `pnpm@11.4.0`.
- **Node 24** (`.nvmrc`).
- **Bun 1.3.9+** — the server, orchestrator, router, and many test scripts run on Bun (`bun --version` to verify it's on PATH).
- **OpenCode CLI** (`opencode`) on PATH; the embedded version is pinned in `constants.json` (currently `v1.15.12`).
- Desktop builds additionally need native build deps (Linux: WebKitGTK 4.1 dev packages).

Install once per checkout: `pnpm install` (use `--frozen-lockfile` to match CI). `pnpm-workspace.yaml` enforces a `minimumReleaseAge` on dependencies, so newly-published packages are excluded from updates for ~3 days.

## Common Commands

Run from the repo root unless noted:

| Task | Command |
|------|---------|
| Desktop dev (Electron) | `pnpm dev` |
| Web UI only | `pnpm dev:ui` |
| Typecheck (the app) | `pnpm typecheck` |
| Build desktop | `pnpm build` |
| Build web UI | `pnpm build:ui` |
| Full e2e suite | `pnpm test:e2e` |
| Server tests | `pnpm --filter openwork-server test` |
| Orchestrator router test | `pnpm test:orchestrator` |

`pnpm dev` and all `dev*` entrypoints automatically set `OPENWORK_DEV_MODE=1`, which isolates OpenCode state (config/auth/data) from your personal global OpenCode install — local testing never touches your real config.

### Tests

Most root-level tests delegate to `@openwork/app` and are standalone Node/Bun scripts in `apps/app/scripts/` (not a single test runner). To run one in isolation, call its root script directly, e.g.:

- `pnpm test:health`, `pnpm test:sessions`, `pnpm test:events`, `pnpm test:todos`, `pnpm test:permissions`, `pnpm test:fs-engine`, `pnpm test:session-switch`
- `pnpm test:refactor` = `typecheck` + `test:health` + `test:sessions` (quick sanity gate)

Bun-based unit tests run with `bun test <file>` (e.g. `pnpm --filter openwork-server test` → `bun test`). To run a single Bun test file: `bun test apps/server/src/<file>.test.ts`.

### Den (cloud / enterprise) local stack

The `ee/` apps (the "Den" control plane) need MySQL:

```bash
pnpm dev:den:mysql      # start local MySQL via docker compose
pnpm dev:den:db-push    # push Drizzle schema
pnpm dev:den            # run the local Den stack (api + web + inference)
pnpm dev:den:seed-demo  # seed a demo org (login alex@acme.test / OpenWorkDemo123!)
```

The composite `dev:den*` scripts in `package.json` wire up the many `DEN_*` ports/secrets — read those scripts rather than setting env vars by hand.

## Architecture

### Runtime model (host stack)

OpenWork's core idea: the UI is a **client of the OpenWork server API surface** — it does not reimplement agent behavior. In **Host mode** a local stack runs on the user's machine and the UI connects to it:

- Default runtime: `openwork` (the **orchestrator**), which coordinates `opencode`, `openwork-server`, and optionally `opencode-router`.
- Fallback runtime: `direct`, where the desktop spawns `opencode serve` directly.

The UI talks to the server via `@opencode-ai/sdk/v2/client`: create/list sessions, send prompts, subscribe to **SSE** (`/event`) for real-time streaming, read todos (the "execution plan"), and answer permission requests. Host mode binds to `127.0.0.1` by default.

### Workspace layout

**`apps/`**
- `app` (`@openwork/app`) — the front-end UI: **Vite + React 19**, Tailwind, shadcn/ui (Base UI), TanStack Query, Zustand, i18n. This is the shared UI for both web and desktop. `src/app/` holds non-component app logic (mcp, theme, cloud, data); reusable UI lives in `src/components`.
- `desktop` (`@openwork/desktop`) — the **Electron** desktop shell that wraps `apps/app` and bundles `openwork-server` as a sidecar. (Note: the README still references Tauri in places; the actual shell is Electron — `electron/main.mjs`, `electron-builder.yml`, `scripts/prepare-sidecar.mjs`.)
- `server` (`openwork-server`) — **Bun** server implementing the OpenWork server API surface (sessions, artifacts, workspace files).
- `orchestrator` (`openwork-orchestrator`) — the CLI host that boots the full local stack; published to npm and embeddable as a sidecar.
- `opencode-router` (`opencode-router`) — request router fronting OpenCode.
- `ui-demo` — isolated UI component playground.

**`packages/`**
- `ui` (`@openwork/ui`) — shared shadcn component library. **Built as a prebuild step** for the app (`prebuild`/`pretypecheck` run `pnpm --dir ../../packages/ui build`), so build it first if you see missing-export errors.
- `types` (`@openwork/types`), `email` (`@openwork/email`), `handsfree` (`@openwork/handsfree`), `openwork-ui-mcp` (an MCP server exposing the UI), `docs`.

**`ee/`** — enterprise edition under a separate `LICENSE`. The "Den" is the hosted/cloud control plane (worker provisioning, auth, billing, inference proxy):
- `apps/den-api` (`@openwork-ee/den-api`) — **Hono** control plane, foldered route surface (auth, billing, worker provisioning). The active implementation (formerly `den-controller`).
- `apps/den-web` (`@openwork-ee/den-web`) — **Next.js** frontend for `app.openworklabs.com` (signup, org/billing, connecting cloud workers, desktop handoff). Proxies to the API via `/api/den/*` and auth via `/api/auth/*`.
- `apps/inference`, `den-worker-proxy`, `den-worker-runtime`, `den-controller`, `landing`.
- `packages/den-db` (`@openwork-ee/den-db`) — **Drizzle** schema against MySQL. `packages/utils`.

### Extending OpenCode (skills / plugins)

OpenCode is extended via `opencode.json` (project: `<workspace>/opencode.json`; global: `~/.config/opencode/opencode.json`). This repo's own OpenCode config lives in `.opencode/` — `skills/`, `agents/`, `commands/`, and `opencode.json`. The Skills manager in the app reads/writes these. Desktop process-boundary code (preload bridges, runtime, remote-workspace handling) lives in `apps/desktop/electron/`.

## Conventions (from AGENTS.md)

- **TypeScript**: never use `any`, typecasts, or `as` unless 100% necessary. Avoid fallback expressions when types/control flow already guarantee a value.
- **UI**: prefer existing `@/components`; new components use shadcn/ui (Base UI). Assume most end users are **non-technical**.
- **Stack defaults** when uncertain: Tailwind, TypeScript, React, shadcn/ui (Base UI), TanStack Query, Zustand, Zod, Drizzle, Better-Auth.
- **Smallest possible diff** — solve simply, then make the change smaller again. If asked to do too much at once, stop and say so.

## Pull Requests

PRs are expected to move fast on evidence. When opening one:

- Run tests and **report the exact commands + results** in the PR body. If you can't run them, say so and give the reviewer reproduction steps.
- Include evidence of the end-to-end flow — a short screen recording is preferred, screenshots acceptable.
- Use `.github/pull_request_template.md`. Classify any CI failures as either code regressions or external/environment/auth blockers.
- PRDs live under `prds/` (the README's `apps/app/pr/<name>.md` path is stale).

See also `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`.
