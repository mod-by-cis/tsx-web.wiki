[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Elementy) · **English**

Elements are new HTML tags from the package. They come in two groups:

| Group | Short name | Where it works |
| --- | --- | --- |
| `elements/universal/` | `@u/` | everywhere: on the server and in a hydrated component (`*.hydration.tsx`) |
| `elements/hydration/` | `@h/` | only in a hydrated component; on the server it draws an empty container |

In the `universal/` group: `Section`, `Table`, `P`, `HrefList`, `Cockpit`, `Button`, `Label`, `Input`, `Checkbox`, `Slider`, `Stick`, `Knob`. In the `hydration/` group: `Canvas3D`, `Canvas2D`, `Svg2D`.

Every element has its own CSS. It goes only onto pages that use it. An element takes its colours, backgrounds and rounding from variables in `theme.css`, so you change them in `:root` of your `web/assets/styles.css`. Element classes have the form `el-<element>-<role>`.

Two elements have their own pages: [Section](https://github.com/mod-by-cis/tsx-web/wiki/Section-element) and [Table](https://github.com/mod-by-cis/tsx-web/wiki/Table-element).

## `P`: paragraph

```tsx
import { P } from "@u/p";

<P sizeText="1.1rem" sizeIndent="2em">A paragraph with an indent.</P>
<P noindent>A paragraph without an indent.</P>
```

| Field | What it means |
| --- | --- |
| `children` | the paragraph text |
| `noindent` | no indent of the first line |
| `sizeText` | text size: `rem`, `em` or `px` |
| `sizeIndent` | indent size: `rem`, `em` or `px` |

## `HrefList`: footer with links

A thin footer with links, stuck to the bottom of the window.

```tsx
import { HrefList } from "@u/href-list";

<HrefList items={[ { name: "GitHub", href: "https://github.com/mod-by-cis/tsx-web" } ]} />
```

## `Cockpit`: view with drawers

The frame of a working view: a body (`body`), drawers on four sides and modals. Cockpit has no state of its own. Whether a drawer is open, how wide it is and which modal is visible comes from the place of use. In a hydrated component the component keeps the state, and Cockpit reports a drawer's new width through `onResize`.

```tsx
import { Cockpit } from "@u/cockpit";

<Cockpit
	axisMode="RowCol"
	fill
	defaultKeepMounted
	body={<canvas />}
	left={[ { id: "settings", open: panelOpen, size: `${width}px`, resize: { enabled: true }, content: <Settings /> } ]}
	onResize={( _side, _drawer, px ) => setWidth( px )}
/>
```

| Field | What it means |
| --- | --- |
| `body` | the main content, e.g. a canvas or an svg |
| `axisMode` | the layout: `"ColRow"`, `"RowCol"`, `"ColRowReversed"` or `"RowColReversed"` |
| `fill` | fills the parent |
| `defaultKeepMounted` | closed drawers stay in the document (hidden), so their content keeps its state |
| `top`, `bottom`, `left`, `right` | plain content (always visible) or a list of drawers |
| `resize` | resize handles for chosen sides |
| `overlay` | drawers next to the body or over it: `"never"` (default), `"narrow"`, `"always"` |
| `drawerOrder` | order of drawers on one side: `"as-given"` (default), `"reverse"`, `"stack"` |
| `modals` | windows over the whole Cockpit |
| `onResize` | called while a handle is dragged, with the new size in pixels |

One drawer has `content` and `open`, and optionally `id`, `keepMounted`, `size`, `resize`, `order` and `class`. `size` is the width of a side drawer or the height of the top and bottom ones, e.g. `"18rem"`. `size: "content"` makes the drawer as big as its content, at most half of the Cockpit.

## `Button`

```tsx
import { Button } from "@u/button";

<Button variant="primary" onClick={save}>Save</Button>
<Button pressed={grid} onClick={() => setGrid( !grid )}>Grid</Button>
```

| Field | What it means |
| --- | --- |
| `variant` | `"default"` (default), `"primary"`, `"ghost"` |
| `pressed` | a toggle: `true` means pressed; without this field a plain button |
| `size` | `"sm"` or `"md"` (default) |
| `block` | full width of the parent, content spread to the sides |
| `onClick`, `title`, `disabled`, `type`, `class` | as in a plain `<button>` |

## `Label`

A label of a control or a value, with a readout on the right.

```tsx
import { Label } from "@u/label";

<Label for="brightness" value="88%">Brightness</Label>
```

With `for` the label is a `<label>` that points to the control with that `id`.

## `Input`: field

A text or number field.

```tsx
import { Input } from "@u/input";

<Input type="number" value={angle} min={0} max={360} step={1} onChange={( v ) => setAngle( Number( v ) )} />
```

| Field | What it means |
| --- | --- |
| `type` | `"text"` or `"number"` |
| `value` | the value |
| `onInput` | every change while typing |
| `onChange` | confirmation: Enter or leaving the field |
| `min`, `max`, `step` | range and step of the number; `step: "any"` means any precision |
| `size`, `align`, `mono` | size, text alignment, fixed-width font |
| `label` | a description for screen readers when there is no `<label>` |

## `Checkbox`

```tsx
import { Checkbox } from "@u/checkbox";

<Checkbox checked={axes} onChange={setAxes}>Show axes</Checkbox>
```

The description stands on the left. Without `children` there is only the box.

## `Slider`

A slider with a label, a readout, a number field and a unit.

```tsx
import { Slider } from "@u/slider";

<Slider label="Rotation" value={angle} min={-180} max={180} step={1} layout="row" field unit="°" onInput={setAngle} />
```

| Field | What it means |
| --- | --- |
| `value`, `min`, `max`, `step` | required |
| `onInput` | a change while sliding |
| `label` | the label |
| `layout` | `"stack"` (default): the `readout` right of the label; `"row"`: a number field after the slider |
| `field`, `fieldValue`, `fieldMin`, `fieldMax`, `onField` | the number field in the `"row"` layout |
| `unit` | a unit after the field, e.g. `"°"` or `"%"` |

## `Stick`: movement stick

The look of a movement stick: a ring with 24 direction marks and a thumb. The element has no state of its own. You give the thumb position in `thumb`, and the element reports tilting and releasing. The values fit `Stick2D` from the [2D view controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#movement-stick-stick2d) directly.

```tsx
import { Stick } from "@u/stick";

<Stick thumb={thumb} onTilt={( dx, dy, r ) => stick.tilt( dx, dy, r )} onRelease={() => stick.release()} />
```

| Field | What it means |
| --- | --- |
| `thumb` | thumb position `[x, y]` as a fraction of the reach, from -1 to 1, y up; without it the thumb is in the centre |
| `onTilt` | a tilt: the pointer relative to the centre in pixels (dx right, dy down) and the thumb's reach in pixels |
| `onRelease` | release |
| `title`, `disabled`, `class` | hint, disabling, classes |

The `--stick-size` variable in `theme.css` sets the diameter.

## `Knob`: rotation knob

The look of a knob: a dial with 24 detents every π/12 and a pointer. The element has no state of its own. You give the pointer's rotation in `angle`, and the element reports movement. The values fit `Knob2D` from the [2D view controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#rotation-knob-knob2d) directly.

```tsx
import { Knob } from "@u/knob";

<Knob angle={piRadians( rot_cp )} onGrab={( dx, dy ) => knob.grab( dx, dy )} onTurn={( dx, dy ) => knob.turn( dx, dy )} onRelease={() => knob.release()}>
	{piText( rot_cp )}
</Knob>
```

| Field | What it means |
| --- | --- |
| `angle` | pointer rotation in radians, anticlockwise; 0 means the pointer points up |
| `onGrab`, `onTurn` | grabbing and turning: the pointer relative to the centre in pixels (dx right, dy down) |
| `onRelease` | release |
| `children` | text in the middle, e.g. the current angle |
| `title`, `disabled`, `class` | hint, disabling, classes |

The `--knob-size` variable in `theme.css` sets the diameter.

## `Canvas2D`: 2D canvas

A canvas with a 2D context (`CanvasRenderingContext2D`). It works in a hydrated component; on the server it draws an empty box the size of its parent. The `create` function makes the drawing: it gets the context and the canvas, and returns a view with the methods `render( time )`, `resize( width, height )` and `dispose()`.

```tsx
import { Canvas2D } from "@h/canvas-2d";

<Canvas2D create={( ctx, canvas ) => ( {
	render: () => ctx.fillRect( 10, 10, 50, 50 ),
	resize: () => {},
	dispose: () => {},
} )}>
	<p>This browser does not support the canvas.</p>
</Canvas2D>
```

The element by itself:

- fits the canvas size to its parent and the sharpness to the screen (`devicePixelRatio`, at most `maxPixelRatio`, 2 by default)
- before every frame clears the canvas and sets the transform so that `render` draws in CSS pixels
- calls `render` every frame, but only when the canvas is on screen and the tab is visible
- calls `dispose` when the element goes away
- shows `children` when the 2D canvas does not work

With the [2D view](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#2d-view-cd2) in `render`: `ctx.transform( ...view.transform( width, height ) )`.

Theme colours are written as `light-dark(…)`, which the canvas does not understand. The starter's example passes each variable through `color` of a helper element and reads the result as `rgb(…)`.

## `Svg2D`: SVG with a 2D view

An `<svg>` covering its whole parent. It works in a hydrated component; on the server it draws an empty box, because the transform depends on a size only the browser knows.

```tsx
import { Svg2D } from "@h/svg-2d";

<Svg2D view={view} attach={( svg ) => { const p = new Pointer2D( svg, view, off ); return () => p.dispose(); }}>
	<circle r={1} />
</Svg2D>
```

| Field | What it means |
| --- | --- |
| `view` | the view: `transform( width, height )` and `listen( listener )`; `View2D` is enough |
| `children` | the drawing in drawing coordinates (y up), inside `<g transform="matrix(…)">` |
| `overlay` | a layer over the drawing in screen pixels: a function `( matrix, width, height )` |
| `attach` | a hook into the ready `<svg>`, e.g. `Pointer2D`; returns the clean-up |
| `title`, `class` | a description for screen readers, classes |

After every change of the view the element draws the drawing again. Text in the drawing is mirrored, because the y axis goes up; `transform="scale(1 -1)"` at the text straightens it. Text that must stand upright whatever the rotation goes in `overlay`.

## `Canvas3D`: 3D canvas

A WebGL canvas for a [three.js](https://threejs.org) scene. It works in a hydrated component. On the server it draws an empty box the size of its parent, so the page layout does not jump.

The package does not import three. The project passes its own module (`three={THREE}`), so the page has one copy. The `create` function makes the scene. It gets a ready `WebGLRenderer` and the canvas, and returns a view with three methods: `render( time )`, `resize( width, height )` and `dispose()`.

```tsx
import * as THREE from "three";
import { Canvas3D } from "@h/canvas-3d";

<Canvas3D three={THREE} create={( renderer, canvas ) => new MyScene( renderer, canvas )}>
	<p>This browser does not support WebGL.</p>
</Canvas3D>
```

The element by itself:

- fits the canvas size to its parent and the sharpness to the screen (`devicePixelRatio`, at most `maxPixelRatio`, 2 by default)
- calls `render` every frame, but only when the canvas is on screen and the tab is visible
- calls `dispose` and frees the renderer when the element goes away
- shows `children` when WebGL does not work

three is in the tsx-web library set: `init` writes it into `imports` and `browser-imports`. The [3D view controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#3d-view-cd3) handle the camera.

## Read on

- [What you can import](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import)
- [View controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls)
- [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration)
