---
title: "Dark mode"
description: "How the light and dark themes are chosen and stored."
weight: 20
---

## How it works

The theme defines its colors as CSS variables on two selectors, `:root[data-theme="light"]`
and `:root[data-theme="dark"]`. A small script in the page head sets the
`data-theme` attribute before the first paint, so there is no flash of the wrong
colors.

## The order of preference

1. If the reader has toggled the theme before, the stored choice wins. It is
   kept in `localStorage` under the key `doks-theme`.
2. Otherwise the theme follows the operating system through the
   `prefers-color-scheme` media query.

The toggle button in the navbar flips between the two and saves the result.

## Changing the palette

Override the variables in your own stylesheet, loaded after the theme. For
example, to change the accent color:

```css
:root[data-theme="light"] { --accent: #c2410c; }
:root[data-theme="dark"]  { --accent: #fb923c; }
```
