<!-- SPDX-License-Identifier: Apache-2.0 -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/officina-lockup-dark.svg">
    <img src="brand/officina-lockup.svg" alt="Officina SDV" width="360">
  </picture>
</p>

# .github

The organisation profile of [Officina SDV](https://github.com/officina-sdv), with the brand and diagram files that the other repositories share.

| Path | Purpose |
|---|---|
| [`profile/README.md`](profile/README.md) | The page shown at [github.com/officina-sdv](https://github.com/officina-sdv) |
| [`diagrams/`](diagrams) | Four diagrams of the platform, each in a light and a dark file, and the script that writes them |
| [`brand/`](brand) | Lockup, icon and avatar |

## Regenerating the diagrams

The SVG files in `diagrams/` are written by a script. Change the script, never the SVG files, then run from the repository root:

```bash
python3 diagrams/generate.py diagrams
```

The script needs only Python 3 and its standard library.

## Using the files from another repository

Other repositories do not copy these files. They link them by URL from the `main` branch, with the dark file as the alternative:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/pull-request-flow-dark.svg">
  <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/pull-request-flow.svg" alt="What a pull request goes through">
</picture>
```

A file that is renamed or removed here breaks those pages, so file names stay stable.

The platform itself lives in [officina-sdv](https://github.com/officina-sdv/officina-sdv). The website is [officina-sdv.github.io](https://officina-sdv.github.io).

Licence: Apache-2.0, see [`LICENSE`](LICENSE).
