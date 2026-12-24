[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu) · **English**

The engine recognises two fixed folders in a project and other files by the ending of their name. Paths start from the folder that holds `start.ts`.

## Fixed folders

```
web/
  routes/      pages; the folder is the address
  assets/      files sent as they are: images, fonts, styles.css
```

- `web/routes/cats/index.tsx` is the page `/cats`
- `web/routes/cats/index.css` works only on that page
- `web/assets/styles.css` works on all pages and wins over every other CSS
- a folder in `web/routes/` that starts with `_` is not an address
- a `_cluster.ts` file names a navigation group that has no page of its own: [Navigation](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide#a-group-without-a-page-_clusterts)

## Branch frame: `_layout.tsx`

A `_layout.tsx` file in a route folder wraps the page of that folder and every page below it. The page comes in as `children`:

```tsx
export default function Frame( { children }: { children?: preact.ComponentChildren } ) {
	return <div class="docs">{children}</div>;
}
```

Frames nest: first `web/routes/_layout.tsx`, then the frames of deeper and deeper folders. A `_layout.css` may lie next to it.

## Branch state: `_state.ts`

A `_state.ts` file in a route folder holds [signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals) shared by the page of that folder and the pages below it. The value survives going to another page, because it is kept in `sessionStorage` until the tab is closed:

```ts
import { signal } from "@preact/signals";
import { sessionState } from "@cis/tsx-web/page/state";

export const mice = sessionState( import.meta.url, "mice", signal( 0 ) );
```

- the value must be something JSON can hold
- the server draws the starting value, and the browser shows the saved one after [hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration)
- a page outside the branch may not use this file; the server will not start then

## Parts: anywhere

You may keep components wherever you like, except `web/assets/`. The engine finds them through the imports of pages and frames, and recognises them by the ending of the name:

| Ending | What it is |
| --- | --- |
| `.hydration.tsx` | a component [hydrated](https://github.com/mod-by-cis/tsx-web/wiki/Hydration) in the browser |
| `.element.tsx`, `.elements.tsx` | elements, that is new HTML tags |
| `.pipe.tsx`, `.pipes.tsx` | pipes: tagged templates, like [Tec](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec) and [Tex](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex) |
| `.fragment.tsx`, `.fragments.tsx` | ready-made fragments of a page |

A `.css` file with the same name goes only onto pages that use that component. A component may also have extra stylesheets with a marker in the name, e.g. `Card.dark.element.css` next to `Card.element.tsx`.

A part's file may export `preview`, a function that returns an example of use. In `deno task dev` the page `/__parts` shows all parts and draws their previews:

```tsx
export const preview = () => <Card>sample content</Card>;
```

### What a pipe is

A pipe is a kind of macro: it lets you get something by writing something else, or by describing it in some language. For example, a formula written in LaTeX becomes a drawn formula (KaTeX does that). Likewise, program code typed as plain text becomes a coloured code block (highlight.js does that).

A pipe is not just any component. It is always written as a **tagged template** (a mechanism of JavaScript itself) in one of two forms:

| Form | Example |
| --- | --- |
| `` tag`content` `` | `` tec`const x = 1;` ``, `` tex`a^2 + b^2` ``, `` texBlock`…` `` |
| `` tag( parameters… )`content` `` | `` tec( "ts" )`const x = 1;` ``, `` tecs( "ts" )`…` `` |
| either of them, with `${…}` inserts | `` tec( "ts" )`const x = ${2 + 3};` `` gives `const x = 5;` |

The content between the backticks is in any chosen language: TypeScript, LaTeX or another. The pipe turns it into a piece of the page.

The content may hold `${…}` inserts. These are plain JavaScript: they are worked out before the pipe, and the result goes into the content as text. This is how you put a value from a variable into code or a formula, e.g. `` tex`r = ${radius}` ``. When you need a literal `${` in Tec, write `\${`. A `.pipe.tsx` file may export, next to the pipe, a component that draws it (like `Tec` and `Tex`), but the input of a pipe is always a tagged template. A component that takes only properties and children is an element (`.element.tsx`).

## Who wins in CSS

```
reset  <  shell  <  element  <  fragment  <  layout  <  route  <  styles.css
```

- `reset`: evening out differences between browsers and zeroing their styles; you turn off each of the two files in [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#css-reset)
- `shell`: the base from the engine, theme variables (`theme.css`) and navigation
- `element`: elements, hydrated components and pipes, also those from the package
- `fragment`: fragments
- `layout`: frames, `_layout.css`
- `route`: the page's `index.css`

A later layer wins over an earlier one. More: [What is CSS](https://github.com/mod-by-cis/tsx-web/wiki/What-is-CSS).
