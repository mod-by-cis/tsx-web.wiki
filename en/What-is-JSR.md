[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR) · **English**

JSR is a registry of packages for TypeScript and JavaScript. 🌐️TSX-WEB comes from here.

```ts
import { parse } from "jsr:@std/toml@^1.0.11";
```

## How to read this address

| Part | Meaning |
| --- | --- |
| `jsr:` | take it from JSR |
| `@std` | the **scope**: whose package it is |
| `toml` | the name of the package |
| `^1.0.11` | the version: from 1.0.11, but before 2.0.0 |

Before version 1 the caret is stricter: `^0.1.0` means from 0.1.0, but before 0.2.0.

## How it differs from npm

- The author sends **TypeScript**, not processed JavaScript. You see the real code.
- There are only [ES modules](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JavaScript#modules).
- The documentation of a package is made by itself, from comments in the code.
- A released version cannot be replaced.
- Deno and Ende fetch packages by themselves, with no installing.

## What a package may not do

A package on JSR **may not import from `https://` addresses**. That is why 🌐️TSX-WEB does not contain Preact from esm.sh, and your project supplies it: [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file).

## What 🌐️TSX-WEB takes from JSR

| Package | What for |
| --- | --- |
| [`@hono/hono`](https://jsr.io/@hono/hono) | directing requests: [What is Hono](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Hono) |
| [`@std/toml`](https://jsr.io/@std/toml) | reading `ConfigTSXWEB.toml` |
| [`@std/jsonc`](https://jsr.io/@std/jsonc) | reading `deno.json` with comments |
| [`@deno/loader`](https://jsr.io/@deno/loader) and [`@std/encoding`](https://jsr.io/@std/encoding) | only for the loader `"@deno/loader with node:fs"` |

## Read on

- [The JSR site](https://jsr.io/) and [documentation](https://jsr.io/docs)
- [Why it was made](https://jsr.io/docs/why)
- [The standard library `@std`](https://jsr.io/@std): small, proven tools
- [Publishing to JSR](https://github.com/mod-by-cis/tsx-web/wiki/Publishing-to-JSR)
