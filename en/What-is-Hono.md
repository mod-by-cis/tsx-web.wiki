[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Hono) · **English**

Hono is a small library that **directs requests**. The browser asks for the address `/cats`, and Hono picks the function that will answer.

```ts
import { Hono } from "jsr:@hono/hono";

const app = new Hono();
app.get( "/", ( c ) => c.text( "Home page" ) );
app.get( "/cats", ( c ) => c.html( "<h1>Cats</h1>" ) );

export default app;
```

## In 🌐️TSX-WEB

Hono is inside the engine. You neither import nor configure it. Addresses come from folders:

```
web/routes/index.tsx         →  /
web/routes/cats/index.tsx    →  /cats
```

The engine turns this into plain `app.get( … )` calls, one for each page. Files from `web/assets/`, the code of hydrated components and the 404 page go through Hono too.

During the `ghpages` export the engine asks Hono for every page directly in memory, without the network, and saves the answers to files.

## Why Hono

- It uses only browser standards: `Request` and `Response`. It does not depend on Deno.
- It has no dependencies.
- It is on [JSR](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR), so npm is not needed.
- It also works in WebAssembly: [Hono and WASI](https://hono.dev/docs/getting-started/webassembly-wasi). That matters for [goal 2](https://github.com/mod-by-cis/tsx-web/wiki/Goal-2-independence-from-the-runtime).

🌐️TSX-WEB uses version 5.

## Read on

- [The Hono site](https://hono.dev/)
- [The standards it stands on](https://hono.dev/docs/concepts/web-standard)
- [Hono on JSR](https://jsr.io/@hono/hono)
- [The code](https://github.com/honojs/hono)
