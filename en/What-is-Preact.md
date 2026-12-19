[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Preact) · **English**

Preact is a small library for building pages from **components**. A component is a function that gets data and gives back a piece of a page.

```tsx
function Greeting( { name }: { name: string } ) {
	return <p>Hello, {name}!</p>;
}

<Greeting name="Olive" />;
<Greeting name="John" />;
```

You write it once and use it many times.

## Preact and React

You write components just as in [React](https://react.dev/). Preact is many times smaller and closer to the browser: it uses ordinary events and ordinary attribute names, e.g. `class`. The full list: [differences to React](https://preactjs.com/guide/v11/differences-to-react).

## In 🌐️TSX-WEB

Preact works in two places:

1. **On the server** it turns components into HTML. `preact-render-to-string` does this.
2. **In the browser** it [hydrates](https://github.com/mod-by-cis/tsx-web/wiki/Hydration) chosen components: it attaches clicks to the ready HTML.

A component without `hydrate` runs only on the server. `onClick` in it will do nothing.

## Hooks: the memory of a component

A hydrated component can remember something:

```tsx
import { useState } from "preact/hooks";

function Switch() {
	const [ on, set ] = useState( false );
	return <button type="button" onClick={() => set( !on )}>{on ? "yes" : "no"}</button>;
}
```

| Hook | What for |
| --- | --- |
| `useState` | a remembered value; changing it refreshes the component |
| `useEffect` | do something after showing, e.g. start a clock |
| `useRef` | access to the real tag on the page |
| `useMemo` | do not compute the same thing twice |

Another way to do the same is [signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals).

## The version

`init` writes Preact 11.3.0 into `deno.json`. You change the version in three places at once:

```json
"preact": "https://esm.sh/preact@11.3.0",
"preact/": "https://esm.sh/preact@11.3.0/",
"preact-render-to-string": "https://esm.sh/preact-render-to-string@6.8.4?external=preact"
```

The first two lines must have **the same** version. The third has the ending `?external=preact`: it then takes Preact from those two lines. Otherwise there will be two copies, and hooks will stop working (error `Cannot read properties of undefined (reading '__H')`). Preact 11 needs `preact-render-to-string` from 6.8.2 up.

## Read on

- [The Preact site](https://preactjs.com/)
- [A tutorial in the browser](https://preactjs.com/tutorial/)
- [Components](https://preactjs.com/guide/v11/components) and [hooks](https://preactjs.com/guide/v11/hooks)
- [Rendering to HTML on the server](https://preactjs.com/guide/v11/server-side-rendering)
- [React: learning](https://react.dev/learn): a good explanation of components themselves
- [The code of Preact](https://github.com/preactjs/preact)
