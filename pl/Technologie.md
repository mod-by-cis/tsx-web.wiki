**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Technologies)

Mapa technologii, z których składa się strona w 🌐️TSX-WEB. Każda ma osobną, krótką stronę: co to jest, po co i skąd wiedzieć więcej.

## Droga od pliku do ekranu

```
Ty piszesz            Zamienia to            Przeglądarka dostaje
──────────────        ─────────────────      ────────────────────
strona w TSX     →    Preact na serwerze →   HTML
*.hydration.tsx  →    loader             →   JavaScript
CSS              →    bez zamiany        →   CSS
Rust             →    kompilator Rust    →   WebAssembly
```

## Co działa w przeglądarce

Z tych czterech rzeczy składa się strona w przeglądarce:

| Technologia | Za co odpowiada |
| --- | --- |
| [HTML](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-HTML) | treść i jej budowa |
| [CSS](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-CSS) | wygląd |
| [JavaScript](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JavaScript) | zachowanie |
| [WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WebAssembly) | szybkie obliczenia, kod z innych języków |

## Czego używasz do pisania

| Technologia | Do czego |
| --- | --- |
| HTML i CSS | te same co wyżej, piszesz je wprost |
| [TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TypeScript) | JavaScript z typami: błędy widać przed uruchomieniem |
| [TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX) | znaczniki podobne do HTML wewnątrz TypeScriptu |
| [Preact](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Preact) | komponenty, czyli własne znaczniki |
| [Sygnały](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały) | wartości, które same odświeżają ekran |
| [Rust](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Rust) | język, z którego powstaje WebAssembly |

## Co pośredniczy

| Technologia | Za co odpowiada |
| --- | --- |
| [Hono](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Hono) | zapytanie o adres kieruje do właściwej strony |
| [Deno](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Deno) | uruchamia całość |
| [Ende](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Ende) | uruchamia całość, bez Node i npm |
| [WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI) | pozwala WebAssembly działać poza przeglądarką |

## Skąd brać gotowe części

| Miejsce | Co tam jest |
| --- | --- |
| [JSR](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR) | paczki w TypeScript, także 🌐️TSX-WEB |
| [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh) | paczki z npm, gotowe do importu bez npm |
| [githubusercontent](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-githubusercontent) | pojedyncze pliki z GitHuba |

Jak to połączyć w projekcie: [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować).

## Od czego zacząć

Jeśli nie znasz żadnej z tych rzeczy, dobra kolejność to: HTML, CSS, JavaScript, TypeScript, TSX, Preact. Resztę poznasz wtedy, gdy będzie potrzebna.
