
[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX-WEB) · **English**

![@cis/tsx-web](../assets/social-preview-en.png)
![@cis/tsx-web](assets/social-preview-en.png)
[[../assets/social-preview-en.png]]
[[/assets/social-preview-en.png]]
[[assets/social-preview-en.png]]

**🌐️TSX-WEB is a framework for making websites in HTML, CSS, TypeScript and Preact, with no build step.**

Write, save the file, and see the page in your browser straight away.

## Who it is for

1. You want to present something: a project, documentation, an idea, a tool.
2. You choose HTML, CSS, TypeScript and Preact to do it.
3. You do not want to set up build tools. The site should work straight out of the box, so you choose 🌐️TSX-WEB.
4. Last of all, you choose [what to run it on](#what-to-run-it-on).

## How it works

- **A folder is an address.** The file `web/routes/contact/index.tsx` is the page `/contact`.
- **No build step.** 🌐️TSX-WEB itself turns TypeScript and TSX into what the browser understands.
- **Changes show at once.** In testing mode the page reloads when you save a file.
- **The framework lives in the package.** Your project holds only your site, its settings and a short start file.

You can also save the finished site as plain files, for example for GitHub Pages.

## What to run it on

| Environment | Status |
| --- | --- |
| Deno | works today |
| Ende | in preparation |
| 🌐️TSX-WEB's own environment (WebAssembly) | the goal of the project, the future default |

## Where the name comes from

You write **TSX** files, and **web** stands for both the website and **Web**Assembly.
