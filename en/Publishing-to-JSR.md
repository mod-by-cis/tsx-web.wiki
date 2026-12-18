[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Publikacja-w-JSR) · **English**

How to release a new version of TSX-WEB on [JSR](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR). This page is for the maintainer of the package.

## Step by step

1. The first time, create the package `tsx-web` in the scope `@cis` at <https://jsr.io/new>.
2. Change `version` in `deno.json`.
3. Check the package: `deno publish --dry-run`.
4. Make a commit. `deno publish` will not send files that are not saved in Git.
5. Send it: `deno publish`. The browser opens and asks you to confirm.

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

Trial versions have an ending, e.g. `0.1.0-rc.1`. An ordinary range does not pick them: `^0.1.0` does not take `0.1.0-rc.1`. That is why `init` writes a range with the ending, e.g. `^0.1.0-rc.1`, and the `init` command in the documentation gives the version outright: `jsr:@cis/tsx-web@0.1.0-rc.1`.

## What JSR insists on

- The package does not import from `https://`. That is why the project supplies Preact: [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file).
- Exported functions have their types written out. Without them JSR warns about [slow types](https://jsr.io/docs/about-slow-types).
- Descriptions from `/** … */` comments become the documentation on the package page.

JSR also gives the package a [score](https://jsr.io/docs/scoring), among other things for descriptions and compatibility with runtimes.

## Read on

- [Publishing packages: JSR documentation](https://jsr.io/docs/publishing-packages)
- [`deno publish`](https://docs.deno.com/runtime/reference/cli/publish/)
- [Troubleshooting](https://jsr.io/docs/troubleshooting)
