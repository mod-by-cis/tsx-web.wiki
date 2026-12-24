[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały) · **English**

A **signal** is a value that tells the page by itself that it has changed. Only the place that shows it is refreshed, not the whole component.

```tsx
import { signal } from "@preact/signals";

const count = signal( 0 );

function Counter() {
	return <button type="button" onClick={() => count.value++}>{count}</button>;
}
```

- `signal( 0 )` creates a signal with a starting value
- `.value` reads or changes the value
- `{count}` in TSX shows it and watches for changes by itself

## Four functions to start with

| Function | What it does | Example |
| --- | --- | --- |
| `signal` | a value that can be changed | `const many = signal( 2 )` |
| `computed` | a value worked out from others | `const total = computed( () => many.value * 10 )` |
| `effect` | do something after every change | `effect( () => console.log( many.value ) )` |
| `useSignal` | a signal belonging to one component | `const many = useSignal( 0 )` |

`computed` knows by itself what it depends on. When `many` changes, `total` changes too.

## A signal or `useState`

| | `useState` | signal |
| --- | --- | --- |
| what is refreshed | the whole component | only the place with the value |
| one value shared by many components | has to be passed along | an import is enough |

For a single switch `useState` is enough. Signals help when many parts of a page look at the same data.

## Turning them on in 🌐️TSX-WEB

Signals are a separate library. `init` adds them by itself, in two files.

In `deno.jsonc`, in `imports`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core",
"@preact/signals/utils": "https://esm.sh/@preact/signals@2.12.0/utils?external=preact,@preact/signals-core,@preact/signals",
"@preact/signals-core": "https://esm.sh/@preact/signals-core@1.15.0"
```

In `ConfigTSXWEB.toml`:

```toml
browser-imports = [ "preact", "preact/", "@preact/signals", "@preact/signals/utils", "@preact/signals-core" ]
```

`@preact/signals/utils` holds helper components and hooks for signals. `@preact/signals-core` is the signal engine alone, without Preact.

Preact 11 needs signals from version 2.11.4 up.

Use them in [hydrated components](https://github.com/mod-by-cis/tsx-web/wiki/Hydration). On the server, a signal created outside a component would be shared by all visitors.

## Read on

- [A guide to signals in Preact](https://preactjs.com/guide/v11/signals/)
- [The code and description](https://github.com/preactjs/signals)
- [A proposal for signals in JavaScript itself](https://github.com/tc39/proposal-signals)
