[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-pliki) · **English**

What 🌐️TSX-WEB does with files on disk. Part of the list [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende), where the columns are explained.

## Reading

| Function | What for | When | In WASI |
| --- | --- | --- | --- |
| `readTextFile` ([Deno](https://docs.deno.com/api/deno/~/Deno.readTextFile), [Ende](https://docs.ende.sh/api/ende/~/Ende.readTextFile)) | settings, `deno.json`, code of hydrated components, CSS | **site** | `open-at` and `read-via-stream` |
| `readDir` ([Deno](https://docs.deno.com/api/deno/~/Deno.readDir), [Ende](https://docs.ende.sh/api/ende/~/Ende.readDir)) | looking for pages, `_layout.tsx` frames and CSS files | **site** | `read-directory` |
| `stat` ([Deno](https://docs.deno.com/api/deno/~/Deno.stat), [Ende](https://docs.ende.sh/api/ende/~/Ende.stat)) | whether a file exists, and whether it is a file or a folder | **site** | `stat-at` |
| `open` ([Deno](https://docs.deno.com/api/deno/~/Deno.open), [Ende](https://docs.ende.sh/api/ende/~/Ende.open)) | sending images and fonts piece by piece | **site** | `open-at` and `read-via-stream` |

`Deno.open` gives a stream, so a large file does not have to fit in memory as a whole.

## Writing

| Function | What for | When | In WASI |
| --- | --- | --- | --- |
| `writeTextFile` ([Deno](https://docs.deno.com/api/deno/~/Deno.writeTextFile), [Ende](https://docs.ende.sh/api/ende/~/Ende.writeTextFile)) | pages in `dist/`, files of a new project | export, init, tsc | `open-at` and `write-via-stream` |
| `mkdir` ([Deno](https://docs.deno.com/api/deno/~/Deno.mkdir), [Ende](https://docs.ende.sh/api/ende/~/Ende.mkdir)) | creating folders | export, init, tsc | `create-directory-at`, level by level |
| `copyFile` ([Deno](https://docs.deno.com/api/deno/~/Deno.copyFile), [Ende](https://docs.ende.sh/api/ende/~/Ende.copyFile)) | `web/assets/` to `dist/` | export | none; read and write |
| `remove` ([Deno](https://docs.deno.com/api/deno/~/Deno.remove), [Ende](https://docs.ende.sh/api/ende/~/Ende.remove)) | the old `dist/`, the temporary folder | export, tsc | `unlink-file-at` and `remove-directory-at`, file by file |
| `makeTempDir` ([Deno](https://docs.deno.com/api/deno/~/Deno.makeTempDir), [Ende](https://docs.ende.sh/api/ende/~/Ende.makeTempDir)) | a temporary folder with files for TypeScript 7 | tsc | none; will disappear with our own loader |

`init` writes files with the `createNew` option: when the file already exists, writing fails. This makes sure nothing is overwritten. In WASI the counterpart is opening with the flags `create` and `exclusive`.

## The register of running servers

| Function | What for | When | In WASI |
| --- | --- | --- | --- |
| `openSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.openSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.openSync)) | the lock file of a server | register | `open-at` |
| [`lockSync`, `tryLockSync`](https://docs.deno.com/api/deno/~/Deno.FsFile) | a lock that shows the server is alive | register | **none** |
| `mkdirSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.mkdirSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.mkdirSync)), `writeTextFileSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.writeTextFileSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.writeTextFileSync)) | writing the description of a server | register | as above |
| `readDirSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.readDirSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.readDirSync)), `readTextFileSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.readTextFileSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.readTextFileSync)), `removeSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.removeSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.removeSync)) | reading and tidying the descriptions | register | as above |

WASI has no file locks. Our own runtime must recognise live servers in another way, or provide a lock itself, outside the standard.

## Errors

The engine recognises errors by kind, through [`Deno.errors`](https://docs.deno.com/api/deno/~/Deno.errors):

| Error | Meaning | In WASI |
| --- | --- | --- |
| `NotFound` | there is no such file | `no-entry` |
| `AlreadyExists` | the file is already there | `exist` |

`NotFound` is needed to show a page: a missing `ConfigTSXWEB.toml` or CSS file is not a failure but an ordinary situation.

## The limit of access

A program in WASI sees only the folders it was given at the start. For 🌐️TSX-WEB that is the project folder, and for the register of servers also a folder in the user's directory.

## Read on

- [Files in WASI: `types.wit`](https://github.com/WebAssembly/WASI/blob/main/proposals/filesystem/wit/types.wit)
- [The next part: program and system](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-program-and-system)
