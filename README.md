# ScaleFindr

Superimpose a **true-scale field polygon** over a MapLibre world map to compare it against real geographical regions — deltas, river systems, and more — then export a framed snapshot for geological studies.

See [`PRODUCT.md`](PRODUCT.md) for the durable product record and [`DESIGN.md`](DESIGN.md) for interface tokens and layout.

## What it does

1. **Import** a polygon from a `.txt` / `.csv` file of `X, Y[, Z]` values in a local projected space (metres by default; ft / km selectable).
2. **Preview** the true-shape polygon with its planform area, max span, and characteristic length.
3. **Find a region** on the MapLibre map (quick-links for major deltas and rivers; worldwide search when a MapTiler key is set).
4. **Superimpose** the polygon at **true ground scale** and drag it to reposition — the map's scale bar and the polygon's stated size stay in agreement.
5. **Draw and measure** on the map with the Toolbox (Polygon, Ruler, Circle, Square, Lasso, Paint Brush) without altering the basemap.
6. **Export** a framed PNG snapshot (basemap + polygon + region label) or UTM coordinates for polygons on the map.

### Typical workflow

You already have (or export from GIS) a planform outline as rows of `X, Y, Z` in local metres. Import the file, read the area and dimensions in the sidebar, pan or search to a familiar delta or river, drag the overlay into place, optionally add comparison outlines with the Toolbox, then export a PNG for a report or slide.

Nothing is saved after you close the browser tab: several Polygons can share one session, each with its own colour, centre, and import unit, but there is no account or project library in v1.

## Tech stack

- Vite + React 18 + TypeScript + Tailwind CSS
- MapLibre GL JS via `react-map-gl/maplibre`
- `html-to-image` for PNG export
- Vitest + Testing Library

The scale logic is a pure, dependency-free TypeScript core in [`src/core`](src/core) (`parseFile`, `geometry`, `projection`, `units`), unit tested independently of React and the map.

## Getting started

Requires **Node.js 22** (or newer LTS).

```bash
npm ci
npm run dev        # http://localhost:5173
```

### MapTiler key (optional in dev)

Production builds use a MapTiler basemap and worldwide search when a key is set. Provide it via a `.env` file (see [`.env.example`](.env.example)) or the environment:

```bash
echo "VITE_MAPTILER_KEY=your_key_here" > .env
```

Without a key, ScaleFindr falls back to the keyless **OpenFreeMap** basemap, so the app is fully usable in development.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Vite dev server (`0.0.0.0:5173`) |
| `npm run build` | Type-check + production build to `dist/` |
| `npm run preview` | Serve the production build (`0.0.0.0:4173`) |
| `npm run test` | Run the Vitest suite once |
| `npm run lint` | ESLint |
| `npm run typecheck` | Type-check without emitting |

## Corporate / static deploy

Build and serve the SPA output:

```bash
npm ci
npm run build
```

Serve the contents of `dist/` with a static host. Configure a **fallback to `index.html`** for client-side routes (Netlify does this via `netlify.toml` in this repo). Set `VITE_MAPTILER_KEY` at build time if you want MapTiler; otherwise the build uses OpenFreeMap.

## Sample data

Two sample polygons are in [`public/samples`](public/samples) and are also loadable from the UI ("Load a sample").

## For agents

Read [`AGENTS.md`](AGENTS.md) for build commands, testing expectations, and the `CHANGELOG.md` update routine. Deploys to Netlify (see `netlify.toml`).