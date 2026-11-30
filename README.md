# Metanome Frontend – React & TypeScript

Bachelor's thesis project: **Modernizing the Metanome UI with DPQL Integration** — Philipps University Marburg.

## Overview

A modern frontend for the Metanome data profiling platform, with an emphasis on DPQL workflows, interactive results and maintainable frontend architecture.

## Features

- DPQL console, execution history and run details
- REST API integration with Axios and TanStack React Query
- Interactive functional dependency visualizations using D3.js
- Virtualized tables for large result sets
- Unit, integration and browser tests using Vitest and Playwright

## Technology stack

React 18 · TypeScript · Vite · Tailwind CSS · D3.js · Axios · TanStack React Query · Vitest · Testing Library · Playwright · Nginx configuration

## Getting started

Use a Node.js version compatible with the project dependencies.

```bash
npm ci
npm run dev
```

A compatible Metanome backend is required for API-dependent functionality.

## Build and testing

```bash
npm run build
npx vitest run
npx playwright install
npm run e2e
```

Browser tests may require a running application and backend. Consult the Playwright configuration before running them.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/api/` | API clients, hooks and types |
| `src/components/` | Reusable UI and visualization components |
| `src/pages/` | Application pages and DPQL workflows |
| `src/integration/` | Integration tests |
| `playwright/` | Browser testing assets |

## My contribution

My thesis work focused on frontend modernization, DPQL integration, data visualization, performance and automated testing. This repository is a frontend component of the wider Metanome project, not a standalone implementation of the entire platform.

## Original project information and attribution

# Metanome Frontend

The frontend is part of the [Metanome project](https://hpi.de/naumann/projects/data-profiling-and-analytics/metanome-data-profiling.html)
which is a joint project between the Hasso-Plattner-Institute ([HPI](http://www.hpi.de)) and the Qatar Computing Research Institute ([QCRI](http://www.qcri.org)).
The frontend enables users to interact with the [Metanome platform](https://github.com/HPI-Information-Systems/Metanome).

More information about the [Metanome platform](https://github.com/HPI-Information-Systems/Metanome) can be found in the corresponding repository.

The Metanome frontend is supplied under Apache License. You can use and extend the frontend to interact with the Metanome platform.