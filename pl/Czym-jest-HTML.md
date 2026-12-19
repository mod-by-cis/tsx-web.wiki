**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-HTML)

HTML opisuje **treść strony i jej budowę**: co jest nagłówkiem, akapitem, linkiem, obrazem. Każda strona w internecie to HTML.

```html
<h1>O kotach</h1>
<p>Kot <strong>mruczy</strong>. <a href="/psy">Zobacz też psy</a>.</p>
```

- `<p>` otwiera akapit, `</p>` go zamyka. To **znacznik**.
- `href="/psy"` to **atrybut**, dodatkowa informacja o znaczniku.

## Po co właściwy znacznik

`<button>` i pokolorowany `<div>` mogą wyglądać tak samo. Ale tylko `<button>` działa z klawiatury, a czytnik ekranu powie, że to przycisk. Dlatego wybieraj znacznik według **znaczenia**, a wygląd ustaw w [CSS](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-CSS).

## W 🌐️TSX-WEB

HTML piszesz w plikach `.tsx`: [Czym jest TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX). Serwer zamienia je na zwykły HTML i taki wysyła do przeglądarki. Treść widać więc od razu, także bez JavaScriptu.

Część obowiązkową, czyli `<!doctype html>`, `<html>` i `<head>`, 🌐️TSX-WEB dopisuje sam. Ty zaczynasz od `<main>`.

## Standard

HTML nie ma numerów wersji. To **żywy standard**, stale poprawiany przez grupę WHATWG. Ma dwa wydania:

- [pełne](https://html.spec.whatwg.org/multipage/): wszystko, także dla twórców przeglądarek
- [dla twórców stron](https://html.spec.whatwg.org/dev/): bez szczegółów technicznych, łatwiejsze w czytaniu

## Czytaj dalej

- [Wprowadzenie do HTML i CSS po polsku, W3C](https://www.w3.org/Style/CSS/Overview.pl.html): odnośnik na tej stronie; tekst starszy, podstawy wciąż aktualne
- [Spis wszystkich znaczników, MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [Nauka HTML od zera, MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- [Sprawdzanie poprawności strony, W3C](https://validator.w3.org/)
- [Dostępność: pierwsze kroki, W3C](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
