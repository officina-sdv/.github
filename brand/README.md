<!-- SPDX-License-Identifier: Apache-2.0 -->

# Logo files of Officina SDV

`brand/`

The mark of Officina SDV in the forms the repositories and the organisation page use. The [organisation profile](../profile/README.md) and the README files of the other repositories link the lockup by URL. The diagrams are in [`../diagrams/`](../diagrams).

| File | What it is | Use |
|---|---|---|
| `officina-lockup.svg` | The mark with the word "officina" and "SDV" | Top of a README or a page, on a light ground |
| `officina-lockup-dark.svg` | The same lockup with light lettering | On a dark ground |
| `officina-icon.svg` | The mark alone | Small places, on a light ground |
| `officina-icon-dark.svg` | The mark alone, lighter red | On a dark ground |
| `officina-avatar.svg` | The mark in white on a red disc | Account and organisation picture |

## Light and dark

The lockup and the icon each have a dark twin with the suffix `-dark`. Embed both, so the reader's colour scheme picks one:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/brand/officina-lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/brand/officina-lockup.svg" alt="Officina SDV" width="360">
</picture>
```

The avatar has one form, because it carries its own ground.

## How to change them

These files are drawn by hand; no script writes them. The lettering is stored as outlines, so no font is needed to show it. Keep the two SPDX comment lines at the top of every file.

## Colour meaning

| Colour | Light file | Dark file | Meaning |
|---|---|---|---|
| Brand red | `#C8102E` | `#F0525C` | The mark. Used for the brand only |
| Lettering | `#1F2328` | `#E6E8EB` | The word "officina"; "SDV" is the same colour at 72 % opacity |
