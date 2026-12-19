**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Goals)

🌐️TSX-WEB ma dwa cele. Pierwszy jest główny, drugi z niego wyrasta.

## 1. Własny loader

Napisany w [Rust](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Rust), skompilowany do [WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WebAssembly). Ma sam zamieniać TypeScript i TSX na JavaScript dla przeglądarki. Bez Node, bez npm, bez osobnych programów do zainstalowania.

Szczegóły: [Cel 1: własny loader](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader).

## 2. Niezależność od środowiska

Ten sam projekt ma działać w Deno, w Ende i we **własnym środowisku 🌐️TSX-WEB**, które docelowo będzie domyślne.

Szczegóły: [Cel 2: niezależność od środowiska](https://github.com/mod-by-cis/tsx-web/wiki/Cel-2-niezależność-od-środowiska).

## Zasada wyboru

Każdą drogę oceniamy najpierw względem celu: **brak długu technologicznego i niezależność**. Dopiero potem względem szybkości. Szybkość to środek, nie cel.

Dlatego nie wbudowujemy własnego silnika JavaScript (np. V8 przez `deno_core`): to ten sam ciężar, od którego odchodzimy, porzucając Node i Deno.

## Dwa plany

**🟦 Plan pierwszy: serce (działa dziś).** Masz Deno i VS Code z TypeScriptem 7. Piszesz w TypeScript z Preactem, biblioteki bierzesz z JSR, esm.sh albo z dysku. Uruchamiasz `@cis/tsx-web` i masz stronę. Możesz ją wrzucić na GitHub Pages. Ten plan zostaje. Później: Ende zamiast Deno i inne miejsca publikacji.

**🟩 Plan drugi: 🌐️TSX-WEB jako PWA.** Strona `https://mod-by-cis.github.io/tsx-web`, którą instalujesz jako aplikację (PWA) na telefonie albo komputerze. Bez Deno, bez Ende, także bez internetu.

1. Piszesz kod w edytorze PWA.
2. Klikasz „START” i oglądasz wynik w osobnej karcie. Bez budowania i bez serwera.
3. Pakujesz projekt do jednego pliku i wysyłasz, np. na pendrive albo na dysk w chmurze.
4. Ktoś inny otwiera go u siebie: w tej samej PWA albo w planie 🟦.

## Roadmapa

Plan, nie obietnica wydania. Pełna wersja, z otwartymi pytaniami i źródłami: [`roadmap.md`](https://github.com/mod-by-cis/tsx-web/blob/main/roadmap.md).

Oznaczenia: ✅ ustalone, 💭 pomysł do omówienia.

### Loader: droga do WASM

1. 💭 Domyślny loader `"loader without node"`; `init` i `doctor` sprawdzają, czy jest TypeScript 7.
2. 💭 Loader dostaje **treść** pliku zamiast adresu. Wtedy WASM nie potrzebuje dostępu do dysku.
3. 💭 Próba kroku pośredniego: TypeScript 7.1 w WASM (`tsc.wasm`) albo tsrs (TypeScript przeniesiony do Rust).
4. ✅ Cel: własny loader w Rust → WASM ([Cel 1](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader)).

### Plan 🟩: PWA

- ✅ Edytor w egui + Rust → WASM.
- ✅ „START”: Service Worker zamiast serwera, loader w WASM tłumaczy TSX w pamięci, JavaScript stron wykonuje przeglądarka.
- 💭 Pliki: folder z dysku tam, gdzie przeglądarka na to pozwala; wszędzie indziej projekt w pamięci PWA z importem i eksportem `.zip`. PWA sama wybiera.
- ✅ Vendor: potrzebne biblioteki pobiera się raz i są wspólne dla wszystkich projektów.

### Inne pomysły na kolejne wersje

- 💭 Ożywianie wysp z wyborem chwili: `load`, `idle`, `visible`, `interaction`.
- 💭 Folder `prompt/`: całe repozytorium w najwyżej 9 plikach Markdown, żeby dowolne AI szybko poznało projekt.
- 💭 Miejsce publikacji w `ConfigTSXWEB.toml`: GitHub Pages i inne darmowe miejsca oraz tryb wifi w domu.

## Jak się do tego zabrać

Żeby zastąpić Deno i Ende, trzeba najpierw dokładnie wiedzieć, **co z nich bierzemy**. Każda taka rzecz musi się znaleźć w naszym WASM albo przestać być potrzebna.

1. [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende): pełny spis, zrobiony z kodu
2. [Co musi zawierać WASM](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM): wnioski z tego spisu

## Stan na dziś

| Rzecz | Stan |
| --- | --- |
| Deno | działa, tu 🌐️TSX-WEB powstaje i jest sprawdzany |
| Ende | kod jest pod nie pisany, ale jeszcze nie był w nim uruchomiony |
| loader bez Node | działa, używa TypeScriptu 7 |
| własny loader | jeszcze go nie ma |
| własne środowisko | jeszcze go nie ma |
| PWA (plan 🟩) | jeszcze jej nie ma |
