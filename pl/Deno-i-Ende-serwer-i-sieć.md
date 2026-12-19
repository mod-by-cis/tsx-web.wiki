**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-server-and-network)

Jak 🌐️TSX-WEB rozmawia z przeglądarką i z internetem. Część spisu [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende).

## Serwer

Silnik sam nie otwiera portu. Oddaje środowisku obiekt z dwiema funkcjami:

```ts
export default {
	fetch( zapytanie: Request ): Response { … },
	onListen( adres ) { … },
};
```

`deno serve` i `ende serve` otwierają port i dla każdego zapytania wołają `fetch`.

| Rzecz | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/) i [`ende serve`](https://docs.ende.sh/runtime/reference/cli/serve/) | otwarcie portu, obsługa HTTP | **strona** | świat `wasi:http/service` |
| `fetch` w `export default` | odpowiedź na zapytanie | **strona** | funkcja `handle` |
| `onListen` | poznanie adresu po otwarciu portu | spis | nie ma; wie to gospodarz |
| `listen` ([Deno](https://docs.deno.com/api/deno/~/Deno.listen), [Ende](https://docs.ende.sh/api/ende/~/Ende.listen)) | sprawdzenie, czy port jest wolny | testy | `tcp-socket`: `bind` i `listen` |
| błędy `AddrInUse` i `PermissionDenied` | port zajęty albo zastrzeżony | testy | `address-in-use`, `access-denied` |

Umowa „zapytanie wchodzi, odpowiedź wychodzi” jest w WASI ta sama co w Deno. To najłatwiejsza część przejścia.

## Przeładowanie strony

| Rzecz | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| [`--watch`](https://docs.deno.com/runtime/run/watch_mode/) | nowe uruchomienie po zmianie pliku | testy | **nie ma** |
| `ReadableStream` w odpowiedzi | otwarte połączenie, po którym przeglądarka poznaje restart | testy | `stream` w treści odpowiedzi |

Zmiany plików musi śledzić gospodarz albo sam serwer, sprawdzając co chwilę daty przez `stat-at`.

## Pobieranie

| Rzecz | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| [`fetch`](https://docs.deno.com/api/web/~/fetch) | pliki paczki z JSR dla TypeScriptu 7 | tsc | `wasi:http/client`: `send` |
| `fetch` z adresem `file:` | kopiowanie `types/` w `init` z dysku | init | `open-at` |
| [`caches`](https://docs.deno.com/api/web/~/caches) | pamięć pobranych plików, praca bez internetu | tsc | nie ma; zwykłe pliki |

## Standardy z przeglądarki

Tych rzeczy nie ma w `Deno.…`, bo są wspólne dla przeglądarek i serwerów. Własne środowisko też musi je mieć:

| Rzecz | Do czego |
| --- | --- |
| `URL` | adresy stron i plików |
| `Request`, `Response`, `Headers` | rozmowa HTTP |
| `ReadableStream` | wysyłanie po kawałku |
| `TextEncoder`, `TextDecoder` | tekst na bajty i z powrotem |
| `crypto.randomUUID` | znak rozpoznawczy uruchomienia serwera |
| `setTimeout` | odczekanie chwili |
| `console` | komunikaty w terminalu |

Opisy: [Web API w MDN](https://developer.mozilla.org/en-US/docs/Web/API). Wspólną listę dla serwerów ustala [WinterTC](https://wintertc.org/).

## Czytaj dalej

- [HTTP w WASI: pliki `.wit`](https://github.com/WebAssembly/WASI/tree/main/proposals/http/wit)
- [Gniazda sieciowe w WASI](https://github.com/WebAssembly/WASI/tree/main/proposals/sockets/wit)
- [Następna część: wczytywanie modułów](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-wczytywanie-modułów)
