[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX) · **English**

TSX lets you write tags similar to HTML **inside TypeScript**. Hence the first part of the name 🌐️TSX-WEB.

```tsx
const name = "Tibbles";
const cat = <p class="cat">Hello, {name}!</p>;
```

JSX is the same syntax in JavaScript, and TSX in TypeScript. The files end with `.jsx` and `.tsx`.

## What happens to it

The browser does not understand TSX. Before running, the tags become ordinary function calls:

```js
const cat = jsx( "p", { class: "cat", children: [ "Hello, ", name, "!" ] } );
```

[Preact](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Preact) supplies the function `jsx`. An entry in `deno.json` says so:

```json
"jsx": "react-jsx",
"jsxImportSource": "preact"
```

`react-jsx` is the name of a way of turning the code, not of a library. React is not used here.

## Five rules

**1. Braces hold code.**

```tsx
<p>Total: {2 + 3}</p>
```

**2. Every tag must be closed**, also an empty one.

```tsx
<img src="/cat.png" alt="Cat" />
```

**3. The result has one element on the outside.** When you do not want an extra `<div>`, use an empty tag.

```tsx
<>
	<h1>Cats</h1>
	<p>Description</p>
</>
```

**4. A condition and a list are ordinary code.**

```tsx
{loggedIn && <p>Welcome!</p>}
{cats.map( ( c ) => <li key={c.id}>{c.name}</li> )}
```

`key` helps to tell which element of a list is which when the list changes.

**5. A capital letter means a component.** `<card>` is an HTML tag, and `<Card>` is your function.

```tsx
function Card( { title }: { title: string } ) {
	return <h2>{title}</h2>;
}

<Card title="Cats" />;
```

## Differences you will meet in tutorials

Most tutorials are about React. In Preact you write as in HTML:

| React | Preact |
| --- | --- |
| `className` | `class` |
| `htmlFor` | `for` |
| `onChange` on a text field | `onInput` |

## Documents

- [JSX: a description of the syntax](https://react.github.io/jsx/) and [its repository](https://github.com/react/jsx). It describes only the notation, not the meaning. JSX is not part of JavaScript, and browsers are not meant to support it.
- [JSX in TypeScript](https://www.typescriptlang.org/docs/handbook/jsx.html): how the types of tags work

## Read on

- [Writing markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [JavaScript in braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces)
- [TypeScript with components](https://react.dev/learn/typescript): about React, but typing looks similar
- [TypeScript in Preact](https://preactjs.com/guide/v11/typescript)
