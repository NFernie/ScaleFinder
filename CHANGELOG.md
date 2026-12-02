# Changelog

All notable changes to ScaleFindr are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Routine for agents:** every change to the codebase MUST add an entry under
> `## [Unreleased]` before committing. Group entries under `Added`, `Changed`,
> `Fixed`, `Removed`, `Security`, or `Docs`. See `AGENTS.md`.

Dates below follow the commits that landed the map, Polygon, and Toolbox work.

## [Unreleased]

### Docs

- README describes the full workflow: local import, UTM georeferencing that adds a fixed Polygon, and a short note on each Toolbox tool.
- Changelog keeps the vanilla map and Polygon history and dates it from the commits that introduced it.

### Changed

- **ScaleFindrSTO corporate handoff (2026-12-02).** The branch is polygon import, Toolbox, map, multi-polygon session, PNG snapshot, and UTM export. Planning trees, agent skill folders, and the long-form purpose file were removed; the user workflow now lives in `README.md`. `PRODUCT.md`, `DESIGN.md`, and `AGENTS.md` match that scope.

## [2026-10-01]

### Changed

- Lasso is the outline stroke and does not sample map colour. Dynamic and Static colour matching live on Paint Brush. The Toolbox has six tools.

## [2026-09-29]

### Added

- Lasso can drag a free curve or click corners. Double-click closes the guide. Add to list stores a movable Lasso and leaves a fixed copy of that outline on the map.
- Paint Brush samples the basemap. Dynamic uses the colour under the pointer at each sample. Static compares every sample with the colour under the first point. The choice locks after the first point.
- Radius (8–128 CSS px, default 48) and contrast (0–255, default 32) control the brush.
- After a Polygon or Lasso draft is closed, a corner can be dragged, and a right-click within 12 CSS pixels of a side or corner can add or delete a vertex.
- Toolbox popup is a bento grid of shape icons with hover and focus tooltips, a tool-matched cursor, and edge pan while drawing.
- Polygon and Ruler show a rubber-band from the last corner to the pointer, behind the cursor.
- Polygons sidebar: Extent and Outline start closed, rotation then file name then controls, Centre on fixed when it can run, and hover tooltips.

### Fixed

- Lasso accepts a same-colour fill that reaches the raster edge.
- Basemap sampling waits for a repaint when the map is idle and rejects an empty WebGL canvas.
- Centre on fixed flies to the fixed anchor at the current zoom. Its name list closes when it can no longer run.

## [2026-09-28]

### Added

- Toolbox on the map replaces Measure. Tools: Polygon, Ruler, Lasso, Circle, and Square.
- Circle builds a ground ring from a centre and a rim. Square draws a rectangle or a square on the longer side. Ruler sums open ground segments and does not close into an area.

### Changed

- Polygon in the Toolbox keeps the earlier ruler behaviour: Done keeps the chain open, double-click closes it and shows area, Add to list copies the shape into the session.

## [2026-09-24]

### Added

- A movable Polygon rotates around its centre by dragging the reference edge or by typing that edge’s compass bearing. Re-centre restores the bearing from when it was added. A fixed Polygon does not rotate.
- Each Polygon can be renamed.
- Export downloads UTM easting and northing for where the Polygon sits, with Z set to 0. Export selected writes switched-on Polygons that share the first selected zone into one file.
- Importing that UTM file adds a local Polygon and a fixed twin that stays on the globe. The zone comment is `# UTM <zone><N|S>`. Columns are `Poly,Vert,X,Y,Z` (`Vert` or `Vertices`). Parts with fewer than three points are left out.
- The sidebar edge can be dragged on a wide screen until reload.

### Fixed

- A tab-separated `.txt` UTM file imports as a local Polygon and a fixed twin.

## [2026-09-23]

### Added

- A session can hold several Polygons. Each keeps its own centre, colour, and import unit. Import adds a row. Switching one off hides it. Delete removes it. Re-centre stacks the selected Polygons on the first selected centre.
- Map measurement: ground segments, and once closed, area in square metres. Add to list stores the shape as a measured Polygon.
- On-screen name ScaleFindr. Planform figures can be shown or hidden per Polygon. Hovering a figure shows a short note and the equation. "Equivalent square side" is the square root of the planform area.
- Choosing a region moves every selected Polygon onto that region.

### Changed

- A file that fails to parse leaves Polygons already in the list.
- Phone layout keeps a usable map height, safe areas, and 16px fields. The scale bar is centred on the bottom edge. Region and ScaleFindr labels sit clear of the zoom controls.

### Fixed

- A double-click that closes a measurement does not store a second copy of the last corner.

## [2026-09-22]

### Added

- Vite + React + TypeScript + Tailwind app.
- Pure `src/core/` modules with unit tests: `parseFile` (`.txt` / `.csv` XYZ), `geometry` (area, centroid, bounding box, span), `projection` (geodesic true-scale placement), `units`, and `format`.
- MapLibre map, MapTiler basemap with keyless OpenFreeMap fallback, curated regions, optional MapTiler geocoding, and a draggable true-scale Polygon overlay.
- Import panel (file drop, unit selector, samples), true-shape preview, scale readout, and region search.
- Framed PNG snapshot export.
- Two sample polygons in `public/samples/`.
- `netlify.toml` static SPA host.
- `AGENTS.md`, `PRODUCT.md`, and this changelog.
