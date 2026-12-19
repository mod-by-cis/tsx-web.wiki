**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Hono)

Hono to mała biblioteka, która **kieruje zapytania**. Przeglądarka prosi o adres `/koty`, a Hono wybiera funkcję, która na to odpowie.

```ts
import { Hono } from "jsr:@hono/hono";

const app = new Hono();
app.get( "/", ( c ) => c.text( "Strona główna" ) );
app.get( "/koty", ( c ) => c.html( "<h1>Koty</h1>" ) );

export default app;
```

## W 🌐️TSX-WEB

Hono jest w środku silnika. Ty go nie importujesz i nie konfigurujesz. Adresy powstają z folderów:

```
web/routes/index.tsx         →  /
web/routes/koty/index.tsx    →  /koty
```

Silnik robi z tego zwykłe `app.get( … )`, po jednym na stronę. Przez Hono idą też pliki z `web/assets/`, kod ożywianych komponentów i strona 404.

Przy eksporcie `ghpages` silnik pyta Hono o każdą stronę wprost w pamięci, bez sieci, i zapisuje odpowiedzi do plików.

## Dlaczego Hono

- Używa tylko standardów z przeglądarki: `Request` i `Response`. Nie zależy od Deno.
- Nie ma żadnych zależności.
- Jest w [JSR](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR), więc npm nie jest potrzebny.
- Działa też w WebAssembly: [Hono i WASI](https://hono.dev/docs/getting-started/webassembly-wasi). To ważne dla [celu 2](https://github.com/mod-by-cis/tsx-web/wiki/Cel-2-niezależność-od-środowiska).

🌐️TSX-WEB używa wersji 5.

## Czytaj dalej

- [Strona Hono](https://hono.dev/)
- [Standardy, na których stoi](https://hono.dev/docs/concepts/web-standard)
- [Hono w JSR](https://jsr.io/@hono/hono)
- [Kod](https://github.com/honojs/hono)
