# pro.diags-etudes.com

Landing page and local open-data pages for the business customers of an energy audit and property survey firm in northern France. Static HTML, live at [pro.diags-etudes.com](https://pro.diags-etudes.com).

**Status:** live since 16 November 2026 and open to search engines since 17 November 2026. The pages are in French because they speak to French business customers (design offices, architects, renovation companies, landlords).

## What is in it

| Page | Content |
|---|---|
| [`/`](https://pro.diags-etudes.com/) | The offer for business customers: energy audit, DPE (energy performance certificate) and projected DPE, with written lead times. |
| [`/barometre-dpe/`](https://pro.diags-etudes.com/barometre-dpe/) | A local DPE barometer for two districts (Douaisis and Pévèle), built from ADEME open data: 51,829 certificates, with each figure checked by two methods. |
| [`/audits-energetiques/`](https://pro.diags-etudes.com/audits-energetiques/) | Figures on 2,884 home energy audits in the same area, 2023 to 2026, from the same open data. |
| [`/dpe-projete/`](https://pro.diags-etudes.com/dpe-projete/) | What a projected DPE is and when a renovation project needs one. |
| [`/confidentialite/`](https://pro.diags-etudes.com/confidentialite/) | Privacy notice. |
| `plaquette.pdf`, `qr.svg` | A printable brochure and the QR code that points to the page. |

Each data page sits next to the dated CSV extract it was built from (`communes-<date>.csv`), so every figure can be traced back.

## How it is built

- **Plain HTML and CSS**, one file per page. No framework, no build step, no third-party script.
- **No cookies and no analytics.** The page says so, and the code loads no tracker.
- **Search basics:** canonical URLs, Open Graph tags, schema.org structured data on every page (0 warnings in the Schema Markup Validator), `robots.txt`, `sitemap.xml`, and an IndexNow key.
- **Self-hosted font** (WOFF2, licence in `fonts/`) with no layout shift on load.
- **Hosting:** GitHub Pages with a custom domain. A push to `main` publishes the site in about a minute.

## How it was built

I built it in November and December 2026 with AI coding agents (Claude Code), as part of a wider sales toolset for the firm: a B2B prospecting tool, lead scoring and a CRM, which are private. The firm's manager reviewed and chose each version before it went live. Data pages use public open data only (ADEME, geo.api.gouv.fr).
