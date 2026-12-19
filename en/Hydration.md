[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration) · **English**

An ordinary page in 🌐️TSX-WEB is finished HTML from the server. **Hydration** makes a chosen component start working in the browser: it reacts to clicks, typing and mouse movement. The code of the rest of the page does not go to the browser. That is why it is also called *partial hydration*.

## The first hydrated component

The file `web/client/Counter.hydration.tsx`:

```tsx
import { hydrate } from "@cis/tsx-web/page/hydration";
import { useState } from "preact/hooks";

function Counter( { from }: { from: number } ) {
	const [ count, set ] = useState( from );
	return <button type="button" onClick={() => set( count + 1 )}>Clicked: {count}</button>;
}

export default hydrate( import.meta.url, Counter );
```

On a page you use it like an ordinary component:

```tsx
import Counter from "@/web/client/Counter.hydration.tsx";

export default function Page() {
	return <Counter from={5} />;
}
```

## Three rules

1. The file ends with `.hydration.tsx` and lies anywhere in the project except `web/assets/`.
2. You export the component with `export default hydrate( import.meta.url, … )`.
3. The input must fit into JSON: numbers, texts, lists, objects.

You cannot pass a function as input, because the server sends the input to the browser as text.

## What happens, step by step

1. The server draws the component to HTML. You see it at once, before any JavaScript.
2. The browser fetches the code of the component, already turned into JavaScript.
3. Preact attaches the code to the ready HTML. This is called *hydration*.

## Content inside the component

`children` is the exception to the JSON rule. The server turns it into HTML, and the component only shows it:

```tsx
<Folding>
	<p>This text was made on the server.</p>
</Folding>
```

## Data that JSON cannot carry

The third argument of `hydrate` runs on the server and turns the input into something JSON can hold:

```tsx
export default hydrate( import.meta.url, Calendar, ( { day }: { day: Date } ) => ( { day: day.toISOString() } ) );
```

## Libraries in hydrated components

A hydrated component may use Preact and whatever you list in `browser-imports`: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#browser-imports). Everything it imports goes to the browser, so import only what you need.

## An error in one component

Every hydrated component comes alive on its own, inside an error boundary. When one throws an error in the browser, or its module does not load:

- the HTML from the server stays in its place, as without JavaScript
- the element gets the attribute `data-hydration-error` with the error text
- the error goes to the browser console, and in `deno task dev` also to a red panel in the bottom right corner of the page
- the other components on the page keep working

There is nothing to turn on. This boundary works only in the browser. An error while drawing on the server stops the whole page, unless that place is guarded by `ErrorBoundary`.

## Guard: `ErrorBoundary`

It guards a chosen place on a page. When something inside throws an error, only that place fails, and the rest of the page is drawn:

```tsx
import { ErrorBoundary } from "@cis/tsx-web/page/error-boundary";

<ErrorBoundary name="3D chart">
	<Chart3D />
</ErrorBoundary>
```

- it works on the server and in the browser, also inside a hydrated component
- in `deno task dev` a red frame with the `name` and the message takes the place of the children
- in `start` and `ghpages` that place is empty
- the error always goes to the terminal (server) or the console (browser)

The engine itself turns on `options.errorBoundaries` in Preact, without which `preact-render-to-string` does not catch errors on the server.

## Read on

- [Hydration examples: canvas, three.js, SVG](https://github.com/mod-by-cis/tsx-web/wiki/Hydration-examples)
- [What are signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals)
- [What is Preact](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Preact)
- [Hooks in Preact](https://preactjs.com/guide/v11/hooks)
