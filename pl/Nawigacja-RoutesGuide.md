**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide)

`RoutesGuide` mówi, gdzie strona stoi w nawigacji, czyli w pasku na górze (guidebar).

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";

export const guide = RoutesGuide( { pos: "A1a", name: "Wzory", tag: "1.1" } );
```

Strona bez `guide` działa pod swoim adresem, ale nie ma jej w nawigacji.

## Trzy pola

| Pole | Czy wymagane | Co znaczy |
| --- | --- | --- |
| `pos` | tak | miejsce w nawigacji |
| `name` | nie | napis; bez niego widać adres strony |
| `tag` | nie | numer rozdziału przed napisem, np. `1.5` |

## Jak czytać `pos`

Najpierw wielkie litery, potem na zmianę cyfry i małe litery. Każdy człon to jeden poziom:

```
A1a2  →  A  ›  1  ›  a  ›  2
```

Wspólny początek łączy strony w grupę:

```
A        Start
B        Dokumentacja
B1       Instalacja
B2       Ustawienia
B2a      Język
B2b      Tytuł
```

- cyfry układają się według wartości: `B2` jest przed `B10`
- litery układają się alfabetycznie
- grupa bez własnej strony też działa, tylko jej napis nie jest linkiem

Każdy poziom to osobny pasek pod poprzednim. Widać gałąź, w której jest otwarta strona.

## Grupa bez strony: `_cluster.ts`

Grupa bez własnej strony domyślnie pokazuje samą pozycję, np. `B`. Napis nadaje jej plik `_cluster.ts` w dowolnym folderze `web/routes/`, zwykle w folderze grupy:

```ts
// web/routes/elements/_cluster.ts
import { RoutesCluster } from "@cis/tsx-web/routes/guidebar";

export const cluster = RoutesCluster( { pos: "B", name: "Elementy", tag: "2" } );
```

- o tym, którą grupę nazywa, decyduje `pos`, a nie folder
- grupa zostaje bez linku
- grupa, która ma stronę na tej pozycji, bierze napis z `guide` strony, więc `cluster` dla niej to błąd

## Pasek albo kolumna

Wygląd nawigacji ustawiasz w `ConfigTSXWEB.toml`:

| Ustawienie | Co daje |
| --- | --- |
| `GuideBarAxis = "Row"` | domyślnie: belki u góry strony, każdy poziom pod poprzednim |
| `GuideBarAxis = "Col"` | kolumna z lewej, otwierana przyciskiem w prawym górnym rogu |
| `GuideBarColPinned = true` | przy `"Col"`: kolumna przypięta na starcie i stoi obok treści |

Pinezka w kolumnie przypina ją i odpina w przeglądarce, a przeglądarka zapamiętuje wybór. Przyciski w rogu nie zasłaniają treści: tekst strony opływa je z boku. Zobacz [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB).

## Błędy widać od razu

Zły zapis, np. `pos: "a1"`, edytor podkreśla jeszcze przed uruchomieniem. Dwie strony na tym samym miejscu zatrzymują serwer przy starcie i błąd mówi, które to pliki.

## Adres a miejsce w nawigacji

To dwie niezależne rzeczy:

- **adres** wynika z folderu: `web/routes/koty/index.tsx` to `/koty`
- **miejsce w nawigacji** wynika z `pos`

Możesz więc przestawić strony w nawigacji bez zmiany adresów. Linki z zewnątrz dalej działają.
