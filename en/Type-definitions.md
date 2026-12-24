[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów) · **English**

The `types/` folder holds **type definitions**: `.d.ts` files that tell the editor which functions exist, what they accept and what they return.

## What for

You type `Deno.readTextFile(` and the editor shows what to put in the brackets, with a description. In these files the descriptions are **in Polish**. When you give a number instead of a path, the editor underlines the mistake.

A `.d.ts` file holds no working code, only a description. Compare:

```ts
// an ordinary .ts file: description and behaviour
export function add( a: number, b: number ): number {
	return a + b;
}

// a .d.ts file: only the description
export declare function add( a: number, b: number ): number;
```

## What is in the folder

| File | What it describes | Version |
| --- | --- | --- |
| `deno.d.ts` | all `Deno.…` functions | |
| `ende.d.ts` | the same for Ende | 2026.12.12 |
| `preact.d.ts` | Preact, hooks, JSX and `preact-render-to-string` | 11.3.0 |
| `preact-signals.d.ts` | signals | 2.12.0 |
| `remap.d.ts` | the same types under the names `@cis/tsx-web/remap/…` | |
| `tsx-web.d.ts` | the package parts under full addresses and under the short names `@u/…`, `@h/…`, `@p/…`, `@c/…` | |
| `ConfigTSXWEB.schema.json` | the schema of `ConfigTSXWEB.toml`: hints and checks in the editor | |
| `LICENSE-MIT.txt` | the licence of these definitions | |

## `deno.d.ts` or `ende.d.ts`

A project may have only **one** of them. Both describe the same names, so together they would give errors about double definitions. `init` chooses by itself: run in Deno it copies `deno.d.ts`, run in Ende it copies `ende.d.ts`.

## How to add them

- in a new project: `init` adds them by itself; the `--no-types` flag skips them
- in an existing one: run `init` again; it adds only what is missing
- after a new package version: `fix-types` refreshes the files; it replaces a different file and puts the old version in `trash/types/`

`tsconfig.json` is created with them. It tells the editor where to look.

## Who uses them

- **The editor**: yes, for hints.
- **The server**: no. The site works the same without this folder.
- **The browser**: no. They never go there.

So you can delete the folder at any time and nothing breaks.

## Where they come from

They are definitions by the authors of Deno, Ende and Preact, with descriptions translated into Polish. All are under the MIT licence.

## Read on

- [What is TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TypeScript)
- [`.d.ts` files: the TypeScript handbook](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html)
- [Documentation of Deno functions](https://docs.deno.com/api/deno/)
- [Documentation of Ende functions](https://docs.ende.sh/api/ende/)
