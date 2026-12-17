**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-githubusercontent)

`githubusercontent.com` to adresy, pod którymi GitHub podaje **same pliki**, bez strony dookoła. Dzięki temu możesz zaimportować jeden plik z czyjegoś repozytorium.

| Adres | Co daje |
| --- | --- |
| `raw.githubusercontent.com` | plik z repozytorium |
| `gist.githubusercontent.com` | plik z [Gist](https://gist.github.com/), czyli pojedynczej notatki z kodem |

## Jak zrobić taki adres

Na stronie pliku na GitHubie kliknij **Raw**. Budowa:

```
https://raw.githubusercontent.com/właściciel/repozytorium/wersja/ścieżka/plik.ts
```

Użycie w `deno.json`:

```json
"imports": {
	"kolory": "https://raw.githubusercontent.com/jan/kolory/v1.2.0/kolory.ts"
}
```

## Wersja ma znaczenie

| W miejscu wersji | Co dostaniesz |
| --- | --- |
| `main` | dzisiejszy plik; jutro może być inny |
| `v1.2.0` (tag) | zwykle stały, ale autor może przesunąć tag |
| `a1b2c3d…` (pełny numer commita) | zawsze dokładnie ten sam plik |

Do strony, która ma działać długo, najlepszy jest numer commita.

## W przeglądarce to nie działa

GitHub wysyła te pliki jako zwykły tekst, a przeglądarka nie uruchomi modułu, który nie jest oznaczony jako JavaScript. Dlatego taki adres nadaje się tylko na **serwer**, w Deno.

W ożywianym komponencie użyj esm.sh. Pobierze ten sam plik z GitHuba i zamieni TypeScript na JavaScript:

```
https://esm.sh/gh/jan/kolory@v1.2.0/kolory.ts
```

Szerzej: [Czym jest esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh).

## Kiedy tego używać

Gdy potrzebujesz jednego małego pliku, którego autor nie wydał w JSR. Przy większych rzeczach wygodniejsza jest paczka: ma wersje, opis i typy.

Uruchamiasz cudzy kod z dostępem do Twoich plików, więc najpierw go przeczytaj.

## Czytaj dalej

- [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować)
- [Stałe linki do plików, dokumentacja GitHuba](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)
- [Z jakich adresów Deno importuje bez pytania](https://docs.deno.com/runtime/reference/permissions/)
