[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Przykładowy-projekt-starter) · **English**

**tsx-web-demo-starter** is an example 🌐️TSX-WEB project with a few pages. Each page shows one part of the package at work. The site is in Polish.

| | |
| --- | --- |
| Site | <https://mod-by-cis.github.io/tsx-web-demo-starter/> |
| Code | <https://github.com/mod-by-cis/tsx-web-demo-starter> |
| In the 🌐️TSX-WEB repository | a Git submodule in `demos/starter/` |

## Pages

| Address | Navigation | What it shows |
| --- | --- | --- |
| [`/`](https://mod-by-cis.github.io/tsx-web-demo-starter/) | `0.` Start | how this project was made: `init` from the JSR release and `init` from disk |
| [`/elements/Section/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Section/) | `1.1.` Section | every property of [`Section`](https://github.com/mod-by-cis/tsx-web/wiki/Section-element) with a working example |
| [`/elements/Cockpit/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Cockpit/) | `1.2.` Cockpit | only a title for now |
| [`/elements/Cockpit-and-Canvas3D/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Cockpit-and-Canvas3D/) | `1.3.` Cockpit & Canvas3D (three) | a cube split into solids: a three scene in `Cockpit`, panels in drawers |
| [`/elements/SVG/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/SVG/) | `1.4.` SVG: róża wiatrów | a compass rose in [`Svg2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#svg2d-svg-with-a-2d-view) with a 2D view |
| [`/elements/Canvas2D/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Canvas2D/) | `1.5.` Canvas2D: graf | the import graph of the 🌐️TSX-WEB package in [`Canvas2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas2d-2d-canvas) with a 2D view |
| [`/elements/Table/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Table/) | `1.6.` Table | [`Table`](https://github.com/mod-by-cis/tsx-web/wiki/Table-element), `Box`, `Row`, `Col`, `repeat`: every property with a working example |
| [`/pipes/Tec/`](https://mod-by-cis.github.io/tsx-web-demo-starter/pipes/Tec/) | `2.1.` Tec: kod | the [`tec`, `tecs` and `Tec`](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec) pipe |
| [`/pipes/Tex/`](https://mod-by-cis.github.io/tsx-web-demo-starter/pipes/Tex/) | `2.2.` Tex: wzory | the [`tex`, `texBlock` and `Tex`](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex) pipe |

The groups `1.` Elementy (elements) and `2.` Rury (pipes) have no pages of their own. `web/routes/elements/_cluster.ts` and `web/routes/pipes/_cluster.ts` give them their names: [Navigation](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide#a-group-without-a-page-_clusterts).

The navigation is a column on the left (`GuideBarAxis = "Col"`), opened with a button in the top right corner.

## Running it

The starter is in the 🌐️TSX-WEB repository when you clone it with `--recurse-submodules`:

```sh
cd demos/starter
deno task dev
```

Its `deno.jsonc` has `"links": ["../.."]`, so it uses the package from the 🌐️TSX-WEB repository, not from JSR. Changes in the package show in the starter at once. More: [Working on 🌐️TSX-WEB](https://github.com/mod-by-cis/tsx-web/wiki/Repository#example-project-demosstarter).

A starter cloned on its own has no `../..` folder. Then remove the `links` field from `deno.jsonc` and the project takes the package from JSR.

The default loader needs TypeScript 7: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader).

## Folders

```
tsx-web-demo-starter/
  deno.jsonc            commands, short names, library addresses, links to the package
  ConfigTSXWEB.toml     site settings
  start.ts              the start file
  web/
    routes/             pages: index.tsx and the elements/ folder
    assets/styles.css   styles for the whole site
  content/              text and data: page fragments, solid data, compass rose points, the graph
  logic/                calculations, the three scene, rose geometry, graph drawing; with no look
  widgets/              elements and hydrated components of the examples; view-2d/ shared by SVG and Canvas2D
  .github/workflows/    publishing to GitHub Pages
```

The engine recognises parts by the ending of the name, so the `content/`, `logic/` and `widgets/` folders are this project's choice, not a requirement: [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files).

## The start page

The file `web/routes/index.tsx` draws a `Section` heading and the fragment `content/InicjacjaNowego.fragments.tsx`. The fragment has two folding sections:

- **0.1. from the release (jsr):** the `init` command that made the project from release `0.1.3-beta.2`, with a description of each part of the command. Plus the `minimumDependencyAge` entry in `deno.jsonc`, without which Deno does not take a release younger than a day.
- **0.2. from disk:** the same command run from the package's `mod.ts` on disk.

## The Section page

The file `web/routes/elements/Section/index.tsx` shows the fragment `content/OpisSection.fragments.tsx`. It has nine folding sections, each with code and its result side by side:

| No. | Topic | Properties |
| --- | --- | --- |
| 1.1. | the heading alone, without content | `levelNesting` 1–6 and 7+ |
| 1.2. | heading parts | `titleTag`, `title`, `titleSub`, `titleNote`, `titleSize` |
| 1.3. | the "#" anchor | `titleBind`, `id` |
| 1.4. | container, content and footer | `as`, `children`, `footer` |
| 1.5. | folding the content | `collapsible`, `collapsed`, `collapseNotFooter` |
| 1.6. | the guide line | `railGuide`, `railColor`, theme variables |
| 1.7. | your own classes | `classHeader`, `classTitle` and others |
| 1.8. | base style of children | native tags in the content and footer |
| 1.9. | sticky heading | `StickyHeadings`, `stickyDisabled` |

The example code is coloured with the [`tecs`](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec) pipe.

## The Table, Tec and Tex pages

Each shows a fragment from `content/` in the same layout as the Section page: folding sections, each with code coloured by `tecs` and its result below.

| Page | Fragment | Sections |
| --- | --- | --- |
| Table | `content/OpisTable.fragments.tsx` | 1.1 grid and `Box` cells (`start`, `end`); 1.2 `Row` and `Col`; 1.3 sizes (`auto`, `min`, lengths, `{ min, max }`, `max`, `fr`, `fill1`, `repeat`); 1.4 area headers (`headerShow`, `headerLabel`, `headerDisplay`); 1.5 `width`, `height` and scrolling |
| Tec | `content/OpisTec.fragments.tsx` | 2.1 inline code `tec`; 2.2 `tecs` block and indent removal; 2.3 blocks side by side (`widthTrim`); 2.4 `${…}` insertions and special characters; 2.5 the `Tec` component; 2.6 languages |
| Tex | `content/OpisTex.fragments.tsx` | 3.1 inline formula `tex`; 3.2 `texBlock` block; 3.3 matrices, `cases`, `aligned`; 3.4 `${…}` insertions with values from code; 3.5 the `Tex` component and a syntax error in red; 3.6 where it works (server only) |

The cells in the table examples have a border from `content/OpisTable.fragments.css`, so their edges are visible.

## The Cockpit & Canvas3D page

A cube with edge λ split into 22 solids, in three dimensions. The page is one hydrated component: `widgets/cockpit-with-canvas3d/CockpitWithCanvas3D.hydration.tsx`.

### Solids

| Group | Count | Solid | Share of the cube's volume |
| --- | --- | --- | --- |
| `hex` | 1 | cube: a semi-transparent base box | λ³ |
| `oct` | 1 | an inscribed regular octahedron | 4/24 |
| `tet` | 8 | regular tetrahedra in the corners | 8/24 |
| `ocq` | 12 | wedges at the edges | 12/24 |

The bar at the top counts the balance live: `4/24 + 8/24 + 12/24 = 24/24 λ³`. Solid coordinates are written in units of λ (e.g. `"-λ/2"`), so changing λ scales them exactly.

### Screen layout

A [`Cockpit`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#cockpit-view-with-drawers) with the `"ColRow"` layout, filling the page:

| Place | Content |
| --- | --- |
| body | the three scene in [`Canvas3D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas3d-3d-canvas), mouse hints and the name of the pointed solid |
| top | the example's name, the volume balance and the drawer buttons: Sterowanie (Controls), Inspektor (Inspector), Nazwy osi (Axis names), Kamera (Camera) |
| left drawer | **Controls** |
| right drawers | **Inspector** and **Axis names** |
| bottom drawer | **Camera** |

The side and bottom drawers have resize handles. The bottom one has size `"content"`, i.e. as big as its content.

How many drawers can be open depends on the window width:

| Width | What can be open at once |
| --- | --- |
| from 1400 px | all drawers |
| from 1024 px | one of the right ones: Inspector or Axis names |
| narrower | one side drawer; drawers stand over the scene (`overlay="narrow"`) |

### Controls

Folding [`Section`](https://github.com/mod-by-cis/tsx-web/wiki/Section-element) blocks:

- **Model parameters:** the cube edge λ and the explode distance of the solids
- **Position and rotation:** the centre of the box and rotation in a right-handed system
- **Quick views:** full cube; eight-pointed star (Stella Octangula); the octahedron alone; the edge complement 12 × ocq; exploded view 115%
- **Solid groups:** visibility of `hex`, `oct`, `tet`, `ocq`, with volume and area formulae
- **Planes:** 25 transparent planes through the centre of the octahedron, each perpendicular to one axis and in its colour
- **Helpers and shading:** system axes, axes of the cube's faces, diagonals and edges, axes of shared faces and edges, centres of mass, face normal vectors, wireframe mode

### Inspector

- **Solid inspector:** choose a solid from the list or by clicking it in the scene; its card, the handedness determinant and a description in the style of a terminal program's output; **Isolate** dims the other solids
- **Cube decomposition balance:** a proportion bar `oct : tet : ocq` = 1 : 2 : 3

In the scene the chosen solid has its vertices, centre of mass and a line from the point (0, 0, 0) marked.

### Axis names

Four letter pools for the box's axes: **Cyclicity** (3 axes through face centres), **Diagonals** (4 axes through corners), **Edges** (6 axes through edge centres) and **Halves** (12 axes halfway between axes). Plus the starting axis, polarity and a **Reset** button. Colours belong to the axes, not to the letters, so they stay after the names change.

### Camera

Seven sliders of the [3D view controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#3d-view-cd3), each with a number field:

| Slider | Range | Unit |
| --- | --- | --- |
| `rot_axver`, `rot_axhor`, `rot_axper` | −180 … 180 | ° |
| `mov_axver`, `mov_axhor` | −5 … 5 | |
| `mov_axper` | 12.5 … 800 | % |
| `pov_axper` | 1 … 100 | ° |

The `mov_axper` slider moves in ×2 steps (log₂), so coming closer and moving away take an equal distance. Plus two locks, `offRot` and `offMov`, and an **initial view** button.

With the mouse on the scene: the left button rotates, the right one moves, the wheel comes closer (`mov_axper`), clicking a solid opens it in the Inspector.

### How the code is built

| Folder | What it holds |
| --- | --- |
| `content/cockpit-with-canvas3d/` | data only: solid vertices, axis name pools, planes, quick views, option labels |
| `logic/cockpit-with-canvas3d/` | calculations (volumes, placement, axis names, inspector text) and the three scene in `scene/`: solids, axes, labels, planes, cuts, highlight, mouse picking |
| `widgets/cockpit-with-canvas3d/` | the state (`state.ts`), drawer panels (`*.elements.tsx`) and the hydrated component |

The state is [Preact signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals). The panels change it, and the scene gets one snapshot of it (`snapshot.ts`): plain data without signals, all that is needed to draw a frame. The scene keeps no page state of its own. The camera is computed by `View3D` and `Pointer3D` from `@c/d3/…`, and the locks by `PointerOff` from `@c/pointer-off`.

## The shared 2D view bar

The SVG and Canvas2D pages have the same `Cockpit`: the drawing in the body, a short description at the top and the 2D view bar in the bottom drawer. The bar and its state are in `widgets/view-2d/`:

- `state.ts` (`View2DState`): `View2D`, the `PointerOff` locks, `Stick2D` and `Knob2D`; signals with the current view, the locks and the thumb position; a frame loop that moves the camera while the stick is tilted
- `ViewBar.elements.tsx`: [`Stick`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#stick-movement-stick), [`Knob`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#knob-rotation-knob) with the current `rot_cp`, the "＋" and "−" buttons (`mov_cp` in steps of 1/4), rotation by ±π/12, **initial view**, the `offMov` and `offRot` locks and a readout: centre, `rot_cp`, `mov_cp` and the 2^k magnification

With the mouse and touch on the drawing ([`Pointer2D`](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#mouse-and-touch-pointer2d)): dragging moves, the wheel and pinching zoom, rotating two fingers turns in steps of π/12.

## The SVG page: compass rose

The hydrated component `widgets/wind-rose/WindRose.hydration.tsx` draws the rose in [`Svg2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#svg2d-svg-with-a-2d-view):

- 32 points every 11.25° (`content/wind-rose/points.ts`): abbreviations from `N`, `NbE`, `NNE` to `NbW`, Polish names of the cardinal and intercardinal points in the hints
- a star of arms of four lengths, each of a dark and a light half; the cardinal points in the accent colour
- a scale every 1°, longer ticks every 5° and 10°, numbers every 30°
- text along the circle: the drawing's y axis goes up, so every label has `scale(1 -1)` and turns with the rose
- an `overlay` layer in screen pixels: a cross at the camera centre and an **N** marker that always stands upright and shows where north is

A rose's bearing counts clockwise from north, while 2D view angles count anticlockwise from the x axis. `logic/wind-rose/rose.ts` converts: drawing angle = 90° − bearing.

## The Canvas2D page: graph

The hydrated component `widgets/graph/GraphCanvas.hydration.tsx` draws in [`Canvas2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas2d-2d-canvas) the graph of imports between the main folders of the 🌐️TSX-WEB package (`content/graph/tsx-web-graph.ts`): the project's `start.ts`, `mod.ts`, `core/`, `infra/deno/`, `elements/`, `controls/`, `mapping/`, `templates/`. The reverse import from `core/` to `infra/deno/` is dashed.

- a grid every 1 drawing unit turns and zooms with the view
- node positions go through the view, but boxes and text stand upright, like labels on a map
- the pointed node lights up its edges, and the top bar lists what it imports and what imports it
- colours come from the page theme, also after switching to dark; the canvas does not understand `light-dark(…)`, so `logic/graph/draw.ts` reads them through a helper element as `rgb(…)`

## Publishing

The workflow `.github/workflows/gh-page.yml` publishes the site on the `gh-pages` branch after every change of site files on `main`; you can also run it by hand from the Actions tab. In order, it:

1. gets the starter's `main` and Deno
2. gets `main` of the 🌐️TSX-WEB repository and writes its path into `links` instead of `"../.."`
3. gets TypeScript 7 (`tsgo`) from the npm registry without Node and npm, with only `curl`, `jq` and `tar`; the `TSGO` variable gets the path
4. runs `deno task ghpages` with `BASE=/tsx-web-demo-starter/`
5. copies `dist/` to the `gh-pages` branch and commits only when the result changed

A change in 🌐️TSX-WEB itself does not start this publishing. Then you run it by hand.

## Read on

- [Hydration examples](https://github.com/mod-by-cis/tsx-web/wiki/Hydration-examples)
- [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements)
- [View controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls)
