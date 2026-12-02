# AGENTS.md — ScaleFindr

Guidance for AI agents working in this repository. Read this first, then read
[`PRODUCT.md`](PRODUCT.md) before making changes. When [`DESIGN.md`](DESIGN.md)
exists, read it before any UI change.

## What this project is

ScaleFindr is a Vite + React + TypeScript + Tailwind web app for superimposing a
true-scale field polygon over a MapLibre world map to compare it against real
geographical regions. `PRODUCT.md` is the durable product record. Design tokens
and layout rules live in [`DESIGN.md`](DESIGN.md).

## Golden rules

1. **Read the product record first.** `PRODUCT.md` is the durable record of who
   the product is for and what v1 may do. Do not add features outside it without
   agreement. When `DESIGN.md` exists, UI work follows it.
2. **Always update `CHANGELOG.md`.** Every code change adds an entry under
   `## [Unreleased]` (Keep a Changelog format) before you commit. This is a hard
   routine, not optional.
3. **Keep the core pure.** Geometry, parsing, projection and unit logic live in
   `src/core/` with no React/DOM dependencies and are unit-tested.

## Tech stack & key libraries

- Vite, React 18, TypeScript, Tailwind CSS.
- MapLibre GL JS via `react-map-gl/maplibre`; `html-to-image` for snapshot export.
- Geodesic geometry is implemented in-repo (`src/core/projection.ts`) with no
  external geo dependency.
- Basemap: MapTiler (`VITE_MAPTILER_KEY`) with a keyless OpenFreeMap dev fallback.

## Commands

| Command | Purpose |
| --- | --- |
| `npm install` / `npm ci` | Install dependencies |
| `npm run dev` | Vite dev server on `0.0.0.0:5173` |
| `npm run build` | Type-check + production build to `dist/` |
| `npm run preview` | Serve the production build |
| `npm run test` | Run the Vitest suite once |
| `npm run lint` | ESLint |
| `npm run typecheck` | Type-check without emit |

## Testing expectations

- Add/extend **Vitest** unit tests for anything in `src/core/` (parsing,
  geometry, projection, units) and component tests for import/preview flows.
- MapLibre WebGL is not covered by jsdom — validate map/overlay/snapshot behaviour
  with **manual GUI testing** when you change map UI.
- Ensure `npm run lint`, `npm run typecheck`, `npm run test`, and `npm run build`
  pass before considering work complete.

## Hosting

- Deploys to **Netlify** as a static SPA (`dist/`, SPA redirect to `index.html`).
- No backend in v1. If persistence is added later, use Supabase rather than
  ad-hoc storage.