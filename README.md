# JanSetu Digital Seva Foundation — portal

Served at <https://janasetu.github.io/>. **v1.0.0** — synthetic organisation: every name, identifier
and address is generated.

## Pages

| Page | What it is |
| :--- | :--- |
| `index.html` | Landing page — what an InfraMap is, and how it is used |
| `management.html` | Management view — the CIO's one page for the CEO, CFO and COO |
| `tools.html` | Tool decision — adopt, integrate or consolidate, per category |
| `how-to.html` | How to use an image: the URL contract, the steps, the file list |
| `InfraMap01/index.html` | InfraMap01 overview — sizes, threat levels, postures, data files |
| `InfraMap01/map.html` | Interactive map and variant builder |
| `InfraMap01/command.html` | Command and control — roles and the path of a decision |
| `InfraMap01/cve.html` | CVE dataset — the baseline and its date |
| `InfraMap01/catalogue.json` | The URL a platform is given: map entry, sizes, levels, postures |
| `InfraMap01/variants.json` | Sizes, levels, postures, threat cards and sites, machine-readable |
| `InfraMap01/cve-dataset.json` | CVE snapshot — CISA KEV + EPSS + NVD CVSS, 2026-12-29 |
| `brand/` | JanSetu brand assets: logo mark, lockup, app icon, favicons |
| `style.css` | Shared stylesheet |

Each page carries a help panel on the right and the same navigation bar with a link home.
URLs are clean: `/management`, `/tools`, `/how-to`, `/InfraMap01/map` — no `.html` in the path.

Brand palette: Deep Navy `#19263A`, Teal Bridge `#0E8F84`, Civic Cyan `#0EA5E9`, Warm Amber `#F4A01C`,
Soft Gray `#F1F5F9`.

## Adding a map

1. Publish the map under `/<repo>/` in this repository.
2. Add a card to `index.html` and an entry to `catalogue.json`.
