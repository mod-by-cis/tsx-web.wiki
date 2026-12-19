[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Publikacja-w-JSR) · **English**

How to release a new version of 🌐️TSX-WEB on [JSR](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR). This page is for the maintainer of the package.

## Step by step

1. Change `version` in `deno.json`, e.g. to `0.1.2`.
2. Check the package: `deno publish --dry-run`.
3. Make a commit on the `main` branch and push it.
4. Add a tag named like the version and push it: `git tag -a 0.1.2 -m "TSX-WEB 0.1.2"`, then `git push origin 0.1.2`.

GitHub Actions does the rest (`.github/workflows/publish.yml`). It checks that the tag is on `main` and matches `version`, runs `deno fmt --check` and `deno lint`, and then `deno publish`. Publishing from GitHub Actions gives the package proof of origin (*provenance*) and an entry in a public transparency log. You can watch it in the repository's **Actions** tab.

The GitHub release (the notes) is made separately, e.g. `gh release create 0.1.2 --notes-file …`.

**A released version cannot be changed or replaced.** A mistake is corrected with the next version. A bad version can be *yanked*: new projects will not pick it, and old ones keep working.

## What goes into the package

Everything in the folder except what `.gitignore` and the `publish.exclude` field in `deno.json` leave out. An exclamation mark reverses an exclusion: `"!types/"` means "do send `types/` after all". This is needed because `deno.json` excludes `types/` from checking, while `init` copies those files to projects.

`deno publish --dry-run` prints the full list of files.

## The version number

Three numbers according to [SemVer](https://semver.org/): `1.4.2`.

| Change | What grows |
| --- | --- |
| the user's old code stops working | the first number |
| something new, the old still works | the second |
| a fix | the third |

While the first number is `0`, the rule is stricter: the second number already means a breaking change. That is why `^0.1.0` in a project takes `0.1.5` but not `0.2.0`.

Trial versions have an ending, e.g. `0.2.0-rc.1`. An ordinary range does not pick them: `^0.2.0` does not take `0.2.0-rc.1`. `init` writes into the project a range with the version of the package that was run, e.g. `^0.1.0`.

## What JSR insists on

- The package does not import from `https://`. That is why the project supplies Preact: [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file).
- Exported functions have their types written out. Without them JSR warns about [slow types](https://jsr.io/docs/about-slow-types).
- Descriptions from `/** … */` comments become the documentation on the package page.

JSR also gives the package a [score](https://jsr.io/docs/scoring), among other things for descriptions and compatibility with runtimes.

## Runtimes

Two runtimes are marked in the package settings on JSR:

| Runtime | Compatible | Why |
| --- | --- | --- |
| 🦕 Deno | ✅ | the server and the commands (`mod.ts`) use the Deno API |
| 🌐 browsers | ✅ | `page/*`, `pipes/tec`, `routes/bindtitle` and `elements/*` do not touch the Deno API; the engine sends them to the browser in hydrated components |
| Node.js, Bun, Cloudflare Workers | ❌ | the server needs the Deno API |

`pipes/tex` and `routes/guidebar` work only on the server: [What you can import](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import). Ende is not on JSR's list, so it cannot be marked there.

## Read on

- [Publishing packages: JSR documentation](https://jsr.io/docs/publishing-packages)
- [`deno publish`](https://docs.deno.com/runtime/reference/cli/publish/)
- [Troubleshooting](https://jsr.io/docs/troubleshooting)
