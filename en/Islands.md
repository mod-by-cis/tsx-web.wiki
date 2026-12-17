[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Wyspy) · **English**

An ordinary page in TSX-WEB is finished HTML from the server. An **island** is a part of it that comes alive in the browser: it reacts to clicks, typing and mouse movement. The code of the rest of the page does not go to the browser.

## The first island

The file `site/client/Counter.island.tsx`:

```tsx
import { island } from "@cis/tsx-web/island";
import { useState } from "preact/hooks";

function Counter( { from }: { from: number } ) {
	const [ count, set ] = useState( from );
	return <button type="button" onClick={() => set( count + 1 )}>Clicked: {count}</button>;
}

export default island( import.meta.url, Counter );
```

On a page you use it like an ordinary component:

```tsx
import Counter from "@/site/client/Counter.island.tsx";

export default function Page() {
	return <Counter from={5} />;
}
```

## Three rules

1. The file is in `site/client/` and ends with `.island.tsx`.
2. You export the component with `export default island( import.meta.url, … )`.
3. The input must fit into JSON: numbers, texts, lists, objects.

You cannot pass a function as input, because the server sends the input to the browser as text.

## What happens, step by step

1. The server draws the island to HTML. You see it at once, before any JavaScript.
2. The browser fetches the code of the island, already turned into JavaScript.
3. Preact attaches the code to the ready HTML. This is called *hydration*.

## Content inside an island

`children` is the exception to the JSON rule. The server turns it into HTML, and the island only shows it:

```tsx
<Folding>
	<p>This text was made on the server.</p>
</Folding>
```

## Data that JSON cannot carry

The third argument of `island` runs on the server and turns the input into something JSON can hold:

```tsx
export default island( import.meta.url, Calendar, ( { day }: { day: Date } ) => ( { day: day.toISOString() } ) );
```

## Libraries in islands

An island may use Preact and whatever you list in `browser-imports`: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#browser-imports). Everything an island imports goes to the browser, so import only what you need.

## Read on

- [What are signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals)
- [What is Preact](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Preact)
- [Hooks in Preact](https://preactjs.com/guide/v11/hooks)
