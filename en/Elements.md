[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Elementy) · **English**

Elements are new HTML tags from the package. They come in two groups:

| Group | Short name | Where it works |
| --- | --- | --- |
| `elements/universal/` | `@u/` | everywhere: on the server and in a hydrated component (`*.hydration.tsx`) |
| `elements/hydration/` | `@h/` | only in a hydrated component; on the server it draws an empty container |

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
