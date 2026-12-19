**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Ende)

Ende to odmiana (fork) Deno, z której **usunięto Node i npm**. Zostaje sposób pracy z Deno: TypeScript uruchamiany wprost, JSR i standardy z przeglądarki.

## Czym się różni od Deno

| | Deno | Ende |
| --- | --- | --- |
| moduły `node:` | są | nie ma |
| paczki `npm:` i `package.json` | są | nie ma |
| folder `node_modules` | może powstać | nie powstaje |
| paczki `jsr:` i adresy `https://` | są | są |
| plik ustawień | `deno.json` | `ende.json` albo `deno.json` |

## Co działa bez zmian

- Kod z `Deno.…`. Nazwa `Deno` zostaje w Ende na stałe i znaczy to samo co `Ende`.
- Plik `deno.json`, jeśli obok nie ma `ende.json`.
- Zmienne `DENO_…`, z ostrzeżeniem, że nowa nazwa to `ENDE_…`.

Całość: [Coming from Deno](https://docs.ende.sh/runtime/getting_started/coming_from_deno/).

## W 🌐️TSX-WEB

**Stan: w przygotowaniu.** Kod jest pisany także pod Ende, ale 🌐️TSX-WEB nie był w nim jeszcze uruchomiony. Wiadomo już, co będzie potrzebne:

1. W `ConfigTSXWEB.toml`: `loader = "loader without node"`. Drugi loader używa modułów `node:`, których Ende nie ma.
2. Biblioteki z [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh), a nie z `npm:`. Tak już jest w każdym projekcie z `init`.
3. Polecenia zaczynają się od `ende`: `ende serve -A start.ts`.

Ende jest bliżej naszego celu niż Deno. Skoro 🌐️TSX-WEB zadziała bez Node i npm tutaj, zadziała też we [własnym środowisku](https://github.com/mod-by-cis/tsx-web/wiki/Cel-2-niezależność-od-środowiska).

## Instalacja

Windows:

```powershell
irm https://ende.sh/install.ps1 | iex
```

Linux i Mac:

```sh
curl -fsSL https://ende.sh/install.sh | sh
```

Ende i Deno mogą być zainstalowane obok siebie.

## Czytaj dalej

- [Strona Ende](https://ende.sh/) i [dokumentacja](https://docs.ende.sh/)
- [Spis funkcji `Ende.…`](https://docs.ende.sh/api/ende/)
- [Kod i wydania](https://github.com/theende/ende)
