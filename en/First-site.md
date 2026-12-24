[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Pierwsza-strona) · **English**

This page leads from an empty folder to a finished site on the internet. Each step is one command or one file.

## 1. A new project

```sh
deno run -A jsr:@cis/tsx-web init "My site" --repo my-site --page-lang en-GB
cd my-site
deno task dev
```

The same from the menu: `deno run -A jsr:@cis/tsx-web --ui --lang en`. Details: [New project](https://github.com/mod-by-cis/tsx-web/wiki/New-project). The server prints an address, usually `http://localhost:8000/`.

## 2. The first change

Open `web/routes/index.tsx`, change the text and save. The page in the browser reloads by itself.

## 3. A new page

```sh
deno task x new page cats
```

`deno task x` runs the package commands in this project's version. Instead of it you can write `deno run -A jsr:@cis/tsx-web`.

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
deno task x new layout cats
```

`web/routes/cats/_layout.tsx` wraps the page `/cats` and all pages below it. Frames stack from the outermost (`web/routes/_layout.tsx`) to the innermost.

## 6. Your own parts

```sh
deno task x new element code/Card
deno task x new fragment code/Footer
```

- an element is a new HTML tag, e.g. `<Card>…</Card>`
- a fragment is a ready-made piece of a page, e.g. a footer

You can keep parts in any folder except `web/assets/`. The engine recognises them by the ending of the name: [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files).

Ready-made elements from the package, e.g. `Section`, `Table`, `Button`, `Slider`: [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements).

## 7. Code and formulae

```tsx
import { tec } from "@p/tec";
import { tex } from "@p/tex";

<p>A variable {tec( "ts" )`const x = 1;`} and a formula {tex`\pi r^2`}</p>
```

These are pipes: [Code (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec), [Formulae (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex).

## 8. Something that reacts to the user

```sh
deno task x new hydration code/Counter
```

A `.hydration.tsx` file comes alive in the browser: [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration). Four bigger examples, with `<canvas>` and SVG: [Hydration examples](https://github.com/mod-by-cis/tsx-web/wiki/Hydration-examples).

## 9. State shared by several pages

```sh
deno task x new state cats
```

`web/routes/cats/_state.ts` holds signals whose value survives going from `/cats` to `/cats/black` and back.

## 10. Checking

| Command | What it gives |
| --- | --- |
| `deno task x routes` | the page map in the terminal |
| `deno task x doctor` | all checks without starting the server |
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
