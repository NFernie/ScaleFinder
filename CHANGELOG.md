# Changelog

All notable changes to ScaleFinder are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Routine for agents:** every change to the codebase MUST add an entry under
> `## [Unreleased]` before committing. Group entries under `Added`, `Changed`,
> `Fixed`, `Removed`, `Security`, or `Docs`. See `AGENTS.md` for the workflow.

## [Unreleased]

### Removed

- **ScaleFindrSTO corporate handoff:** All Three.js Wf / asymmetric / Tfw schematic pins, panels, scene cores, geometry modules, and related tests. Dependencies `three` and `@types/three`. Agent skill trees (`.cursor/`, `.impeccable/`), `docs/superpowers/`, `features/`, `WORKFLOW.md`, and `ScaleFinderPurpose.md` (purpose merged into `README.md`). The app is polygon import, map, Toolbox, multi-polygon session, PNG snapshot, and UTM export only.

### Added

- Schematic camera frame helpers: `fitDistance`, `ZoomLimits`, optional limits on `zoomDistance`, `clampTargetInsideSphere`, and `frameCameraKeepingDirection` in `schematicFrame.ts`.
- Each beach-ridge set in the Wf, asymmetric, and Tfw scenes has a stone shale under each swale (`e-shale-*`, `BRShaleGeometry.ts`). The sides follow the same facing hypotenuses as the swale. The wedge fills from just under the swale down to the ridge bases, and stops where those faces meet, so a tapering loft is thin beside the channel and thick at the tip. A uniform convex loft meets just under the swale along the whole arc, so that shale runs from the bases up to the meeting.
- Each beach-ridge set in the Wf, asymmetric, and Tfw scenes has a green swale between consecutive ridges (`e-swale-*`). The top follows the two crest lines of that pair, using the loft already on those ridges (symmetric, asymmetric, or convex-seaward). The sides follow the facing hypotenuses down to the top of the water slab.

### Fixed

- Opening the Tfw schematic no longer freezes the page. The dialog paints before the scene is built, and the beach-ridge overlap check reuses each ridge’s cross-sections instead of rebuilding them for every sample.
- The shale stays in the open gap between a beach ridge and the next seaward ridge. Its sides follow that pair’s facing hypotenuses, and where any beach ridge crosses the gap the wedge stops at the mesh.
- The Wf schematic resize handle is a visible corner mark on the top-left of the view, with a resize cursor. Dragging it, or the arrow keys, still changes the view.
- Wf schematic resize minimum follows `initialSchematicFrame` after the map grows again, so the floor is not stuck at a width from when the map was smaller.
- Wf schematic wheel zoom takes one detent as one step. A line or page wheel steps once, a pixel wheel steps after about 100px, and a zero deltaY does not zoom. The frame budget keeps a 12px top and left inset, and uses a measured bottom or right wrapper gap when that gap is already larger, so a home indicator is not subtracted twice.
- Wf schematic panel width includes its 1px border so the view matches the frame. Zoom focus rings stay outside the stack. A WebGL startup failure keeps the caption, Explode slider, and full text list.
- Wf schematic label fade uses inverted CSS `ease-out` cubic-bezier(0, 0, 0.58, 1) so opacity stays within 0–1 instead of overshooting when time was treated as the Bezier parameter.
- Wf schematic panel open size uses `initialSchematicFrame` so a short map caps height (and minimum width) to the largest 328∶224 box that fits the 12px inset, not only when width is below 328.
- Wf schematic resize limits use the map column’s size (not the shrink-wrapped panel wrapper) and subtract title, caption, Explode, and padding from the height budget so the panel stays inset inside the map.

### Changed

- Wf, asymmetric, and Tfw schematic Explode opens the four taxonomy scales in three equal slider stages: element complexes separate in the ground plane about the water slab, one element set per complex rises, then the elements of each risen set spread in a ring. `sceneAt` delegates placement and labels to `applyExplode` in `src/core/explode.ts` (replacing radial `EXPLODE_SPREAD`). Four ECS/EC/ES/E markers under the track, stage text on `aria-valuetext`, and taxonomy label-only bodies omitted from the WebGL-failure list; `PANEL_VERTICAL_CHROME_FALLBACK_PX` rises for the marker row. The WebGL view measures a full-explode bounding sphere at mount, derives per-scene zoom limits and `camera.far`, clamps pan to that sphere, and re-frames without animation when the slider moves (not on open or pin switch).
- The Tfw tidal channel is fully opaque (transparency 0%).
- Beach-ridge cross-sections keep their plan centreline and gain three Z sets joined by a sigmoid. The top third is 30% thicker, then that thickness tapers to half through the middle third and to 33% at the toe. End caps are ear-clipped so the diagonals stay inside the section. The swale still fills the open gap down to the water slab, stopping where the thicker top set closes it. The shale runs from that swale base to the ridge bases: thin or absent in the top set, thicker in the mid set, and thickest in the toe set.
- The swale fills only the open gap above the water slab. The crest edge follows the ridge step-down, the sides trace the facing hypotenuses down to the slab top, and any connector that would enter a beach-ridge mesh is left out.
- The half-channel mesh is lofted like the tidal channel: arc rings along its length, deck strips, and end caps with the same winding. The earlier single lid had one triangle facing down, so a top-down view hid half the channel.
- The Tfw tidal complexes `ec-mouth` and `ec-mouth-sea` each move landward along the channel by one beach-ridge step (0.34) relative to the complex landward of them. That closes the gap the fifth ridge opened when the seaward fan followed the new channel tip, so each overlaps the landward complex by the centreline amount the Wf fans had before that ridge.
- The symmetric Wf scene, the asymmetric scene, and the Tfw half channel gain a third mouth-bar complex at the seaward end of the existing mouth-bar complex (`ec-mouth-dist`, and `ec-mouth-l-dist` on the half channel). Its inner-pair overlap is half the source fan’s overlap (0.36 → 0.18), so the fan spreads wider in X. It is not drawn on the Tfw tidal channel.
- Beach-ridge faces in the Wf, asymmetric, and Tfw scenes are twice as long along the seaward hypotenuse. The crest stays put. The base drops by one crest height and moves seaward on the same angle. The base Z thickness does not change.
- Beach-ridge complexes in the Wf, asymmetric, and Tfw scenes have five ridges per flank. The landward ridge stays at nested Y 0.04. Each more seaward ridge drops at the mouth-bar fan’s dy/dz (about 0.0114 per 0.34 channel-end step). Index 4 is the deepest and most seaward.
- The Tfw tidal channel has three mouth-bar element complexes (proximal, middle seaward, and a third seaward fan copied from the middle with the same land→sea Y/Z step). The middle fan starts at half the Wf alongshore overlap, then the inner-pair centre gap shrinks **30%** (~**0.276** overlap). Outer bar yaws double toward ±X and taper to the channel axis at the centre; the Wf fan yaw on each bar doubles as well.
- The Tfw scene adds a symmetric beach-ridge complex on the left of the half channel, copying the Wf left-flank offsets and yaw. The Tfw water slab grows to cover that extended section, and still covers the original 8×6 slab. The Wf and asymmetric slabs stay 8×6.
- The Tfw left half channel is twice the convex-set tip-to-tip length, the extra length landward. A second half channel runs from that landward end to the tidal channel’s landward tip. A mouth-bar complex on the half channel copies the Wf mouth-bar offsets.
- The Tfw tidal channel turns 45° toward the left beach ridges from the landward tip to the flare start. The flare stays on the channel axis. The convex left flank moves landward by half one beach-ridge mesh width, and each channel end overlaps the left wall by 10% of the local channel width. The left half channel lines up with the most seaward convex ridge and runs landward along that set’s outer edge.
- The Tfw tidal channel floor dips toward +Z: the landward tip stays at the semicircle depth, and the dip angle is 20% steeper than the angle from that floor down to the most landward mouth-bar base, so the seaward tip sits deeper.
- The Tfw tidal channel seaward opening is **10×** the landward width, still centred on the channel axis. The flare length is **1.2×** `CHANNEL_LENGTH`, so it starts further landward. From that flare start to the seaward tip the curved base keeps one depth, and the floor sits on the base of the most landward mouth bar. Landward of the flare the section stays a semicircle. Outward winding puts the orange material on the flat top, the arc, and both end caps out to those dimensions. Beach-ridge channel ends stay on the new walls. Mouth bars keep the same fraction of the local half-width.
- The Tfw left flank (`BRconvexSW`) keeps the asymmetric right flank’s Z stack and yaw, mirrored onto the tidal channel’s left wall. A half channel (`e-channel-l`) sits one radius left of that set’s outer tip and runs landward until its landward end meets the tidal channel’s landward left wall.
- The tidal channel is 1.5× the half-channel length, with the extra length landward. Width stays at the half-channel width on that landward extension, then flares on a curve concave toward the centre.
- The Tfw schematic (`tfwEcsSchematic`) yaws the tidal channel and left beach ridges **+15°** toward **+X**. The **−X** ridge stack shifts landward by **0.5** channel-end Z thicknesses while keeping the Wf stack spacing. The **+X** stack stays on the Wf **Z** positions. Each channel end sits on the yawed funnel wall. The mouth-bar complex is swung onto the channel centreline. Mouth-bar yaws follow that axis, plus each fan’s Wf offset, plus an outward yaw from **0°** on the axis to **5°** on the outer bars. The seaward mouth-bar fan is spread to half the Wf alongshore overlap; the landward fan keeps the Wf overlap of **0.36**.

### Added

- `deltaplain.ts` adds a green opaque delta plain to the Tfw scene. Its top aligns with the crest of the most landward beach ridge, above the water slab. Its seaward edge follows the landward toe of each beach-ridge set, channels are cut out, and it runs to the landward edge of the water slab.
- `BRconvexSW` (`src/ui/brConvexSwgeometry.ts`) is a beach-ridge bow, convex toward seaward, with half the height of the earlier semicircular U and the same cross-section from tip to tip. The Tfw left flank (`e-ridge-l-*`) draws it. The right flank stays asymmetric.
- A pin at latitude -19.984295231442236, longitude 119.165775381814 opens `TfwECSschematic`. The scene keeps the Wf element-complex stack. The channel is the tidal funnel. Both beach-ridge flanks use the asymmetric mesh, shifted so each channel end follows the funnel wall. Mouth bars keep the Wf arrangement.
- `src/ui/tidalChannelGeometry.ts` builds a funnel tidal channel: half-cylinder cross-section (flat top, curved base), 1.5× the half-channel length. The Tfw scene uses it for the channel. The seaward opening and flare length are recorded under Changed.

### Removed

- The symmetric beach-ridge complex to the right of the Tfw asymmetric flank (`ec-ridge-sr`, `e-ridge-sr-*`) is no longer in the scene. `BRconcaveSW` is not drawn either.

### Docs

- `DESIGN.md`, `features/elementmeshlist.md`, `features/wfpaneldesignsummary.md`, and `features/schematic_module.md` record the three-stage taxonomy explode (`src/core/explode.ts`), slider markers, camera auto-frame, and label-only taxonomy bodies.
- `features/elementmeshlist.md` states the four scales in full. An element is one mesh. An element set is three mouth bars, or one beach ridge plus its landward swale and shale where that gap exists. An element complex is one beach-ridge flank with all of its swales and shales, or one mouth-bar fan (proximal, mid, or distal). An element complex set is one scene (`wf`, `asym`, or `tfw`). Scene-graph group ids stay as stored, and the taxonomy says where one id covers more than one set or complex. `.cursor/rules/elementmeshlist-sync.mdc` uses the same meanings.
- `features/elementmeshlist.md` records the E / ES / EC / ECS build for each scene (what each scale is created from, and how many elements sit inside it) and a Scale column on each mesh row. `.cursor/rules/elementmeshlist-sync.mdc` requires that taxonomy to stay in step with scene changes.
- `features/elementmeshlist.md` tables the Wf schematic element meshes (geometry, scenes, and arrangement).
- `.cursor/rules/elementmeshlist-sync.mdc` requires updating that file when new Wf schematic meshes or scene views are added or materially changed.

### Changed

- The left-flank asymmetric beach ridge is a crescent. The seaward crest of the bow sits in the channel half, and the curve then flattens onto the symmetric centreline at the outer tip. The right flank stays the symmetric ridge.

### Added

- A second Wf pin at 44.878674, 29.515563 opens `asymWfSchematic`. The panel behaviour matches the symmetric pin. The left beach ridges use the asymmetric mesh. The right flank, mouth bars, channel, poses, yaw, and seaward dip stay with the copied scene.
- `src/ui/asymmetricBeachRidgeGeometry.ts` lofts one asymmetric beach-ridge element with a convex seaward bow in plan (same taper and cross-section as the symmetric ridge). The asymmetric scene uses it for the left flank. `asymmetricBeachRidgePlanSvg` renders a 2D plan comparison.
- Wf schematic rank labels fade in over 120ms `ease-out` on opacity when a name first appears; hide stays instant, and `prefers-reduced-motion` snaps opacity on.
- A pin at 44.878674, 29.515563 opens the Wf type schematic above Sfântu Gheorghe. The pin is in the snapshot. The panel is not.
- Opening the Wf schematic draws the solids in a Three.js view and an Explode slider pulls the four ranks apart. The body list remains when WebGL cannot start.
- The Wf schematic pin names Sfântu Gheorghe. The panel states that the diagram is a type example, and lists each body when the 3D view cannot start.
- A pure Wf schematic lists element, element set, element complex, and element complex set bodies, with mouth bars in a fan and beach ridges stepping away from a central channel.
- Vendored [img2threejs](https://github.com/img2threejs/img2threejs) agent skill under `.cursor/skills/img2threejs/` (Apache-2.0; upstream `main` @ `809b72d`) for procedural image-to–Three.js reconstruction workflows.
- Vendored [threejs-skills](https://github.com/CloudAI-X/threejs-skills) under `.cursor/skills/threejs-skills/` (upstream `main` @ `b1c6230`). The README claims MIT and the tree has no LICENSE file. Use it for the next Wf schematic geometry pass.
- A closed Polygon or Lasso corner can be selected and dragged. The outline and the area follow that corner, and the Lasso guide stays put. The readout says to drag a corner, and a right-click still adds or deletes a vertex.
- A closed Polygon readout tells the user they can right-click a side or corner. The hint stays hidden while the chain is still open.
- Right-click within 12 CSS pixels of a closed side or corner opens Add vertex and Delete vertex. The dots and the menu stay outside the snapshot.
- A two-row vertex menu adds or deletes the vertex under a right-click. It uses the toolbox pop enter, focuses Add vertex, closes on Escape, and shifts inward when it would leave the frame.
- The Lasso readout chooses Dynamic, Static, or Outline, with a tooltip on each, and hides Radius and Contrast for Outline. After the first point, or once the stroke is closed, those buttons stay visible and disabled. A closed ring shows the vertex hint.
- The Toolbox session sets Lasso behaviour, skips sampling on an Outline click, and inserts or removes a vertex on a closed Lasso or Polygon without changing the Lasso guide.
- A closed Polygon draft can gain or lose a corner. The area readout follows the new corners.
- Closed rings can gain a point on a side and lose a corner while at least three remain.
- Ring hit-testing picks the nearest side and corner in CSS pixels, within 12px.
- Outline Lasso closes the drawn stroke into the colour-ring slot and does not require a sampled ring.
- Static Lasso compares every sample with a stored red, green, and blue. A sample pixel outside that contrast adds nothing.
- Lasso draft stores a behaviour: dynamic, static, or outline. The choice sticks after the first guide point.
- Centre on fixed shows only when it can run. Several fixed Polygons open a name list first.
- `centreSelectedOnFixed` copies a fixed Polygon’s anchor onto switched-on, non-fixed rows and returns the same array for a bad id.
- Polygon and Ruler rubber-band: while status is `adding`, `overlayOf` sets `preview` to the confirmed corners plus `session.hover`. `MeasurementOverlay` draws that line under the confirmed stroke (white 2px, navy 4px casing) so it sits behind the tool cursor.
- Map tool cursor overlay (`MapToolCursor`) with inline SVG marks per active tool; native cursor is hidden on the map frame while drawing. Lasso ring diameter follows Radius (8–128 CSS px, default 48).
- Edge pan while drawing: `edgePanDelta` in `src/map/mapEdgePan.ts` (32px band, ±16px cap); `App` calls `map.panBy` on pointer move when the map is accepting points.

### Tests

- App tests stub the map marker so the Wf pin renders inside the map stub, and the first test finds the Sfântu Gheorghe pin.
- Toolbox session tests cover polygon vertex insert and delete, closed polygon rings, and a Static lasso click still asking for a sample.
- Centre-on-fixed App test asserts `flyTo` receives the fixed polygon geographic anchor as `center`.

### Changed

- The symmetric Wf pin moves to latitude 18.601312, longitude -92.674937. The scene in `wfSchematic.ts` is unchanged.
- Wf beach ridges keep their fore-aft spacing at the channel and close up toward the alongshore tips. The most seaward ridge swings landward by 20°. Each ridge landward of that keeps 12% less plan angle, so the tips stay a small Z distance apart and the channel remains the seaward apex.
- The Wf beach-ridge mesh lives in `src/ui/beachRidgeGeometry.ts`, beside the mouth-bar and channel meshes. The schematic view still places the right flank on +X and the mirrored left flank on −X.
- Wf beach ridges are another 50% flatter (`RIDGE_FACE_SLOPE` 0.25). The logistic is reflected across the chord: the upper half is convex seaward, and the lower half is concave with the toe flattening seaward.
- Wf mouth-bar plan centres are pulled toward X=0. The first pass increased alongshore overlap by 50%. The shipped scale doubles that overlap (centre gap 0.32 → 0.14). Z steps, downstep, and yaw stay the same.
- The Wf mouth-bar complex sits so the landward apex crown meets the channel centre in Y. Every bar keeps the same relative Y. Seaward downsteps and yaw are unchanged.
- The Wf schematic panel title is Wf Schematic. The place name stays on the pin. The view resizes from the top-left with a locked ratio, and zoom and orbit stay inside the panel.
- Explode pulls every Wf solid away from the origin along its own centre. The nested arrangement stays, and at the end of the slider each centre is five times farther out. The largest coordinate does most of the travel. Names still accumulate. One Beach ridge, one Mouth bar, and one Channel fill are labelled.
- Holding Space and dragging the Wf schematic view pans it. Zoom and orbit then follow that look-at. Releasing Space returns the drag to orbit.
- The Wf schematic beach ridges are wedges: thick where they meet the channel, thin at the alongshore tips. The centreline is sigmoidal alongshore, swinging landward and then turning the tips slightly seaward. The whole crest stays above the water line, the ridge bases keep their elevations, and the most seaward crest meets the top of the channel. Each landward ridge sits 2% of the reference crest height above the next seaward ridge. The fore-aft width is half the previous ridge thickness. The seaward face is a sigmoid, and the base sits further seaward of the crest. Mouth bars are half spheroids in a filled V in front of the channel, dome upward, 50% thicker and 50% longer seaward. Each bar’s base follows an exaggerated sigmoid, so the seaward rim is lowest. The landward base of the channel bar sits at the base of the most seaward beach ridge. Each bar farther seaward steps down by 5% of the bar thickness and yaws outward by another 1°, toward +X on the right and −X on the left. The channel bar stays straight. A second fan of the same shape sits under the channel: its landward rim is where the channel meets the most landward beach ridge, its crown meets the channel base, and it progrades seaward onto the fan in front of the channel. The channel is a half cylinder, flat face up, half the previous thickness, ending at the seaward beach ridges. The ground slab is a blue water line at 30% opacity, aligned with the base of the channel, and the mouth bars sit below it. Swales, the green mouth-bar slab, and the blue lobe solid are not drawn.
- The Toolbox has six tools. Lasso is the outline stroke. Dynamic and Static move to Paint Brush. Drawing, sampling, and vertex edit are unchanged.
- Outline Lasso strokes are not sampled. Static Lasso stores the colour of the first sample and reuses it for the rest of the stroke.
- Outline Lasso uses the Polygon crosshair. Dynamic and Static keep the radius ring.
- Polygons heading puts Export selected, Re-centre, and Centre on fixed on the row below the section disclosure. Sidebar hover tooltips wait 1s with the pointer on the control, then fade and rise over 500ms ease-out (keyboard focus and reduced motion still snap).
- Polygons section: heading chevron matches Extent and Outline, tooltips stay 14rem instead of shrinking to the control, Delete’s tip aligns to the trailing edge, and the outline placeholder uses the same width as the thumbnail.
- Centre on fixed’s name list uses the 160ms `.toolbox-pop` enter. Extent and Outline chevrons stay at 150ms with no panel motion.
- Centre on fixed flies the map to the fixed anchor at the current zoom. Sidebar switches are named Show on map.
- Polygons rows show rotation, then the file name, then the controls. Extent and Outline start closed.
- Polygon thumbnail draws one path per part. An open part stays filled and its stroke stops 8px short of each end.
- Toolbox motion: `.pressable` is scale 0.97 in 120ms ease-out. Bento cells transition transform and opacity only. Tooltips rise 4px and fade in over 125ms ease-out, snap when reduced motion is on, and skip that motion for keyboard focus and for the next cell once one tip is open. `.toolbox-pop` stays 160ms ease-out.
- Toolbox popup tool picker is a bento grid of shape icons with hover/focus tooltips (`ToolIcon`, `TOOL_TIPS`) instead of a vertical text list.

### Fixed

- Closing the Wf schematic releases its WebGL context so the map keeps its own.
- The Wf schematic checks WebGL once, resets Explode only when the panel opens, and keeps the 3D view inside its frame.
- Closed-shape vertex dots use an 8px white disc with a 1px slate casing drawn outside the disc.
- Ring hit-testing type-checks under tsc -b. The nearest side and corner are tracked in the same function, not inside a forEach callback.
- Ring hit-testing records the part that owns the nearest corner, separate from the part that owns the nearest side.
- Polygons heading action row wraps at the default sidebar width so Export selected, Re-centre, and Centre on fixed stay fully visible.
- Centre on fixed’s name list closes when it can no longer run (last switched-on movable turned off, or fewer than two fixed Polygons), so it does not reopen on its own.
- Polygons rename field uses the same accessible name as the name control (`Rename {name}`). Centre on fixed’s name list exposes `option` rows, and Extent/Outline only point `aria-controls` at a panel that is open.
- Polygons sidebar heading shows the section index `2 · Polygons`, not the row count.
- Polygon thumbnails with only a two-vertex part render a full stroke with no fill instead of the placeholder.
- While a tool is active, `map-hide-native-cursor` on the MapLibre canvas container sets `cursor: none` with higher specificity than `.maplibregl-interactive`, `.maplibregl-track-pointer`, and `:active`, so the SVG tool cursor is the only pointer.
- Lasso Radius and Contrast readout labels use the locked title sentences (Radius 8–128 and Contrast 0–255 meanings). Numeric ranges are unchanged.
- Touch move edge-pans with `edgePanDelta` and `panBy` whenever a drawing tool accepts points, and still extends the lasso stroke while painting.
- Tool cursor overlay appears immediately when a tool is selected while the pointer is already over the map (no blank frame until the first move).

### Docs

- `features/wfpaneldesignsummary.md` — branch summary and Three.js geometry digest for follow-up schematic mesh work.
- `DESIGN.md` — the Wf schematic explodes radially from the origin, and Space-drag pans the view.
- `docs/superpowers/plans/2026-10-09-wf-schematic-panel.md` — implementation plan for the approved Wf schematic panel. Core tasks are Vitest-first. UI tasks follow `WORKFLOW.md` one skill per message: UI UX Pro Max `ui-styling`, Impeccable shape and critique, then Emil Kowalski (`emil-design-eng`, `find-animation-opportunities`, `animate`, `review-animations`, `mobile-native`), then polish, audit, harden, and document.
- `docs/superpowers/specs/2026-10-09-wf-schematic-panel-design.md` — approved panel revision for the Wf schematic: title Wf Schematic, aspect-locked resize, map-style zoom, orbit, and a three-band spherical explode with accumulated labels. Mesh geometry is unchanged.
- `features/schematic_module.md` — workflow for the Wf schematic geometry pass, including the cast that replaced the boxes and spheres.
- The Wf schematic spec and design record drop swales, the mouth-bar slab, and the lobe solid, and describe the seaward-convex ridges, the sigmoid mouth-bar fan, and the half-cylinder channel.
- `docs/superpowers/plans/2026-10-08-wf-schematic-pin.md` — implementation plan for the approved Wf schematic pin. UI tasks follow `WORKFLOW.md`: UI UX Pro Max `ui-styling`, Impeccable shape, critique, polish, audit, harden, and document, then Emil Kowalski (`emil-design-eng`, `find-animation-opportunities`, `animate`, `review-animations`, `mobile-native`), one skill per message, before the screen ships.
- `docs/superpowers/specs/2026-10-08-wf-schematic-pin-design.md` — approved spec for a Wf type schematic pinned at Sfântu Gheorghe. Opening the pin explodes element, element set, element complex, and element complex set. Product copy updates happen in the implementation.
- Product, purpose, and design records put Outline on Lasso and Dynamic and Static on Paint Brush.
- Product, purpose, and design records say a closed Lasso or Polygon corner can be selected and dragged before Add to list.
- PRODUCT.md, ScaleFinderPurpose.md, and DESIGN.md name Lasso Dynamic, Static, and Outline, and the closed-draft vertex edit.
- `features/lasso-poly-update.md` — implementation plan for Lasso Dynamic, Static, and Outline, and vertex edit on a closed Polygon or Lasso. A ring hit stores the corner's own part separately from the side's part. UI tasks require UI UX Pro Max, Impeccable, and Emil Kowalski before the screen ships.
- `docs/superpowers/specs/2026-09-30-lasso-behaviours-and-vertex-edit-design.md` — accepted Lasso behaviours Dynamic, Static, and Outline, and add or delete a vertex on a closed Polygon or Lasso before Add to list. Product copy updates happen in the implementation.
- `DESIGN.md` records the closed Extent and Outline disclosures, the stroke break, and Centre on fixed.
- `docs/superpowers/plans/2026-09-29-sidebar-update.md` — Implementation plan for the Polygons sidebar. Tasks 7–16 are the Emil pass, polish, audit, harden, and the manual check.
- `docs/superpowers/specs/2026-09-29-sidebar-update-design.md` — Approved Polygons sidebar spec. Critique amendments: an open thumbnail keeps the map fill and stops the stroke 8px short of each end; Centre on fixed is hidden until it can run.
- `features/sidebar_update.md` — Sidebar UI workflow for Extent, the outline thumbnail, row layout, a collapsible Polygons list, Centre on fixed, and hover tooltips. Spec and product code wait on `/brainstorming`, then `/writing-plans`.
- `DESIGN.md` — Toolbox subsection documents the bento icon grid, hover/focus tooltips, tool-matched cursors (lasso radius scaling), edge pan while drawing, and polygon/ruler preview behind the pointer.
- `docs/superpowers/specs/2026-09-29-toolbox-ui-update.md` — approved Toolbox UI addendum: bento icon grid, tool cursors, hover tooltips, edge pan, and polygon/ruler preview behind the pointer. Lasso Radius stays 8–128 (default 48) and Contrast stays 0–255 (default 32). Geometry stays in `src/core`.
- `features/toolbox_ui_update.md` — Toolbox UI update plan (bento grid, cursors, tooltips, edge pan, preview stacking, Emil animation workflow). Supersedes UI prompts in `feature/toolbox.md` for new UI work.

### Changed Drag a free curve or click corners, and similar colours within the radius join the outline. Double-click closes the guide. Add to list stores a movable Lasso and leaves a fixed copy on the map until either row is deleted.
- The Toolbox branch now also includes Polygon rotation, GIS `Poly,Vert,X,Y,Z` columns, and the draggable sidebar from main. A measured outline is listed as "Measured Polygon".
- The map Measure button is now Toolbox. Polygon keeps the previous measure behaviour.

### Fixed

- Lasso no longer rejects a same-colour fill that reaches the raster edge (`src/core/lasso.ts`).
- Basemap sampling waits for a repaint when the map is already idle and rejects empty WebGL canvases (`src/map/sampleCanvas.ts`).

### Added

- The Toolbox popup fades and rises 8px in 160ms, and snaps when reduced motion is on.
- Lasso picks a same-colour patch around a click and can add that outline to the Polygon list.
- Ruler, Circle, and Square can be chosen from the Toolbox. Circle and Square can be added to the Polygon list.
- Lasso can read the map canvas locally, or report that the basemap cannot be sampled (`src/map/sampleCanvas.ts`).
- The Toolbox session holds one Polygon, Ruler, Lasso, Circle, or Square draft (`src/core/toolboxSession.ts`).
- Lasso traces pixels of a similar colour inside a radius into an ordered ring (`src/core/lasso.ts`).
- Square draws a local east-north rectangle, or a square on the longer side (`src/core/square.ts`).
- A circle tool builds a 64-vertex ground ring from a centre and a rim (`src/core/circle.ts`).
- A distance ruler sums open ground segments and does not close into an area (`src/core/ruler.ts`).

### Docs

- `docs/superpowers/specs/2026-09-29-lasso-brush-design.md` — approved Lasso brush: drag a free curve, click corners, double-click closes the guide, and Add to list stores a movable Lasso plus a fixed outline. `PRODUCT.md` and `ScaleFinderPurpose.md` use that behaviour.
- DESIGN.md records the map Toolbox: Panel at 95%, 12px popup corners, Float shadow, Selected teal while a tool is on.
- `docs/superpowers/specs/2026-09-28-map-toolbox-design.md` — align Toolbox spec with locked lasso delta, aim-only controls, Circle list name, and Add to list centre placement.
- `docs/superpowers/specs/2026-09-28-map-toolbox-design.md` — map Toolbox that replaces Measure with Polygon, Ruler, Lasso, Circle, and Square. Status is Approved.
- `feature/toolbox.md` is the plan for a map Toolbox that replaces Measure
  with Polygon, Ruler, Lasso, Circle, and Square. Implementation waits on
  `/brainstorming` and an approved spec.
- `PRODUCT.md` records the v1 product for Impeccable. Agents must read it, and
  `DESIGN.md` when that file exists, before feature or UI changes.
- `DESIGN.md` records the current night-navy and teal interface. The sidecar
  is `.impeccable/design.json`.
- `WORKFLOW.md` explains when to use the vendored UI UX Pro Max, Impeccable,
  and Emil Kowalski skills on this product.
- `docs/superpowers/specs/2026-09-24-polygon-rotation-design.md` —
  rotate a movable Polygon around its centre. The row shows the compass
  bearing of the edge chosen at import. Status is Approved.
- `docs/superpowers/plans/2026-09-24-gis-utm-columns-and-sidebar-resize.md` —
  implementation plan for the GIS columns and the draggable sidebar.
- `docs/superpowers/specs/2026-09-24-gis-utm-columns-and-sidebar-resize-design.md` —
  UTM import and export use `Poly,Vert,X,Y,Z`, and the sidebar can be dragged
  until the page is reloaded. Status is Approved.
- `docs/superpowers/plans/2026-09-24-polygon-rename-utm-export.md` —
  implementation plan for rename and UTM export. The plan tasks are done.
- `docs/superpowers/specs/2026-09-24-polygon-rename-utm-export-design.md` —
  rename a Polygon, export UTM easting and northing, export several Polygons
  as one file, and import that file as a local Polygon plus a fixed twin.
  Status is Approved.
- `docs/superpowers/specs/2026-09-23-map-ruler-design.md` —
  map ruler that can close into a polygon, with the figures in a floating menu
  until Add to list. Status is Approved.
- `docs/superpowers/plans/2026-09-23-map-ruler.md` —
  implementation plan for that ruler.
- `docs/superpowers/specs/2026-09-23-multi-polygon-list-design.md` —
  session list of Polygons, each with its own centre, colour, and import unit.
  Status is Approved.
- `docs/superpowers/plans/2026-09-23-multi-polygon-list.md` —
  implementation plan for that Polygon list. The plan tasks are done.
- `docs/superpowers/specs/2026-09-23-scalefindr-copy-and-figure-notes-design.md` —
  on-screen rename to ScaleFindr, capitalised Polygon, "Equivalent square side",
  and a hover note above each scale figure.
- `docs/superpowers/plans/2026-09-23-scalefindr-copy-and-figure-notes.md` —
  implementation plan for that copy and figure-note spec.

### Changed

- The Polygon on/off control keeps its white knob inside the oval. A Polygon
  follows the pointer while it is dragged, and a turn eases into place over
  220ms.
- Map labels for the selected region and ScaleFindr sit along the bottom of
  the map, clear of the zoom controls and the basemap menu. Headings use
  tighter letter-spacing than body text. Scale figures and bearings use
  tabular numbers. Surfaces use a shade instead of a hard border, and pure
  black fills are gone. Visible sentences keep Polygon capitalised.

### Fixed

- A tab-separated `.txt` UTM file, such as `# UTM 54S` then `Poly`, `Vert`,
  `X`, `Y`, `Z`, imports as a local Polygon and a fixed twin.

### Changed

- UTM import and export use `Poly,Vert,X,Y,Z`. A column named `Vert` or
  `Vertices` still counts, and a polyline with fewer than three points is
  left out. The sidebar edge can be dragged on a wide screen until reload.

### Added

- A movable Polygon can be rotated around its centre by dragging a bar on
  the reference edge or by typing that edge’s compass bearing. Re-centre
  restores the bearing from when the Polygon was added. A fixed Polygon
  does not rotate.
- Each Polygon can be renamed. Export downloads a UTM CSV for where it sits
  on the globe, with Z set to 0. Export selected writes the switched-on
  Polygons that share the first selected zone into one file. Importing that
  file adds a local Polygon and a fixed twin that stays on the globe.
- A map measurement can be summed as ground segments and, once closed, as an
  area in square metres (`src/core/measurement.ts`).
- Measure on the map draws a white chain. Done keeps a ruler. Double-click
  closes a polygon and shows its area in a floating menu. Add to list copies
  that shape into the Polygon list as "Measured polygon".
- `.cursor/rules/subagent-models.mdc` — subagents may only run as Cursor Grok
  or Composer models.
- Each Polygon row has Delete, which removes that Polygon from the session list.
- A session can hold several Polygons. Each one keeps its own centre, colour,
  and the unit it was imported with. Import adds a Polygon. Switching one off
  hides it on the map. Re-centre stacks the selected Polygons on the first
  selected centre.

### Fixed

- A double-click that closes a measurement does not store a second copy of the
  last corner.

### Changed

- The product record allows a map Toolbox: Polygon, Ruler, Lasso, Circle, and Square. Drawings still end when the page closes.
- Planform area, max span, and equivalent square side can be hidden per Polygon
  with Show figures / Hide figures. The preview stays visible.
- Region results sit in their own scrollable list. The region search field is
  unchanged.
- A file that fails to parse leaves Polygons already imported in the list.
- Choosing a region moves every selected Polygon onto that region. A Polygon
  that is switched off stays where it is.
- `ScaleFinderPurpose.md` now treats a session list of Polygons as in scope.
  Saving that list as a project library stays out of scope.
- The on-screen name is ScaleFindr. Visible sentences capitalise Polygon, and
  the import hint describes a two-column X and Y file from GIS software.
- "Characteristic length" is now "Equivalent square side" (still the square
  root of the planform area). Hovering or focusing a scale figure opens a note
  above it with a short description and the equation.
- Polished the existing UI without changing the task: Inter is now actually
  loaded, controls have press and keyboard-focus states, and secondary text
  meets contrast on the dark surfaces.
- The phone layout keeps a real map height instead of letting the canvas
  collapse, and the shell respects the visible viewport, safe areas, and touch
  (no sticky hover, no tap flash, 16px search field, larger drag target).
- Scale figures read as a single list instead of three cramped cards. Import,
  sample, and region controls show loaded, selected, empty, and error states,
  including a reason when snapshot export is unavailable or fails.
- Map labels use a solid chip so the framed PNG stays readable.
- The basemap menu sits at the top centre of the map. The scale bar is larger
  and centred along the bottom edge.

### Added

- `ScaleFinderPurpose.md` — version 1 product purpose and user journey.
- `docs/superpowers/specs/2026-09-22-scalefinder-v1-design.md` — v1 design spec.
- `AGENTS.md` — design → implement → polish workflow, changelog routine, and
  references to the vendored design skills.
- This changelog.
- Vendored design skills under `.cursor/skills/` (ui-ux-pro-max, impeccable,
  emilkowalski) with a provenance index.
- Vite + React + TypeScript + Tailwind app scaffold.
- Pure `src/core/` modules with unit tests: `parseFile` (.txt/.csv XYZ),
  `geometry` (area/centroid/bbox/span), `projection` (geodesic true-scale
  placement), `units`, and `format`.
- MapLibre integration (`react-map-gl/maplibre`): `MapView`, MapTiler basemap
  with keyless OpenFreeMap fallback (`basemap`), curated notable regions +
  optional MapTiler geocoding (`regions`), and a draggable true-scale
  `PolygonOverlay`.
- UI: import panel (file drop/upload, unit selector, samples), true-shape
  preview, scale readout, and region search.
- Framed PNG snapshot export (`html-to-image`).
- Two sample polygons in `public/samples/` and loadable in-app.
- `.cursor/environment.json` (Cloud Agent) and `netlify.toml` (static SPA host).

### Docs

- `AGENTS.md`: added a "Running & viewing in a Cloud Agent" section (auto-started
  `dev` terminal, Forwarded Ports and remote-desktop preview, repo-managed
  environment note) and corrected the geometry note — the geodesic math is
  implemented in-repo (`src/core/projection.ts`), not via Turf.
