[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-githubusercontent) · **English**

`githubusercontent.com` covers the addresses at which GitHub gives **just the files**, without a page around them. Thanks to this you can import a single file from someone's repository.

| Address | What it gives |
| --- | --- |
| `raw.githubusercontent.com` | a file from a repository |
| `gist.githubusercontent.com` | a file from a [Gist](https://gist.github.com/), a single note with code |

## How to make such an address

On the page of a file on GitHub, click **Raw**. The structure:

```
https://raw.githubusercontent.com/owner/repository/version/path/file.ts
```

Using it in `deno.json`:

```json
"imports": {
	"colours": "https://raw.githubusercontent.com/john/colours/v1.2.0/colours.ts"
}
```

## The version matters

| In place of the version | What you get |
| --- | --- |
| `main` | today's file; tomorrow it may be different |
| `v1.2.0` (a tag) | usually fixed, but the author can move a tag |
| `a1b2c3d…` (a full commit number) | always exactly the same file |

For a site that is to work for a long time, a commit number is best.

## It does not work in the browser

GitHub sends these files as plain text, and the browser will not run a module that is not marked as JavaScript. Such an address is therefore only good for the **server**, in Deno.

In a hydrated component, use esm.sh. It will fetch the same file from GitHub and turn TypeScript into JavaScript:

```
https://esm.sh/gh/john/colours@v1.2.0/colours.ts
```

More: [What is esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh).

## When to use it

When you need one small file that its author has not released on JSR. For larger things a package is more convenient: it has versions, a description and types.

You are running someone else's code with access to your files, so read it first.

## Read on

- [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from)
- [Permanent links to files, GitHub documentation](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)
- [Which addresses Deno imports from without asking](https://docs.deno.com/runtime/reference/permissions/)
