# CLAUDE.md

## Project context

React 18 and TypeScript frontend for Metanome, including DPQL workflows, data profiling results and interactive visualizations. The backend is a separate service.

## Architecture

- src/api: Axios client, endpoint definitions, adapters, React Query hooks and types.
- src/pages: routes, DPQL console, history and run details.
- src/components: reusable UI, tables and D3 visualizations.
- src/utils: helpers including DPQL graph processing.
- src/integration and colocated __tests__: Vitest tests.
- playwright: browser tests.

## Development commands

- npm ci
- npm run dev (Vite port 5173)
- npm run build
- npx vitest run
- npm run e2e (requires compatible Playwright tooling; check test prerequisites)

Backend defaults to localhost:5172; VITE_API_URL and VITE_API_PORT configure the API origin, and VITE_API_PROXY configures the Vite proxy. Never put secrets in VITE_* variables: they can be exposed in the browser.

## Working conventions

- Inspect existing code and tests before changing behavior.
- Prefer small, typed changes consistent with nearby code.
- Preserve API contracts, DPQL semantics and result visualization behavior.
- Add regression tests for bug fixes; use mocks where appropriate.
- Run build and unit tests before proposing a change; report failures accurately.
- Do not delete files, rewrite history, expose private data or modify unrelated code.
- Do not commit credentials, real datasets, generated artifacts or local environment files.
- Keep upstream attribution and licensing intact.
- Ask before destructive operations or major dependency upgrades.
