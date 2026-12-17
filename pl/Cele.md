**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Goals)

TSX-WEB ma dwa cele. Pierwszy jest główny, drugi z niego wyrasta.

## 1. Własny loader

Napisany w [Rust](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Rust), skompilowany do [WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WebAssembly). Ma sam zamieniać TypeScript i TSX na JavaScript dla przeglądarki. Bez Node, bez npm, bez osobnych programów do zainstalowania.

Szczegóły: [Cel 1: własny loader](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader).

## 2. Niezależność od środowiska

Ten sam projekt ma działać w Deno, w Ende i we **własnym środowisku TSX-WEB**, które docelowo będzie domyślne.

Szczegóły: [Cel 2: niezależność od środowiska](https://github.com/mod-by-cis/tsx-web/wiki/Cel-2-niezależność-od-środowiska).

## Jak się do tego zabrać

Żeby zastąpić Deno i Ende, trzeba najpierw dokładnie wiedzieć, **co z nich bierzemy**. Każda taka rzecz musi się znaleźć w naszym WASM albo przestać być potrzebna.

1. [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende): pełny spis, zrobiony z kodu
2. [Co musi zawierać WASM](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM): wnioski z tego spisu

## Stan na dziś

| Rzecz | Stan |
| --- | --- |
| Deno | działa, tu TSX-WEB powstaje i jest sprawdzany |
| Ende | kod jest pod nie pisany, ale jeszcze nie był w nim uruchomiony |
| loader bez Node | działa, używa TypeScriptu 7 |
| własny loader | jeszcze go nie ma |
| własne środowisko | jeszcze go nie ma |
