<!-- SPDX-License-Identifier: Apache-2.0 -->

# Diagrams of the platform

`diagrams/`

Four diagrams that explain Officina SDV. The [organisation profile](../profile/README.md) shows them, and other repositories link them by URL. The logo files are in [`../brand/`](../brand).

| File | What it shows |
|---|---|
| `platform-layers.svg` | The five layers, top to bottom: entry, core, mods, infrastructure and targets, with the components of each |
| `pull-request-flow.svg` | A pull request going through officina-relay, officina-switchboard and Argo, the five test rungs R0 to R4, the evidence ledger, and the required check and merge queue |
| `reference-cockpit.svg` | The officina-showroom sample: X-Verse feeds the Android Automotive cluster and the radar ECU on QNX, and the freshness gateway returns the warning level or "radar unavailable" |
| `deployment-profiles.svg` | The four deployment profiles: laptop, small lab, data centre and fleet |

## Light and dark

Every diagram has two files: `name.svg` for light pages and `name-dark.svg` for dark pages. Embed both, so the reader's colour scheme picks one:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/platform-layers-dark.svg">
  <img src="https://raw.githubusercontent.com/officina-sdv/.github/main/diagrams/platform-layers.svg" alt="Officina SDV platform layers">
</picture>
```

## How to regenerate

The SVG files are build outputs of [`generate.py`](generate.py). Edit the script, not the SVG files, then run from the repository root:

```bash
python3 diagrams/generate.py diagrams
```

The script writes all eight files. It needs only Python 3 and its standard library.

## Colour meaning

The outline and tint of a box say which stack it belongs to. The legend at the top of `platform-layers.svg` shows the same list.

| Colour | Meaning |
|---|---|
| Teal | Officina core |
| Blue | Eclipse S-CORE |
| Red | QNX |
| Green | Android Automotive |
| Purple | X-Verse and simulation |
| Grey outline, no tint | Open-source infrastructure and neutral steps |

A teal line with an arrow is a result that flows back, or the direction of growth. Black (light) or white (dark) arrows are the normal flow.
