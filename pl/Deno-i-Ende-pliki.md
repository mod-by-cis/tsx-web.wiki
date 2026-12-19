**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-files)

Co 🌐️TSX-WEB robi z plikami na dysku. Część spisu [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende), tam są też objaśnienia kolumn.

## Czytanie

| Funkcja | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| `readTextFile` ([Deno](https://docs.deno.com/api/deno/~/Deno.readTextFile), [Ende](https://docs.ende.sh/api/ende/~/Ende.readTextFile)) | ustawienia, `deno.json`, kod ożywianych komponentów, CSS | **strona** | `open-at` i `read-via-stream` |
| `readDir` ([Deno](https://docs.deno.com/api/deno/~/Deno.readDir), [Ende](https://docs.ende.sh/api/ende/~/Ende.readDir)) | szukanie stron, ram `_layout.tsx` i plików CSS | **strona** | `read-directory` |
| `stat` ([Deno](https://docs.deno.com/api/deno/~/Deno.stat), [Ende](https://docs.ende.sh/api/ende/~/Ende.stat)) | czy plik istnieje i czy to plik, czy folder | **strona** | `stat-at` |
| `open` ([Deno](https://docs.deno.com/api/deno/~/Deno.open), [Ende](https://docs.ende.sh/api/ende/~/Ende.open)) | wysyłanie obrazów i czcionek po kawałku | **strona** | `open-at` i `read-via-stream` |

`Deno.open` daje strumień, więc duży plik nie musi w całości zmieścić się w pamięci.

## Zapisywanie

| Funkcja | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| `writeTextFile` ([Deno](https://docs.deno.com/api/deno/~/Deno.writeTextFile), [Ende](https://docs.ende.sh/api/ende/~/Ende.writeTextFile)) | strony w `dist/`, pliki nowego projektu | eksport, init, tsc | `open-at` i `write-via-stream` |
| `mkdir` ([Deno](https://docs.deno.com/api/deno/~/Deno.mkdir), [Ende](https://docs.ende.sh/api/ende/~/Ende.mkdir)) | tworzenie folderów | eksport, init, tsc | `create-directory-at`, poziom po poziomie |
| `copyFile` ([Deno](https://docs.deno.com/api/deno/~/Deno.copyFile), [Ende](https://docs.ende.sh/api/ende/~/Ende.copyFile)) | `web/assets/` do `dist/` | eksport | nie ma; odczyt i zapis |
| `remove` ([Deno](https://docs.deno.com/api/deno/~/Deno.remove), [Ende](https://docs.ende.sh/api/ende/~/Ende.remove)) | stary `dist/`, folder tymczasowy | eksport, tsc | `unlink-file-at` i `remove-directory-at`, plik po pliku |
| `makeTempDir` ([Deno](https://docs.deno.com/api/deno/~/Deno.makeTempDir), [Ende](https://docs.ende.sh/api/ende/~/Ende.makeTempDir)) | folder tymczasowy na pliki dla TypeScriptu 7 | tsc | nie ma; zniknie z własnym loaderem |

`init` zapisuje pliki z opcją `createNew`: gdy plik już jest, zapis się nie udaje. To pilnuje, żeby niczego nie nadpisać. W WASI odpowiada temu otwarcie z flagami `create` i `exclusive`.

## Spis działających serwerów

| Funkcja | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| `openSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.openSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.openSync)) | plik blokady serwera | spis | `open-at` |
| [`lockSync`, `tryLockSync`](https://docs.deno.com/api/deno/~/Deno.FsFile) | blokada, po której widać, że serwer żyje | spis | **nie ma** |
| `mkdirSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.mkdirSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.mkdirSync)), `writeTextFileSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.writeTextFileSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.writeTextFileSync)) | zapis opisu serwera | spis | jak wyżej |
| `readDirSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.readDirSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.readDirSync)), `readTextFileSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.readTextFileSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.readTextFileSync)), `removeSync` ([Deno](https://docs.deno.com/api/deno/~/Deno.removeSync), [Ende](https://docs.ende.sh/api/ende/~/Ende.removeSync)) | odczyt i sprzątanie opisów | spis | jak wyżej |

Blokad plików w WASI nie ma. Własne środowisko musi poznać żywe serwery inaczej albo dać blokadę samo, poza standardem.

## Błędy

Silnik rozpoznaje błędy po rodzaju, przez [`Deno.errors`](https://docs.deno.com/api/deno/~/Deno.errors):

| Błąd | Co znaczy | W WASI |
| --- | --- | --- |
| `NotFound` | pliku nie ma | `no-entry` |
| `AlreadyExists` | plik już jest | `exist` |

`NotFound` jest potrzebny do pokazania strony: brak `ConfigTSXWEB.toml` albo pliku CSS to nie awaria, tylko zwykła sytuacja.

## Granica dostępu

Program w WASI widzi tylko te foldery, które dostał przy uruchomieniu. Dla 🌐️TSX-WEB to folder projektu, a dla spisu serwerów także folder w katalogu użytkownika.

## Czytaj dalej

- [Pliki w WASI: `types.wit`](https://github.com/WebAssembly/WASI/blob/main/proposals/filesystem/wit/types.wit)
- [Następna część: program i system](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-program-i-system)
