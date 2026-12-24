**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB)

`ConfigTSXWEB.toml` to plik z ustawieniami strony. Leży w głównym folderze projektu, obok `start.ts`. Każdy klucz jest opcjonalny.

```toml
#:schema ./types/ConfigTSXWEB.schema.json
lang = "pl"
title = "Moja strona"
browser-imports = [ "preact", "preact/" ]
loader = "loader without node"
GuideBarAxis = "Row"
StickyHeadings = true
```

Format pliku to [TOML](https://toml.io/pl/). Znak `#` zaczyna komentarz. Pierwszy wiersz wskazuje schemat z `types/`. Edytor z rozszerzeniem Even Better TOML podpowiada wtedy klucze, pokazuje ich opisy i sprawdza wartości.

## Wszystkie klucze

| Klucz | Wartość | Domyślnie |
| --- | --- | --- |
| `lang` | napis | `"pl"` |
| `title` | napis | `"tsx-web"` |
| `browser-imports` | lista napisów | `[ "preact", "preact/" ]` |
| `loader` | jedna z dwóch nazw | `"loader without node"` |
| `CssDisabledNormalize` | `true` albo `false` | `false` |
| `CssDisabledHardReset` | `true` albo `false` | `false` |
| `GuideBarAxis` | `"Row"` albo `"Col"` | `"Row"` |
| `GuideBarColPinned` | `true` albo `false` | `false` |
| `StickyHeadings` | `true` albo `false` | `true` |
| `[dev]` `warn-only` | lista nazw sprawdzeń | `[]` |
| `[dev]` `loader` | jedna z dwóch nazw | brak |

Bez pliku obowiązują wszystkie wartości domyślne. `init` wpisuje do pliku wszystkie klucze z komentarzami. **Literówka w nazwie klucza zatrzymuje serwer** i pokazuje listę dozwolonych nazw. Dzięki temu błędne ustawienie nie zostanie po cichu pominięte.

## `lang`

Trafia do `<html lang="…">`. Korzystają z niego czytniki ekranu, wyszukiwarki, tłumacze i przeglądarka, na przykład przy dzieleniu wyrazów. Kody: [atrybut `lang` w MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang).

## `title`

Tytuł na karcie przeglądarki dla każdej strony, która nie ma własnego. Własny tytuł podajesz w pliku strony:

```tsx
export const title = "Kontakt";
```

## `browser-imports`

Biblioteki, których mogą używać [ożywiane komponenty](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration), czyli kod działający w przeglądarce. Każda nazwa z listy musi być w `imports` w `deno.jsonc` i wskazywać adres `https://`. Przeglądarka nie rozumie adresów `jsr:` ani `npm:`.

`init` wpisuje sam biblioteki z zestawu tsx-web, które działają w przeglądarce: Preact, [sygnały](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały) i three.js, każdą także pod drugą nazwą z przedrostkiem `@cis/tsx-web/remap/`. W `deno.jsonc`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core",
"@preact/signals/utils": "https://esm.sh/@preact/signals@2.12.0/utils?external=preact,@preact/signals-core,@preact/signals",
"@preact/signals-core": "https://esm.sh/@preact/signals-core@1.15.0",
"three": "https://esm.sh/three@0.188.0",
"three/": "https://esm.sh/three@0.188.0/"
```

W `ConfigTSXWEB.toml`:

```toml
browser-imports = [ "preact", "preact/", "@preact/signals", "@preact/signals/utils", "@preact/signals-core", "three", "three/" ]
```

Dopisek `?external=` sprawia, że sygnały użyją tego samego Preacta co strona: [Czym jest esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh).

`highlight.js/` nie musisz dopisywać. 🌐️TSX-WEB dodaje go sam, gdy ożywiany komponent używa Tec.

## `loader`

Przeglądarka nie zna TypeScriptu ani TSX. Loader zamienia je w locie na JavaScript.

| Nazwa | Zalety | Wymaga |
| --- | --- | --- |
| `"loader without node"` | ani jednego modułu `node:`; działa w Deno i w Ende | TypeScriptu 7.1 lub nowszego |
| `"@deno/loader with node:fs"` | nie potrzebuje TypeScriptu 7 | modułów `node:` wbudowanych w Deno; nie działa w Ende |

Domyślny jest loader bez Node. Szuka TypeScriptu 7 kolejno:

1. w zmiennej `TSGO`: pełna ścieżka do `tsc` albo `tsgo`
2. w katalogu `ts7`
3. w [rozszerzeniu VS Code](https://github.com/mod-by-cis/tsx-web/wiki/Edytor-VS-Code), w najnowszej zainstalowanej wersji
4. jako `tsc` albo `tsgo` w `PATH`

Ustawienie `TSGO` na stałe w Windows:

```powershell
[Environment]::SetEnvironmentVariable( "TSGO", "C:\sciezka\tsc.exe", "User" )
```

Docelowo oba zastąpi własny loader w WebAssembly: [Cel 1: własny loader](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader).

## CSS: reset

Najsłabsza warstwa CSS, `reset`, ma dwa pliki z silnika. Każdy wyłączasz osobno:

| Klucz | `true` wyłącza |
| --- | --- |
| `CssDisabledNormalize` | `normalize.css`: ujednolicenie różnic między przeglądarkami |
| `CssDisabledHardReset` | `reset.css`: pełne zerowanie stylów przeglądarki |

Kolejność warstw: [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu#kto-wygrywa-w-css).

## `GuideBarAxis` i `GuideBarColPinned`

Układ nawigacji:

- `"Row"`: belki u góry strony
- `"Col"`: kolumna z lewej, otwierana przyciskiem w prawym górnym rogu, obok przełącznika motywu

Przy `"Col"` ustawienie `GuideBarColPinned = true` przypina kolumnę na starcie: stoi wtedy stale obok treści. Pinezka w kolumnie przełącza to w przeglądarce i zapamiętuje wybór. Zobacz [Nawigacja](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide#pasek-albo-kolumna).

## `StickyHeadings`

Przy `true` nagłówki [`Section`](https://github.com/mod-by-cis/tsx-web/wiki/Sekcja-Section) zostają u góry przy przewijaniu, dopóki trwa ich sekcja. Pojedynczą sekcję wyłącza atrybut `stickyDisabled`.

## `[dev]`

Sekcja działa tylko w `deno task dev`. Musi stać na końcu pliku, po zwykłych kluczach.

### `warn-only`

Zamienia wybrane błędy na ostrzeżenia, żeby nie przerywały pisania strony:

```toml
[dev]
warn-only = [ "guide", "state-scope" ]
```

| Wartość | Błąd | Co się dzieje zamiast |
| --- | --- | --- |
| `"guide"` | zła pozycja albo numer w `guide`, ta sama pozycja w dwóch stronach | strony nie ma w nawigacji |
| `"state-scope"` | `_state.ts` spoza gałęzi strony | strona go używa |
| `"libraries"` | inny adres biblioteki niż w spisie tsx-web | zostaje ostrzeżenie |

Każde takie ostrzeżenie trafia do terminala i na żółty pasek na górze każdej strony. `start`, `ghpages` i `doctor` dalej zatrzymują się na tych błędach. Błędów, przy których strony nie da się narysować, wyłączyć się nie da.

### `loader`

Tymczasowy loader tylko dla `dev`, do testów:

```toml
[dev]
loader = "@deno/loader with node:fs"
```

`@deno/loader` używa modułów `node:` wbudowanych w Deno i nie działa w Ende.

## Czytaj dalej

- [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia)
- [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować)
