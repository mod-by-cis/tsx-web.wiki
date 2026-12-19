[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Cele) · **English**

🌐️TSX-WEB has two goals. The first is the main one; the second grows out of it.

## 1. Our own loader

Written in [Rust](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Rust), compiled to [WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WebAssembly). It is to turn TypeScript and TSX into JavaScript for the browser by itself. Without Node, without npm, without separate programs to install.

Details: [Goal 1: our own loader](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader).

## 2. Independence from the runtime

The same project is to run in Deno, in Ende and in **🌐️TSX-WEB's own runtime**, which will be the default in the end.

Details: [Goal 2: independence from the runtime](https://github.com/mod-by-cis/tsx-web/wiki/Goal-2-independence-from-the-runtime).

## How we choose

We judge every path first against the goal: **no technical debt, and independence**. Only then against speed. Speed is a means, not the goal.

That is why we do not embed a JavaScript engine of our own (e.g. V8 through `deno_core`): it is the same burden we leave behind by dropping Node and Deno.

## Two plans

**🟦 Plan one: the heart (works today).** You have Deno and VS Code with TypeScript 7. You write TypeScript with Preact and take libraries from JSR, esm.sh or your disk. You run `@cis/tsx-web` and have your site. You can put it on GitHub Pages. This plan stays. Later: Ende instead of Deno, and other places to publish.

**🟩 Plan two: 🌐️TSX-WEB as a PWA.** The site `https://mod-by-cis.github.io/tsx-web`, which you install as an app (PWA) on a phone or a computer. No Deno, no Ende, and it works offline too.

1. You write code in the PWA editor.
2. You press "START" and see the result in a separate tab. No build step and no server.
3. You pack the project into one file and send it, e.g. to a USB stick or a cloud drive.
4. Someone else opens it on their side: in the same PWA or in plan 🟦.

## Roadmap

A plan, not a release promise. The full version, with open questions and sources: [`roadmap.md`](https://github.com/mod-by-cis/tsx-web/blob/main/roadmap.md) (in Polish).

Marks: ✅ agreed, 💭 idea to discuss.

### Loader: the way to WASM

1. 💭 Default loader `"loader without node"`; `init` and `doctor` check that TypeScript 7 is there.
2. 💭 The loader gets a file's **content** instead of its address. Then WASM needs no disk access.
3. 💭 Trying an in-between step: TypeScript 7.1 in WASM (`tsc.wasm`) or tsrs (TypeScript ported to Rust).
4. ✅ Goal: our own loader in Rust → WASM ([Goal 1](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader)).

### Plan 🟩: PWA

- ✅ The editor in egui + Rust → WASM.
- ✅ "START": a Service Worker instead of a server, the WASM loader turns TSX into JS in memory, and the browser runs the pages' JavaScript.
- 💭 Files: a folder from disk where the browser allows it; everywhere else a project in the PWA's storage, with `.zip` import and export. The PWA picks by itself.
- ✅ Vendor: libraries are downloaded once and shared by all projects.

### Other ideas for later versions

- 💭 Island hydration with a choice of moment: `load`, `idle`, `visible`, `interaction`.
- 💭 A `prompt/` folder: the whole repository in at most 9 Markdown files, so any AI can learn the project quickly.
- 💭 A publish target in `ConfigTSXWEB.toml`: GitHub Pages and other free places, plus a home wifi mode.

## How to go about it

To replace Deno and Ende, we first have to know exactly **what we take from them**. Every such thing must be in our WASM or stop being needed.

1. [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende): a full list, made from the code
2. [What WASM must contain](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain): conclusions from that list

## Where things stand

| Thing | State |
| --- | --- |
| Deno | works; 🌐️TSX-WEB is developed and checked here |
| Ende | the code is written for it, but has not been run in it yet |
| loader without Node | works, uses TypeScript 7 |
| our own loader | does not exist yet |
| our own runtime | does not exist yet |
| PWA (plan 🟩) | does not exist yet |
