[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TypeScript) · **English**

TypeScript is JavaScript with **types**. A type says what may be in a variable: a number, a text, a list, a particular object. The editor can then find mistakes before you run the site.

```ts
function price( pieces: number, each: number ): string {
	return `£${pieces * each}`;
}

price( "3", 10 ); // the editor underlines it: a text instead of a number
```

The browser does not know types. They are removed before sending, and plain [JavaScript](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JavaScript) remains.

## What you gain

- mistakes show while you type
- the editor suggests names of fields and functions
- renaming covers the whole project at once
- a type is a description that never goes out of date

## TypeScript 7.0 and 7.1

Version 7 is a big change: the compiler was rewritten as an **ordinary program** in the Go language. Before that it was a script for Node.

| Version | Date | What matters |
| --- | --- | --- |
| 7.0 | July 2026 | a native program, about 10 times faster; runs without Node |
| 7.1 | RC version of 4 December 2026 | can be used from other programs again (API); a trial compiler in WebAssembly |

Two things count for us:

- **no Node**: this is what makes `loader = "loader without node"` possible
- **`tsc.wasm` in 7.1**: the compiler in one file for all systems, see [Goal 1](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader#a-possible-step-in-between)

The announcement of 7.1 RC: [the TypeScript blog](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).

## In 🌐️TSX-WEB

- `.ts` is ordinary code, `.tsx` is code with tags: [What is TSX](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX)
- Deno runs the pages and the engine, and removes the types itself
- the loader turns the code of hydrated components: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader)
- **the server does not check types**. The editor does, and for the whole project the command `deno check`

In the editor you need [TypeScript 7 from the VS Code extension](https://github.com/mod-by-cis/tsx-web/wiki/VS-Code-editor).

## `.d.ts` files

These are descriptions of types alone, with no working code: [Type definitions](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions).

## Read on

- [Documentation](https://www.typescriptlang.org/docs/)
- [TypeScript in 5 minutes](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html): for people who know JavaScript
- [The playground](https://www.typescriptlang.org/play/): you write in the browser and see the result at once
- [The code of TypeScript 7](https://github.com/microsoft/typescript-go)
