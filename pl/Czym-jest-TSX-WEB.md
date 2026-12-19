[![JSDelivr](https://img.shields.io/badge/jsDelivr-CDN-E84D3D?logo=jsdelivr&logoColor=white)](https://cdn.jsdelivr.net/gh/mod-by-cis/tsx-web/)
[![JSR](https://img.shields.io/jsr/v/@cis/tsx-web?label=JSR&logo=jsr&logoColor=F7DF1E&color=083344)](https://jsr.io/@cis/tsx-web)
[![esm.sh JSR](https://img.shields.io/badge/esm.sh-JSR-083344)](https://esm.sh/jsr/@cis/tsx-web)
[![GitHub Release](https://img.shields.io/github/v/release/mod-by-cis/tsx-web?label=Release&logo=github&logoColor=white&color=2EA043)](https://github.com/mod-by-cis/tsx-web/releases/latest)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white)](https://github.com/mod-by-cis/tsx-web)
[![esm.sh GitHub](https://img.shields.io/badge/esm.sh-GitHub-181717)](https://esm.sh/gh/mod-by-cis/tsx-web)

**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX-WEB)

**TSX-WEB to framework do tworzenia stron internetowych w HTML, CSS, TypeScript i Preact, bez etapu budowania.**

Piszesz, zapisujesz plik i od razu widzisz stronę w przeglądarce.

## Dla kogo

1. Chcesz coś przedstawić: projekt, dokumentację, pomysł, narzędzie.
2. Wybierasz do tego HTML, CSS, TypeScript i Preact.
3. Nie chcesz ustawiać programów budujących. Strona ma działać od razu po wyjęciu z pudełka, więc wybierasz TSX-WEB.
4. Na końcu wybierasz, [w czym go uruchomisz](#w-czym-to-uruchomić).

## Jak to działa

- **Folder to adres.** Plik `web/routes/kontakt/index.tsx` jest stroną `/kontakt`.
- **Bez budowania.** TSX-WEB sam zamienia TypeScript i TSX na to, co rozumie przeglądarka.
- **Zmiana od razu widoczna.** W trybie testów strona przeładowuje się po zapisaniu pliku.
- **Framework jest w paczce.** W projekcie masz tylko swoją stronę, ustawienia i krótki plik startowy.

Gotową stronę można też zapisać jako zwykłe pliki, na przykład na GitHub Pages.

## W czym to uruchomić

| Środowisko | Stan |
| --- | --- |
| Deno | działa już teraz |
| Ende | w przygotowaniu |
| własne środowisko TSX-WEB (WebAssembly) | cel projektu, docelowo domyślne |

## Skąd nazwa

Piszesz w plikach **TSX**, a **web** to zarazem strona internetowa i **Web**Assembly.
