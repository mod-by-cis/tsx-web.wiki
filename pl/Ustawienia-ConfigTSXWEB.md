**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB)

`ConfigTSXWEB.toml` to plik z ustawieniami strony. Leży w głównym folderze projektu, obok `start.ts`. Ma cztery klucze, a każdy jest opcjonalny.

```toml
lang = "pl"
title = "Moja strona"
browser-imports = [ "preact", "preact/" ]
loader = "loader without node"
```

Format pliku to [TOML](https://toml.io/pl/). Znak `#` zaczyna komentarz.

## Wszystkie klucze

| Klucz | Wartość | Domyślnie |
| --- | --- | --- |
| `lang` | napis | `"pl"` |
| `title` | napis | `"tsx-web"` |
| `browser-imports` | lista napisów | `[ "preact", "preact/" ]` |
| `loader` | jedna z dwóch nazw | `"@deno/loader with node:fs"` |

Bez pliku obowiązują wszystkie wartości domyślne. **Literówka w nazwie klucza zatrzymuje serwer** i pokazuje listę dozwolonych nazw. Dzięki temu błędne ustawienie nie zostanie po cichu pominięte.

## `lang`

Trafia do `<html lang="…">`. Korzystają z niego czytniki ekranu, wyszukiwarki, tłumacze i przeglądarka, na przykład przy dzieleniu wyrazów. Kody: [atrybut `lang` w MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang).

## `title`

Tytuł na karcie przeglądarki dla każdej strony, która nie ma własnego. Własny tytuł podajesz w pliku strony:

```tsx
export const title = "Kontakt";
```

## `browser-imports`

Biblioteki, których mogą używać [ożywiane komponenty](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration), czyli kod działający w przeglądarce. Każda nazwa z listy musi być w `imports` w `deno.json` i wskazywać adres `https://`. Przeglądarka nie rozumie adresów `jsr:` ani `npm:`.

Przykład: [sygnały](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały) w ożywianych komponentach.

`init` wpisuje je sam. W `deno.json`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core",
"@preact/signals/utils": "https://esm.sh/@preact/signals@2.12.0/utils?external=preact,@preact/signals-core,@preact/signals",
"@preact/signals-core": "https://esm.sh/@preact/signals-core@1.15.0"
```

W `ConfigTSXWEB.toml`:

```toml
browser-imports = [ "preact", "preact/", "@preact/signals", "@preact/signals/utils", "@preact/signals-core" ]
```

Dopisek `?external=` sprawia, że sygnały użyją tego samego Preacta co strona: [Czym jest esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh).

`highlight.js/` nie musisz dopisywać. TSX-WEB dodaje go sam, gdy ożywiany komponent używa Tec.

## `loader`

Przeglądarka nie zna TypeScriptu ani TSX. Loader zamienia je w locie na JavaScript. Do wyboru są dwa:

| Nazwa | Zalety | Wymaga |
| --- | --- | --- |
| `"@deno/loader with node:fs"` | działa od razu | modułów `node:` wbudowanych w Deno |
| `"loader without node"` | ani jednego modułu `node:` | TypeScriptu 7 |

Loader bez Node szuka TypeScriptu 7 kolejno:

1. w zmiennej `TSGO`: pełna ścieżka do `tsc` albo `tsgo`
2. w [rozszerzeniu VS Code](https://github.com/mod-by-cis/tsx-web/wiki/Edytor-VS-Code), w najnowszej zainstalowanej wersji
3. jako `tsgo` w `PATH`

Ustawienie `TSGO` na stałe w Windows:

```powershell
[Environment]::SetEnvironmentVariable( "TSGO", "C:\sciezka\tsc.exe", "User" )
```

Docelowo oba zastąpi własny loader w WebAssembly: [Cel 1: własny loader](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader).

## Czytaj dalej

- [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia)
- [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować)
