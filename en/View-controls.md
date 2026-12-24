[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku) · **English**

View controls move, rotate and zoom a view. They do not depend on what the view shows. All that matters is whether the view is 2D or 3D.

Controls are plain `.ts` files with no look: handlers to connect to sliders, buttons, sticks and locks. Elements give them a look, e.g. [`Slider`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#slider), [`Button`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#button), [`Stick`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#stick-movement-stick) and [`Knob`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#knob-rotation-knob), and the drawing goes into [`Svg2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#svg2d-svg-with-a-2d-view) or [`Canvas2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas2d-2d-canvas). The 2D and 3D settings are independent of each other.

Short name in imports: `@c/`, e.g. `@c/d2/view`. Controls work in a [hydrated component](https://github.com/mod-by-cis/tsx-web/wiki/Hydration).

## The `offMov` and `offRot` locks

```ts
import { PointerOff } from "@c/pointer-off";

const off = new PointerOff();
off.toggle( "offRot" ); // the rotation lock button
```

| Lock | What it turns off |
| --- | --- |
| `offMov` | moving and zooming with the mouse and touch |
| `offRot` | rotating with the mouse and touch |

A lock turns off only the reaction to the mouse and touch. Sliders, buttons and sticks keep working.

`PointerOff` has `read()`, `set( key, value )`, `toggle( key )` and `listen( listener )`.

## 3D view: `@c/d3/`

The camera circles around the centre of the scene. The maths is done with three: the project passes its own module.

```ts
import * as THREE from "three";
import { View3D } from "@c/d3/view";
import { Pointer3D } from "@c/d3/pointer";

const view = new View3D( THREE, camera, { position: [ 4.2, 3.3, 5.2 ], pov_axper: 42 } );
view.set( "rot_axver", 30 ); // slider: rotation around the vertical screen axis
view.set( "mov_axper", 2 ); // twice as close
const pointer = new Pointer3D( canvas, view, off );
// when cleaning up: pointer.dispose();
```

### Screen axes

| Axis | From |
| --- | --- |
| `axver` | axis vertical: the vertical screen axis |
| `axhor` | axis horizontal: the horizontal screen axis |
| `axper` | axis perspective: the axis into the screen |

### Settings

| Setting | What it does |
| --- | --- |
| `rot_axver`, `rot_axhor`, `rot_axper` | rotation around a screen axis, in degrees |
| `mov_axver`, `mov_axhor` | movement along a screen axis |
| `mov_axper` | movement along `axper`: coming closer and moving away, not a separate zoom |
| `pov_axper` | point of view: the strength of perspective, the field of view |

`View3D` has `read()` (values of all settings), `set( setting, value )`, `reset()` and `listen( listener )`. Rotations count from what you see now.

### Mouse and touch: `Pointer3D`

- one finger or the left button: rotation `rot_axver`, `rot_axhor`; `offRot` locks it
- two fingers or the right button: moving `mov_axhor`, `mov_axver`
- spreading two fingers and the wheel: `mov_axper`
- `offMov` locks moving and `mov_axper`

## 2D view: `@c/d2/`

A right-handed system: x to the right, y up, angles grow anticlockwise. Flipping the y axis of SVG and canvas stays inside the code (`View2D.transform`).

```ts
import { View2D } from "@c/d2/view";
import { Pointer2D } from "@c/d2/pointer";

const view = new View2D( 40 ); // 40 screen pixels per drawing unit
view.step( [ "yy", 1 ], 20 ); // a camera step of 20 pixels in the positive mov_yy direction
view.zoomStep( 1 ); // the "+" button
const [ a, b, c, d, e, f ] = view.transform( width, height ); // e.g. ctx.setTransform( a, b, c, d, e, f )
const pointer = new Pointer2D( canvas, view, off );
```

### 12 movement axes

The axes are π/12 apart. Each has two directions: the positive one is an angle in [0, π), the negative one in [π, 2π).

| Axis | Positive | Negative |
| --- | --- | --- |
| `mov_xx` | 0 | π |
| `mov_xw` | π/12 | 13π/12 |
| `mov_wx` | π/6 | 7π/6 |
| `mov_ww` | π/4 | 5π/4 |
| `mov_wy` | π/3 | 4π/3 |
| `mov_yw` | 5π/12 | 17π/12 |
| `mov_yy` | π/2 | 3π/2 |
| `mov_yv` | 7π/12 | 19π/12 |
| `mov_vy` | 2π/3 | 5π/3 |
| `mov_vv` | 3π/4 | 7π/4 |
| `mov_vx` | 5π/6 | 11π/6 |
| `mov_xv` | 11π/12 | 23π/12 |

A move is a camera step from where it stands now, in a direction counted from the camera centre relative to the screen. The x/y system of the drawing and earlier steps do not matter.

### Rotation and zoom around the camera centre

| Setting | What it does |
| --- | --- |
| `rot_cp` | center point: rotation around the camera centre; a fraction of π stored as `[numerator, denominator]`, with a detent every π/12 |
| `mov_cp` | zoom around the camera centre, logarithmic scale: magnification = 2^k; the "+" and "−" buttons, pinch, mouse wheel |

Fractions of π are handled by the functions in `@c/d2/pi-fraction`: `piFraction`, `addPi`, `piRadians`, `piText`.

### Movement stick: `Stick2D`

A tilt in one of 24 directions: the nearest one wins, and exactly halfway between two a random draw decides. The strength of the tilt is the speed. When released, the stick returns to the centre.

`Stick2D` has `tilt( dx, dy, radius )`, `release()` and `frame( seconds )`, and for drawing the stick `direction` and `strength`.

### Rotation knob: `Knob2D`

The view turns as far as you turn the knob, with a detent every π/12. `Knob2D` has `grab`, `turn`, `release` and `steps`.

### Mouse and touch: `Pointer2D`

`Pointer2D` (and `Pointer3D` too) takes an `HTMLElement` or an `SVGElement`, so it works on a `<canvas>` and on an `<svg>`.


- dragging: the drawing follows the finger or the mouse
- the wheel and pinching with two fingers: zoom `mov_cp`
- rotating two fingers: `rot_cp`, with a detent every π/12
- `offMov` locks dragging and zoom, `offRot` locks rotation

## Example

Examples in the [example project](https://github.com/mod-by-cis/tsx-web/wiki/Example-project-starter):

- 2D: [SVG: compass rose](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/SVG/) and [Canvas2D: graph](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Canvas2D/), with `Stick`, `Knob` and the shared view bar: [description](https://github.com/mod-by-cis/tsx-web/wiki/Example-project-starter#the-shared-2d-view-bar)
- 3D: a full example with `Cockpit`, `Canvas3D` and the 3D controls on the page [Cockpit & Canvas3D](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Cockpit-and-Canvas3D/) ([description](https://github.com/mod-by-cis/tsx-web/wiki/Example-project-starter#the-cockpit--canvas3d-page))

## Read on

- [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements)
- [What you can import](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import)
