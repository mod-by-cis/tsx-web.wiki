[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-HTML) · **English**

HTML describes **the content of a page and its structure**: what is a heading, a paragraph, a link, an image. Every page on the internet is HTML.

```html
<h1>About cats</h1>
<p>A cat <strong>purrs</strong>. <a href="/dogs">See dogs too</a>.</p>
```

- `<p>` opens a paragraph, `</p>` closes it. This is a **tag**.
- `href="/dogs"` is an **attribute**, extra information about the tag.

## Why the right tag matters

A `<button>` and a coloured `<div>` can look the same. But only `<button>` works from the keyboard, and a screen reader will say it is a button. So choose a tag by its **meaning** and set its look in [CSS](https://github.com/mod-by-cis/tsx-web/wiki/What-is-CSS).

## In 🌐️TSX-WEB

You write HTML in `.tsx` files: [What is TSX](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX). The server turns them into plain HTML and sends that to the browser. The content is therefore visible at once, also without JavaScript.

🌐️TSX-WEB adds the obligatory part, `<!doctype html>`, `<html>` and `<head>`, by itself. You start from `<main>`.

## The standard

HTML has no version numbers. It is a **living standard**, constantly improved by the WHATWG group. It has two editions:

- [the full one](https://html.spec.whatwg.org/multipage/): everything, also for browser makers
- [the one for web developers](https://html.spec.whatwg.org/dev/): without implementation details, easier to read

## Read on

- [A list of all elements, MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [Learning HTML from scratch, MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- [Checking whether a page is correct, W3C](https://validator.w3.org/)
- [Accessibility: an introduction, W3C](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
