[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować) · **English**

You import ready-made parts from the `@cis/tsx-web` package. Each has its own address, so a page gets only what it uses.

## The engine

| Address | What it gives | Page |
| --- | --- | --- |
| `@cis/tsx-web` | `start` | [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file) |
| `@cis/tsx-web/routes/guidebar` | `RoutesGuide`, `RoutesCluster` | [Navigation (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide) |
| `@cis/tsx-web/page/hydration` | `hydrate` | [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration) |
| `@cis/tsx-web/page/state` | `sessionState` | [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files#branch-state-_statets) |
| `@cis/tsx-web/page/error-boundary` | `ErrorBoundary` | [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration#guard-errorboundary) |
| `@cis/tsx-web/page/class-names` | `cx`: joins CSS class names, skips empty ones | |

## Parts with a short name

`init` adds four short names to `deno.jsonc`. Each covers one group of parts:

| Short name | Full address | What it is |
| --- | --- | --- |
| `@u/` | `@cis/tsx-web/elements/universal/` | elements that work everywhere: on the server and in a hydrated component |
| `@h/` | `@cis/tsx-web/elements/hydration/` | elements that work only in a hydrated component |
| `@p/` | `@cis/tsx-web/pipes/` | pipes: code and formulae |
| `@c/` | `@cis/tsx-web/controls/` | 2D and 3D view controls |

`@u/section` and `@cis/tsx-web/elements/universal/section` are the same file. The engine recognises both.

| Short name | What it gives | Page |
| --- | --- | --- |
| `@u/section` | `Section` | [Section](https://github.com/mod-by-cis/tsx-web/wiki/Section-element) |
| `@u/table` | `Table`, `Box`, `Row`, `Col`, `repeat` | [Table](https://github.com/mod-by-cis/tsx-web/wiki/Table-element) |
| `@u/p` | `P` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#p-paragraph) |
| `@u/href-list` | `HrefList` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#hreflist-footer-with-links) |
| `@u/cockpit` | `Cockpit` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#cockpit-view-with-drawers) |
| `@u/button` | `Button` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#button) |
| `@u/label` | `Label` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#label) |
| `@u/input` | `Input` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#input-field) |
| `@u/checkbox` | `Checkbox` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#checkbox) |
| `@u/slider` | `Slider` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#slider) |
| `@u/stick` | `Stick` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#stick-movement-stick) |
| `@u/knob` | `Knob` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#knob-rotation-knob) |
| `@h/canvas-3d` | `Canvas3D` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas3d-3d-canvas) |
| `@h/canvas-2d` | `Canvas2D` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas2d-2d-canvas) |
| `@h/svg-2d` | `Svg2D` | [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements#svg2d-svg-with-a-2d-view) |
| `@p/tec` | `tec`, `tecs`, `Tec` | [Code (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec) |
| `@p/tex` | `tex`, `texBlock`, `Tex` | [Formulae (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex) |
| `@c/pointer-off` | `PointerOff` | [View controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#the-offmov-and-offrot-locks) |
| `@c/d2/names`, `@c/d2/pi-fraction`, `@c/d2/view`, `@c/d2/stick`, `@c/d2/knob`, `@c/d2/pointer` | 2D view | [View controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#2d-view-cd2) |
| `@c/d3/names`, `@c/d3/view`, `@c/d3/pointer` | 3D view | [View controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#3d-view-cd3) |

The start of the address tells you what a part is:

- `routes`: addresses and navigation
- `page`: hydration, state and page helpers
- `elements`: new HTML tags, optional
- `pipes`: pipes, i.e. tagged templates (`` tec`…` ``, `` tec( "ts" )`…` ``) for code and formulae; every project has them. See [What is a pipe](https://github.com/mod-by-cis/tsx-web/wiki/Project-files#what-a-pipe-is)
- `controls`: moving, rotating and zooming a view, with no look of their own

## `@cis/tsx-web` or `jsr:@cis/tsx-web`

It is the same package.

- `jsr:@cis/tsx-web` is the **full address**. It works everywhere, also in the terminal.
- `@cis/tsx-web` is a **short name**. It works in a project because `deno.jsonc` says what it means:

```jsonc
"imports": {
	"@cis/tsx-web": "jsr:@cis/tsx-web@^0.1.3-beta.7",
	"@u/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/elements/universal/",
	"@h/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/elements/hydration/",
	"@p/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/pipes/",
	"@c/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/controls/"
}
```

The group short names have a `jsr:/` address with a slash. Without it Deno does not join the prefix with the rest of the address.

Use the short names in page files. Then you change the version in one place. More: [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from).

## What is allowed in hydrated components

The code of a hydrated component runs in the browser, so not every import makes sense there.

| Address | Page | Hydrated component |
| --- | --- | --- |
| `/page/hydration`, `/page/state`, `/page/error-boundary`, `/page/class-names` | yes | yes |
| `@u/…`, `@p/tec` | yes | yes |
| `@h/…` | yes: on the server it draws an empty container | yes |
| `@c/…` | yes, but `Pointer2D` and `Pointer3D` listen to the mouse and touch, so they work only in the browser | yes |
| `@p/tex` | yes | no: formulae are made on the server |
| `/routes/guidebar` | yes | no: navigation is made on the server |

## Styles

Parts have their own CSS. It goes only onto pages that use them. You do not need to include it anywhere.

## Example page

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";
import { tec } from "@p/tec";
import { Section } from "@u/section";

export const title = "About cats";
export const guide = RoutesGuide( { pos: "B", name: "Cats" } );

export default function AboutCats() {
	return (
		<main class="page">
			<Section levelNesting={1} title="About cats">
				<p>A cat in code: {tec`const cat = "Tom";`}</p>
			</Section>
		</main>
	);
}
```
