# ScaleFindr

Superimpose a **true-scale field polygon** over a MapLibre world map to compare it with a real river or delta, then export a framed snapshot for a geological study.

See [`PRODUCT.md`](PRODUCT.md) for the product record and [`DESIGN.md`](DESIGN.md) for interface tokens and layout.

## What it is for

A geologist often has a planform outline (a field, a reservoir body, a mapped depositional element) as local X, Y, Z metres from GIS. It is hard to judge how large that outline is until it sits, at true ground scale, next to a familiar coast. ScaleFindr does that comparison in the browser. Nothing is saved after the tab closes.

## Workflow

1. **Prepare a file** (see [Import files](#import-files) below).
2. **Import** it. The sidebar shows planform area, max span, and equivalent square side. Units default to metres; you can switch the import unit to feet or kilometres before loading a local file.
3. **Find a region.** Pan the map, or search. Quick links cover major deltas and rivers. Worldwide search needs a MapTiler key.
4. **Place the outline.** A local file is centred on wherever the map is looking, at true ground scale. Drag it, rotate a movable Polygon, or use **Re-centre** and **Centre on fixed** to line several outlines up.
5. **Draw or measure** with the Toolbox if you want a comparison shape or a ground distance on the same map.
6. **Export** a framed PNG (basemap, Polygon, scale bar, and region label) or a UTM table of the outlines that are switched on.

A session can hold several Polygons. Each keeps its own colour, centre, and the unit it was imported with. Switching one off hides it on the map. Delete removes it from the list.

## Georeferencing

ScaleFindr does not reproject named CRS or EPSG codes. It uses two placements:

**Local metres (movable).** Rows are offsets in a local projected plane. The centroid is dropped on the current map centre. Each vertex is then placed with a great-circle distance and bearing from that centre, so ground distances stay true at any latitude, including where the Web Mercator basemap stretches. You can drag the outline and rotate it around its centre. The compass bearing on the row is the direction of the edge chosen when the Polygon was added. **Re-centre** restores that bearing.

**UTM easting and northing (fixed twin).** When the file is a UTM table with a zone (see below), ScaleFindr adds two rows:

- A **movable** Polygon, centred on the current map view, so you can still compare the shape elsewhere.
- A **fixed** Polygon, named `your-file.csv (fixed)`. Its centre is the geographic point of the UTM centroid in that zone. It stays on the globe: it does not drag or rotate. **Centre on fixed** flies the map to that anchor and copies it onto the switched-on movable Polygons.

Z is kept in the file and ignored for the planform. UTM export writes Z as 0. A Polygon too close to a pole cannot be exported as UTM. Several switched-on Polygons can share one export only when they sit in the same UTM zone; others are left out of that file.

## Import files

Two shapes are recognised. Delimiters may be comma, tab, semicolon, or whitespace. Blank lines and lines starting with `#` are skipped, except the UTM zone comment.

### Local XYZ (movable only)

At least three rows of `X, Y` or `X, Y, Z`. An optional header row is skipped when the first cell is not a number. Set **m / ft / km** in the sidebar before import; that unit is stored on the Polygon.

```text
X,Y,Z
0,0,0
2500,0,0
2500,1800,0
0,1800,0
```

The outline appears at the current map centre. Move the map first if you want it to land on a particular coast.

### UTM table (movable plus fixed)

This is the file ScaleFindr writes from **Export**, and the file to prepare when you want a **fixed** Polygon on its real location.

Requirements:

- A comment on its own line: `# UTM 36N` or `# UTM 54S` (zone number and `N` or `S`). Without this line the table still imports as local coordinates only, and the app notes that no fixed Polygon was added.
- A header containing `X`, `Y`, and either `Vert` or `Vertices`. `Z` is optional. `Poly` or `PolyNumber` groups holes or separate parts; parts with fewer than three vertices are dropped.
- `X` and `Y` are **UTM easting and northing in metres** in that zone.

```text
# UTM 36N
Poly,Vert,X,Y,Z
1,1,500000.00,4500000.00,0
1,2,502500.00,4500000.00,0
1,3,502500.00,4501800.00,0
1,4,500000.00,4501800.00,0
```

Importing that file adds `utm-field.csv` (movable, on the current view) and `utm-field.csv (fixed)` (locked to the UTM centroid). You can rename either row. Exporting a Polygon again produces the same kind of table for wherever it sits now.

## Toolbox

The Toolbox sits on the map (top left) and replaces a single measure button. Drawings last for the browser session only. They do not edit the basemap.

| Tool | What it does |
| --- | --- |
| **Polygon** | Click corners. Done keeps the chain open and shows each ground segment and the total. Double-click closes it and adds the area. **Add to list** copies the closed shape into the session. |
| **Ruler** | Click to measure ground distance along a path. The chain stays open. It does not close into an area. |
| **Circle** | First click sets the centre, second click sets the radius. **Add to list** stores the ring. |
| **Square** | Two clicks mark opposite corners. The readout can switch between a square (on the longer side) and a rectangle. |
| **Lasso** | Draw an outline by dragging or clicking. It does not sample map colour. Double-click closes it. **Add to list** stores a movable copy and leaves a fixed copy of that outline on the map. |
| **Paint Brush** | Paint a same-colour patch. **Dynamic** joins similar colours using the colour under the pointer at each sample. **Static** compares every sample with the colour under the first point. The choice locks after the first point. Radius and contrast set how wide and how strict the match is. Double-click closes the guide. |

After a Polygon or Lasso draft is closed, and before **Add to list**, you can drag a corner. A right-click within 12 pixels of a side or corner can add or delete a vertex (at least three corners must remain).

While a tool is active the map uses a matching cursor (crosshair, circle, square, or brush ring) and pans when the pointer sits in the edge band, so you can keep drawing without leaving the view.

## Tech stack

- Vite + React 18 + TypeScript + Tailwind CSS
- MapLibre GL JS via `react-map-gl/maplibre`
- `html-to-image` for PNG export
- Vitest + Testing Library

Scale, parsing, and projection live in [`src/core`](src/core) with no React dependency (`parseFile`, `geometry`, `projection`, `utm`, `units`).

## Getting started

Requires **Node.js 22** (or a newer LTS).

```bash
npm ci
npm run dev        # http://localhost:5173
```

### MapTiler key (optional)

A MapTiler key enables the MapTiler basemap and worldwide search. Put it in `.env` (see [`.env.example`](.env.example)):

```bash
echo "VITE_MAPTILER_KEY=your_key_here" > .env
```

Without a key, ScaleFindr uses the keyless **OpenFreeMap** basemap.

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

```bash
npm ci
npm run build
```

Serve `dist/` as a static site. Send unknown paths to `index.html` (this repo’s `netlify.toml` does that on Netlify). Set `VITE_MAPTILER_KEY` at **build** time if you want MapTiler; otherwise the build uses OpenFreeMap.

## Sample data

Two local sample polygons live in [`public/samples`](public/samples) and can be loaded from the sidebar (“Load a sample”). They are movable outlines, not UTM fixed twins.

## For agents

Read [`AGENTS.md`](AGENTS.md) for build commands, testing expectations, and the `CHANGELOG.md` update routine.
