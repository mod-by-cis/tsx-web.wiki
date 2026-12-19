**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Deno)

Deno to program, który uruchamia TypeScript i JavaScript **poza przeglądarką**. W 🌐️TSX-WEB jest środowiskiem: czyta pliki, otwiera port i wykonuje kod stron.

```sh
deno run plik.ts
deno serve start.ts
```

## Co ma w sobie

| Polecenie | Co robi |
| --- | --- |
| `deno run` | uruchamia plik |
| `deno serve` | uruchamia serwer |
| `deno task` | uruchamia polecenie zapisane w `deno.json` |
| `deno fmt` | formatuje kod |
| `deno lint` | szuka typowych błędów |
| `deno check` | sprawdza typy |
| `deno publish` | wysyła paczkę do JSR |

Wszystko jest w jednym pliku programu. Osobnych narzędzi nie instalujesz.

## W 🌐️TSX-WEB

Deno działa już teraz i w nim 🌐️TSX-WEB powstaje. Polecenia z projektu: [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia). Pełny spis funkcji, których używamy: [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende).

## Uprawnienia

Program w Deno domyślnie **nie może nic**: ani czytać plików, ani łączyć się z siecią. Zgodę daje się przy uruchomieniu:

| Zapis | Na co zgoda |
| --- | --- |
| `--allow-read` | czytanie plików |
| `--allow-net` | sieć |
| `--allow-env` | zmienne środowiskowe |
| `-A` | wszystko |

🌐️TSX-WEB używa dziś `-A`, bo silnik czyta projekt, otwiera port i pobiera biblioteki. Szerzej: [uprawnienia w Deno](https://docs.deno.com/runtime/fundamentals/security/).

## Deno a Node

Deno ma w sobie zamienniki modułów Node (`node:fs` i podobne), żeby działały paczki z npm. 🌐️TSX-WEB unika ich celowo. Jedyne miejsce, gdzie się pojawiają, to loader `"@deno/loader with node:fs"`. Jak z niego zrezygnować: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader).

## Instalacja

Windows:

```powershell
irm https://deno.land/install.ps1 | iex
```

Linux i Mac:

```sh
curl -fsSL https://deno.land/install.sh | sh
```

Aktualizacja: `deno upgrade`. Wersja: `deno --version`.

## Czytaj dalej

- [Strona Deno](https://deno.com/) i [dokumentacja](https://docs.deno.com/)
- [Plik `deno.json`](https://docs.deno.com/runtime/fundamentals/configuration/)
- [Spis funkcji `Deno.…`](https://docs.deno.com/api/deno/)
- [Kod Deno](https://github.com/denoland/deno), napisany w Rust
