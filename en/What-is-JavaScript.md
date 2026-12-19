[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JavaScript) · **English**

JavaScript is the programming language of browsers. It is responsible for **how a page behaves**: what happens after a click, how to refresh data without reloading.

```js
const button = document.querySelector( "button" );
button.addEventListener( "click", () => {
	button.textContent = "Clicked!";
} );
```

## Two parts that are easy to confuse

- **The language itself**: variables, functions, lists, classes. The ECMAScript standard describes it.
- **Web APIs**: what the browser provides, e.g. `document` or `fetch`. Other standards describe them.

That is why the same language also works on a server, in Deno and Ende. Only `document` is missing there, because there is no page.

## In 🌐️TSX-WEB

You do not write JavaScript directly. You write in [TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TypeScript) and [TSX](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX), and the browser gets finished JavaScript. The loader makes it: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader).

Of your code, only [hydrated components](https://github.com/mod-by-cis/tsx-web/wiki/Hydration) and what they import go to the browser. The server turns the rest into HTML. Besides that, every page gets the start-up code together with Preact.

## Modules

Code is divided into files that take parts from one another with `import` and `export`:

```js
import { h } from "preact";
export function greeting() { … }
```

These are **ES modules**, written into the standard. The older way, `require()`, comes from Node, and 🌐️TSX-WEB does not use it.

## The standard

- [ECMA-262](https://262.ecma-international.org/): official editions, a new one every June
- [The current draft](https://tc39.es/ecma262/): improved day to day
- [TC39 proposals](https://github.com/tc39/proposals): what may enter the next editions

The standard is for makers of engines. MDN is better for learning.

## Read on

- [JavaScript guide, MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [The Modern JavaScript Tutorial](https://javascript.info/)
- [Web APIs, MDN](https://developer.mozilla.org/en-US/docs/Web/API)
