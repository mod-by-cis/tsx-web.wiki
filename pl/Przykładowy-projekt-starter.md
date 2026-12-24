**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Example-project-starter)

**tsx-web-demo-starter** to przykładowy projekt 🌐️TSX-WEB z kilkoma stronami. Każda strona pokazuje jedną część paczki w działaniu.

| | |
| --- | --- |
| Strona | <https://mod-by-cis.github.io/tsx-web-demo-starter/> |
| Kod | <https://github.com/mod-by-cis/tsx-web-demo-starter> |
| W repozytorium 🌐️TSX-WEB | submoduł Git w `demos/starter/` |

## Strony

| Adres | Nawigacja | Co pokazuje |
| --- | --- | --- |
| [`/`](https://mod-by-cis.github.io/tsx-web-demo-starter/) | `0.` Start | jak powstał ten projekt: `init` z wydania w JSR i `init` z dysku |
| [`/elements/Section/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Section/) | `1.1.` Section | każda właściwość [`Section`](https://github.com/mod-by-cis/tsx-web/wiki/Sekcja-Section) z działającym przykładem |
| [`/elements/Cockpit/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Cockpit/) | `1.2.` Cockpit | na razie sam tytuł |
| [`/elements/Cockpit-and-Canvas3D/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Cockpit-and-Canvas3D/) | `1.3.` Cockpit & Canvas3D (three) | rozkład sześcianu na bryły: scena three w `Cockpit`, panele w szufladach |
| [`/elements/SVG/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/SVG/) | `1.4.` SVG: róża wiatrów | róża wiatrów w [`Svg2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#svg2d-svg-z-widokiem-2d) z widokiem 2D |
| [`/elements/Canvas2D/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Canvas2D/) | `1.5.` Canvas2D: graf | graf importów paczki 🌐️TSX-WEB w [`Canvas2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas2d-płótno-2d) z widokiem 2D |
| [`/elements/Table/`](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Table/) | `1.6.` Table | [`Table`](https://github.com/mod-by-cis/tsx-web/wiki/Tabela-Table), `Box`, `Row`, `Col`, `repeat`: każda właściwość z działającym przykładem |
| [`/pipes/Tec/`](https://mod-by-cis.github.io/tsx-web-demo-starter/pipes/Tec/) | `2.1.` Tec: kod | rura [`tec`, `tecs` i `Tec`](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) |
| [`/pipes/Tex/`](https://mod-by-cis.github.io/tsx-web-demo-starter/pipes/Tex/) | `2.2.` Tex: wzory | rura [`tex`, `texBlock` i `Tex`](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) |

Grupy `1.` Elementy i `2.` Rury nie mają własnych stron. Nazwy dają im `web/routes/elements/_cluster.ts` i `web/routes/pipes/_cluster.ts`: [Nawigacja](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide#grupa-bez-strony-_clusterts).

Nawigacja jest kolumną z lewej (`GuideBarAxis = "Col"`), otwieraną przyciskiem w prawym górnym rogu.

## Uruchomienie

Starter jest w repozytorium 🌐️TSX-WEB, gdy sklonujesz je z `--recurse-submodules`:

```sh
cd demos/starter
deno task dev
```

Jego `deno.jsonc` ma `"links": ["../.."]`, więc używa paczki z repozytorium 🌐️TSX-WEB, a nie z JSR. Zmiany w paczce widać w starterze od razu. Więcej: [Praca nad 🌐️TSX-WEB](https://github.com/mod-by-cis/tsx-web/wiki/Repozytorium#przykładowy-projekt-demosstarter).

Sklonowany osobno starter nie ma folderu `../..`. Wtedy usuń z `deno.jsonc` pole `links` i projekt weźmie paczkę z JSR.

Domyślny loader potrzebuje TypeScriptu 7: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader).

## Foldery

```
tsx-web-demo-starter/
  deno.jsonc            polecenia, skróty, adresy bibliotek, links do paczki
  ConfigTSXWEB.toml     ustawienia strony
  start.ts              plik startowy
  web/
    routes/             strony: index.tsx i folder elements/
    assets/styles.css   style całej strony
  content/              treść i dane: fragmenty stron, dane brył, kierunki róży wiatrów, graf
  logic/                obliczenia, scena three, geometria róży, rysowanie grafu; bez wyglądu
  widgets/              elementy i komponenty ożywiane przykładów; view-2d/ wspólny dla SVG i Canvas2D
  .github/workflows/    publikacja na GitHub Pages
```

Silnik rozpoznaje części po końcówce nazwy, więc foldery `content/`, `logic/` i `widgets/` to wybór tego projektu, a nie wymóg: [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu).

## Strona startowa

Plik `web/routes/index.tsx` rysuje nagłówek `Section` i fragment `content/InicjacjaNowego.fragments.tsx`. Fragment ma dwie zwijane sekcje:

- **0.1. z wydania (jsr):** polecenie `init`, którym projekt powstał z wydania `0.1.3-beta.2`, z opisem każdej części polecenia. Do tego wpis `minimumDependencyAge` w `deno.jsonc`, bez którego Deno nie bierze wydania młodszego niż doba.
- **0.2. z dysku:** to samo polecenie uruchomione z `mod.ts` paczki na dysku.

## Strona Section

Plik `web/routes/elements/Section/index.tsx` pokazuje fragment `content/OpisSection.fragments.tsx`. Ma dziewięć zwijanych sekcji, w każdej kod i jego wynik obok siebie:

| Nr | Temat | Właściwości |
| --- | --- | --- |
| 1.1. | sam nagłówek, bez treści | `levelNesting` 1–6 i 7+ |
| 1.2. | części nagłówka | `titleTag`, `title`, `titleSub`, `titleNote`, `titleSize` |
| 1.3. | kotwica „#” | `titleBind`, `id` |
| 1.4. | kontener, treść i stopka | `as`, `children`, `footer` |
| 1.5. | zwijanie treści | `collapsible`, `collapsed`, `collapseNotFooter` |
| 1.6. | kreska prowadząca | `railGuide`, `railColor`, zmienne motywu |
| 1.7. | własne klasy | `classHeader`, `classTitle` i inne |
| 1.8. | styl podstawowy dzieci | natywne znaczniki w treści i stopce |
| 1.9. | przyklejony nagłówek | `StickyHeadings`, `stickyDisabled` |

Kod przykładów jest pokolorowany rurą [`tecs`](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec).

## Strony Table, Tec i Tex

Każda pokazuje fragment z `content/` w tym samym układzie co strona Section: zwijane sekcje, w każdej kod pokolorowany przez `tecs` i jego wynik pod spodem.

| Strona | Fragment | Sekcje |
| --- | --- | --- |
| Table | `content/OpisTable.fragments.tsx` | 1.1 siatka i komórki `Box` (`start`, `end`); 1.2 `Row` i `Col`; 1.3 rozmiary (`auto`, `min`, długości, `{ min, max }`, `max`, `fr`, `fill1`, `repeat`); 1.4 nagłówki obszarów (`headerShow`, `headerLabel`, `headerDisplay`); 1.5 `width`, `height` i przewijanie |
| Tec | `content/OpisTec.fragments.tsx` | 2.1 kod w linii `tec`; 2.2 blok `tecs` i usuwanie wcięcia; 2.3 bloki obok siebie (`widthTrim`); 2.4 wstawki `${…}` i znaki specjalne; 2.5 komponent `Tec`; 2.6 języki |
| Tex | `content/OpisTex.fragments.tsx` | 3.1 wzór w linii `tex`; 3.2 blok `texBlock`; 3.3 macierze, `cases`, `aligned`; 3.4 wstawki `${…}` z wartościami z kodu; 3.5 komponent `Tex` i błąd składni na czerwono; 3.6 gdzie działa (tylko serwer) |

Komórki w przykładach tabeli mają ramkę z `content/OpisTable.fragments.css`, żeby było widać ich granice.

## Strona Cockpit & Canvas3D

Rozkład sześcianu o krawędzi λ na 22 bryły, w trzech wymiarach. Strona to jeden komponent ożywiany: `widgets/cockpit-with-canvas3d/CockpitWithCanvas3D.hydration.tsx`.

### Bryły

| Grupa | Sztuk | Bryła | Część objętości sześcianu |
| --- | --- | --- | --- |
| `hex` | 1 | sześcian: półprzezroczysta kostka bazowa | λ³ |
| `oct` | 1 | ośmiościan foremny wpisany | 4/24 |
| `tet` | 8 | czworościany foremne w narożnikach | 8/24 |
| `ocq` | 12 | kliny przy krawędziach | 12/24 |

Pasek u góry liczy bilans na żywo: `4/24 + 8/24 + 12/24 = 24/24 λ³`. Współrzędne brył są zapisane w jednostkach λ (np. `"-λ/2"`), więc zmiana λ skaluje je dokładnie.

### Układ ekranu

[`Cockpit`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#cockpit-widok-z-szufladami) z układem `"ColRow"`, wypełniający stronę:

| Miejsce | Zawartość |
| --- | --- |
| ciało | scena three w [`Canvas3D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas3d-płótno-3d), podpowiedzi myszy i nazwa wskazanej bryły |
| góra | nazwa przykładu, bilans objętości i przyciski szuflad: Sterowanie, Inspektor, Nazwy osi, Kamera |
| lewa szuflada | **Sterowanie** |
| prawe szuflady | **Inspektor** i **Nazwy osi** |
| dolna szuflada | **Kamera** |

Szuflady boczne i dolna mają uchwyty zmiany rozmiaru. Dolna ma rozmiar `"content"`, czyli taki jak jej treść.

Liczba otwartych szuflad zależy od szerokości okna:

| Szerokość | Co może być otwarte naraz |
| --- | --- |
| od 1400 px | wszystkie szuflady |
| od 1024 px | jedna z prawych: Inspektor albo Nazwy osi |
| węższe | jedna szuflada boczna; szuflady stoją nad sceną (`overlay="narrow"`) |

### Sterowanie

Zwijane sekcje [`Section`](https://github.com/mod-by-cis/tsx-web/wiki/Sekcja-Section):

- **Parametry modelu:** krawędź sześcianu λ i rozsunięcie brył
- **Położenie i obrót:** środek kostki i obrót w układzie prawoskrętnym
- **Szybkie widoki:** pełny sześcian; gwiazda ośmioramienna (Stella Octangula); sam ośmiościan; dopełnienie krawędziowe 12 × ocq; widok rozsunięty 115%
- **Grupy brył:** widoczność `hex`, `oct`, `tet`, `ocq`, z wzorami objętości i pól
- **Płaszczyzny:** 25 przezroczystych płaszczyzn przez środek ośmiościanu, każda prostopadła do jednej osi i w jej kolorze
- **Pomocnicze i cieniowanie:** osie układu, osie ścian, przekątnych i krawędzi sześcianu, osie wspólnych ścian i krawędzi, środki ciężkości, wektory normalne ścian, tryb szkieletowy

### Inspektor

- **Inspektor bryły:** wybór bryły z listy albo kliknięciem na scenie, jej karta, wyznacznik skrętności i opis w stylu wyjścia programu w terminalu; **Izoluj** przygasza pozostałe bryły
- **Bilans rozkładu sześcianu:** pasek proporcji `oct : tet : ocq` = 1 : 2 : 3

Wybrana bryła ma na scenie zaznaczone wierzchołki, środek ciężkości i linię od punktu (0, 0, 0).

### Nazwy osi

Cztery pule liter dla osi kostki: **Cykliczność** (3 osie przez środki ścian), **Przekątne** (4 osie przez narożniki), **Krawędzie** (6 osi przez środki krawędzi) i **Połowy** (12 osi w połowie między osiami). Do tego oś początkowa, biegunowość i przycisk **Reset**. Kolory należą do osi, nie do liter, więc zostają po zmianie nazw.

### Kamera

Siedem suwaków [kontroli widoku 3D](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#widok-3d-cd3), każdy z polem liczbowym:

| Suwak | Zakres | Jednostka |
| --- | --- | --- |
| `rot_axver`, `rot_axhor`, `rot_axper` | −180 … 180 | ° |
| `mov_axver`, `mov_axhor` | −5 … 5 | |
| `mov_axper` | 12,5 … 800 | % |
| `pov_axper` | 1 … 100 | ° |

Suwak `mov_axper` chodzi skokami ×2 (log₂), żeby zbliżanie i oddalanie miało równą drogę. Do tego dwie kłódki, `offRot` i `offMov`, i przycisk **Widok początkowy**.

Myszą na scenie: lewy przycisk obraca, prawy przesuwa, rolka zbliża (`mov_axper`), kliknięcie bryły otwiera ją w Inspektorze.

### Jak zbudowany jest kod

| Folder | Co w nim jest |
| --- | --- |
| `content/cockpit-with-canvas3d/` | same dane: wierzchołki brył, pule nazw osi, płaszczyzny, szybkie widoki, napisy opcji |
| `logic/cockpit-with-canvas3d/` | obliczenia (objętości, położenie, nazwy osi, tekst inspektora) i scena three w `scene/`: bryły, osie, podpisy, płaszczyzny, przecięcia, podświetlenie, wskazywanie myszą |
| `widgets/cockpit-with-canvas3d/` | stan (`state.ts`), panele szuflad (`*.elements.tsx`) i komponent ożywiany |

Stan to [sygnały Preact](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały). Panele go zmieniają, a scena dostaje z niego jedno zdjęcie (`snapshot.ts`): zwykłe dane bez sygnałów, potrzebne do narysowania klatki. Scena nie trzyma własnego stanu strony. Kamerę liczą `View3D` i `Pointer3D` z `@c/d3/…`, a blokady `PointerOff` z `@c/pointer-off`.

## Wspólny pasek widoku 2D

Strony SVG i Canvas2D mają ten sam `Cockpit`: rysunek w ciele, krótki opis u góry i pasek widoku 2D w dolnej szufladzie. Pasek i stan są w `widgets/view-2d/`:

- `state.ts` (`View2DState`): `View2D`, blokady `PointerOff`, `Stick2D` i `Knob2D`; sygnały z bieżącym widokiem, blokadami i położeniem gałki; pętla klatek, która przesuwa kamerę, dopóki kółko jest wychylone
- `ViewBar.elements.tsx`: [`Stick`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#stick-kółko-ruchu), [`Knob`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#knob-pokrętło) z bieżącym `rot_cp`, przyciski „＋” i „−” (`mov_cp` co 1/4), obrót o ±π/12, **Widok początkowy**, kłódki `offMov` i `offRot` oraz odczyt: środek, `rot_cp`, `mov_cp` i powiększenie 2^k

Myszą i dotykiem na rysunku ([`Pointer2D`](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#mysz-i-dotyk-pointer2d)): przeciąganie przesuwa, rolka i uszczypnięcie przybliżają, obrót dwoma palcami obraca co π/12.

## Strona SVG: róża wiatrów

Komponent ożywiany `widgets/wind-rose/WindRose.hydration.tsx` rysuje różę w [`Svg2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#svg2d-svg-z-widokiem-2d):

- 32 kierunki co 11,25° (`content/wind-rose/points.ts`): skróty od `N`, `NbE`, `NNE` do `NbW`, polskie nazwy stron świata i kierunków pośrednich w podpowiedziach
- gwiazda z ramion czterech długości, każde z ciemnej i jasnej połowy; strony świata w kolorze akcentu
- podziałka co 1°, dłuższe kreski co 5° i 10°, liczby co 30°
- napisy wzdłuż obwodu: w rysunku oś y idzie w górę, więc każdy napis ma `scale(1 -1)` i obraca się razem z różą
- warstwa `overlay` w pikselach ekranu: krzyżyk w środku kamery i znacznik **N**, który zawsze stoi prosto i pokazuje, gdzie jest północ

Namiar róży liczy się od północy zgodnie ze wskazówkami zegara, a kąty widoku 2D przeciwnie, od osi x. `logic/wind-rose/rose.ts` przelicza: kąt rysunku = 90° − namiar.

## Strona Canvas2D: graf

Komponent ożywiany `widgets/graph/GraphCanvas.hydration.tsx` rysuje w [`Canvas2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas2d-płótno-2d) graf importów między głównymi folderami paczki 🌐️TSX-WEB (`content/graph/tsx-web-graph.ts`): `start.ts` projektu, `mod.ts`, `core/`, `infra/deno/`, `elements/`, `controls/`, `mapping/`, `templates/`. Import zwrotny z `core/` do `infra/deno/` jest kreskowany.

- siatka co 1 jednostkę rysunku obraca się i przybliża razem z widokiem
- położenia węzłów przechodzą przez widok, ale prostokąty i napisy stoją prosto, jak napisy na mapie
- wskazany węzeł podświetla swoje krawędzie, a pasek u góry wypisuje, co importuje i kto importuje jego
- kolory z motywu strony, także po przełączeniu na ciemny; płótno nie rozumie `light-dark(…)`, więc `logic/graph/draw.ts` czyta je przez pomocniczy element jako `rgb(…)`

## Publikacja

Workflow `.github/workflows/gh-page.yml` publikuje stronę na gałęzi `gh-pages` po każdej zmianie plików strony na `main`; można go też uruchomić ręcznie z zakładki Actions. Kolejno:

1. pobiera `main` startera i Deno
2. pobiera `main` repozytorium 🌐️TSX-WEB i wpisuje jego ścieżkę w `links` zamiast `"../.."`
3. pobiera TypeScript 7 (`tsgo`) z rejestru npm bez Node i npm, tylko `curl`, `jq` i `tar`; ścieżkę dostaje zmienna `TSGO`
4. uruchamia `deno task ghpages` z `BASE=/tsx-web-demo-starter/`
5. kopiuje `dist/` na gałąź `gh-pages` i robi commit tylko wtedy, gdy wynik się zmienił

Zmiana w samym 🌐️TSX-WEB nie uruchamia tej publikacji. Wtedy trzeba ją puścić ręcznie.

## Czytaj dalej

- [Przykłady ożywiania](https://github.com/mod-by-cis/tsx-web/wiki/Przykłady-ożywiania)
- [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy)
- [Kontrole widoku](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku)
