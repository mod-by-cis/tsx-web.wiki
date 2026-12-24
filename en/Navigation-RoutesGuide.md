[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide) · **English**

`RoutesGuide` says where a page stands in the navigation, the bar at the top (guidebar).

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";

export const guide = RoutesGuide( { pos: "A1a", name: "Formulae", tag: "1.1" } );
```

A page without `guide` works at its address, but it is not in the navigation.

## Three fields

| Field | Required | Meaning |
| --- | --- | --- |
| `pos` | yes | place in the navigation |
| `name` | no | label; without it the page address is shown |
| `tag` | no | chapter number before the label, e.g. `1.5` |

## How to read `pos`

First capital letters, then digits and small letters in turn. Every part is one level:

```
A1a2  →  A  ›  1  ›  a  ›  2
```

A shared beginning joins pages into a group:

```
A        Start
B        Documentation
B1       Installation
B2       Settings
B2a      Language
B2b      Title
```

- digits are ordered by value: `B2` comes before `B10`
- letters are ordered alphabetically
- a group without its own page works too; its label is just not a link

Every level is a separate bar under the previous one. You see the branch of the open page.

## A group without a page: `_cluster.ts`

A group without its own page shows only its position by default, e.g. `B`. A `_cluster.ts` file in any folder of `web/routes/`, usually the group's folder, gives it a label:

```ts
// web/routes/elements/_cluster.ts
import { RoutesCluster } from "@cis/tsx-web/routes/guidebar";

export const cluster = RoutesCluster( { pos: "B", name: "Elements", tag: "2" } );
```

- `pos` decides which group it names, not the folder
- the group stays without a link
- a group that has a page at that position takes its label from the page's `guide`, so a `cluster` for it is an error

## Bars or a column

You set the look of the navigation in `ConfigTSXWEB.toml`:

| Setting | What you get |
| --- | --- |
| `GuideBarAxis = "Row"` | default: bars at the top of the page, each level under the previous one |
| `GuideBarAxis = "Col"` | a column on the left, opened with a button in the top right corner |
| `GuideBarColPinned = true` | with `"Col"`: the column is pinned at start and stands next to the content |

The pin in the column pins and unpins it in the browser, and the browser remembers the choice. The buttons in the corner do not cover the content: the page text flows around them. See [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB).

## Errors show at once

The editor underlines a wrong value, e.g. `pos: "a1"`, before you run anything. Two pages in the same place stop the server at the start, and the error names the files.

## Address and place in the navigation

These are two independent things:

- the **address** comes from the folder: `web/routes/cats/index.tsx` is `/cats`
- the **place in the navigation** comes from `pos`

So you can reorder pages in the navigation without changing addresses. Links from outside keep working.
