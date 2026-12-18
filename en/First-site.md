[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Pierwsza-strona) · **English**

This page leads from an empty folder to a finished site on the internet. Each step is one command or one file.

## 1. A new project

```sh
deno run -A --reload jsr:@cis/tsx-web@0.1.0-rc.1 init my-site
cd my-site
deno task dev
```

`init` asks ten questions; Enter is enough for each one. Details: [New project](https://github.com/mod-by-cis/tsx-web/wiki/New-project). The server prints an address, usually `http://localhost:8000/`.

## 2. The first change

Open `web/routes/index.tsx`, change the text and save. The page in the browser reloads by itself.

## 3. A new page

```sh
deno run -A jsr:@cis/tsx-web new page cats
```

This makes `web/routes/cats/index.tsx` and an empty `web/routes/cats/index.css`. The folder is the address, so the page is at `/cats`. The style from `index.css` works only on this page.

## 4. A place in the navigation

Add to `web/routes/cats/index.tsx`:

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";

export const title = "Cats";
export const guide = RoutesGuide( { pos: "B", name: "Cats" } );
```

`title` is the title of the browser tab, and `guide` is the place in the navigation bar: [Navigation (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide).

## 5. A frame for several pages

```sh
deno run -A jsr:@cis/tsx-web new layout cats
```

`web/routes/cats/_layout.tsx` wraps the page `/cats` and all pages below it. Frames stack from the outermost (`web/routes/_layout.tsx`) to the innermost.

## 6. Your own parts

```sh
deno run -A jsr:@cis/tsx-web new element code/Card
deno run -A jsr:@cis/tsx-web new fragment code/Footer
```

- an element is a new HTML tag, e.g. `<Card>…</Card>`
- a fragment is a ready-made piece of a page, e.g. a footer

You can keep parts in any folder except `web/assets/`. The engine recognises them by the ending of the name: [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files).

## 7. Code and formulae

```tsx
import { tec } from "@cis/tsx-web/pipes/tec";
import { tex } from "@cis/tsx-web/pipes/tex";

<p>A variable {tec( "ts" )`const x = 1;`} and a formula {tex`\pi r^2`}</p>
```

These are pipes: [Code (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec), [Formulae (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex).

## 8. Something that reacts to the user

```sh
deno run -A jsr:@cis/tsx-web new hydration code/Counter
```

A `.hydration.tsx` file comes alive in the browser: [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration). Four bigger examples, with `<canvas>` and SVG: [Hydration examples](https://github.com/mod-by-cis/tsx-web/wiki/Hydration-examples).

## 9. State shared by several pages

```sh
deno run -A jsr:@cis/tsx-web new state cats
```

`web/routes/cats/_state.ts` holds signals whose value survives going from `/cats` to `/cats/black` and back.

## 10. Checking

| Command | What it gives |
| --- | --- |
| `deno run -A jsr:@cis/tsx-web routes` | the page map in the terminal |
| `deno run -A jsr:@cis/tsx-web doctor` | all checks without starting the server |
| the address `/__parts` in `deno task dev` | all parts with a preview |

When something breaks in `deno task dev`, the error shows on the page. Guard a place that may fail with `ErrorBoundary`: [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration#guard-errorboundary).

## 11. Publishing

```sh
deno task ghpages
```

`dist/` gets plain HTML, CSS and JavaScript files, ready for GitHub Pages: [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands).

## Read on

- [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands)
- [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files)
- [Hydration examples](https://github.com/mod-by-cis/tsx-web/wiki/Hydration-examples)
