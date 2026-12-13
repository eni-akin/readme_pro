# Reference and Trending README Layout Patterns

**Capture date:** December 12, 2026 (`America/New_York`). **Sample:** 8 reference repositories selected for layout and element arrangement plus 22 additional non-duplicate repositories from GitHub Trending (`daily`, `weekly`, and `monthly` feeds), totaling **30 root `README.md` sources**.

This note captures observed source mechanics—HTML/Markdown wrappers, vertical ordering, badge styling, social links, media grids, license presentations, and closing blocks—for `readme-pro`. External repositories are design references only; claims inside them were not verified.

## Observed frequency across the 30-repo sample

| Element or pattern | Count (of 30) | Representative sources |
| --- | ---: | --- |
| Centered hero or media blocks (`align="center"`) | 24 | `DietrichGebert/ponytail`, `BaaRai/ARTEX`, `colbymchenry/codegraph`, `langbot-app/LangBot`, `CopilotKit/OpenBot` |
| `shields.io` or `badgen.net` badges | 21 | `ponytail`, `codegraph`, `LangBot`, `ARTEX`, `context-mode`, `gpui`, `worldmonitor` |
| Horizontal rule section dividers (`---` / `-----`) | 19 | `ponytail`, `LangBot`, `ARTEX`, `worldmonitor`, `hermes-agent`, `plannotator`, `orca` |
| Theme-aware `<picture>` media (`prefers-color-scheme: dark`) | 17 | `ponytail`, `codegraph`, `context-mode`, `magnitudedev/magnitude`, `Niko1221/Strata`, `Infisical/infisical`, `orca`, `worldmonitor` |
| Top-of-page translation links (`README.*.md`) | 10 | `ponytail`, `LangBot`, `worldmonitor`, `hermes-agent`, `plannotator`, `Strata`, `orca`, `ffmpeg-skill` |
| Star History chart or rank badge | 10 | `ponytail`, `context-mode`, `worldmonitor`, `orca`, `CLI-Anything`, `ffmpeg-skill`, `lemo-opuscar` |
| Collapsible `<details>` blocks | 8 | `codegraph`, `ARTEX`, `context-mode`, `Strata`, `plannotator`, `CLI-Anything`, `openworker` |
| Headerless HTML `<table>` layout grids | 7 | `context-mode`, `hermes-agent`, `plannotator`, `orca`, `CLI-Anything`, `ffmpeg-skill`, `lemo-opuscar` |
| GitHub callouts (`> [!NOTE]`, `[!IMPORTANT]`, `[!TIP]`) | 5 | `weave-os/router`, `lemo-opuscar`, `magnitude`, `stitch-skills` |
| `contrib.rocks` contributor avatars | 3 | `LangBot`, `worldmonitor`, `orca` |

## The 8 reference repositories

| Repository | Source lines | Opening & Identity | Badges (Stars, Releases, License, Social) | Navigation & Body Mechanics | License & Closing Blocks |
| --- | ---: | --- | --- | --- | --- |
| `DietrichGebert/ponytail` | 248 | `<p align="center"><picture>` mascot (`width="220"`) above `<h1 align="center">Ponytail</h1>` + centered `<em>` tagline | Centered monochrome `flat-square` (`color=111111`): `stars`, `release`, `npm`, `works with`, `license`; Trendshift badges | Bold benchmark recap + `<sub>` i18n row (`&middot;`); centered `880px` charts; `Commands` table; `FAQ` | `Sponsors` (`<picture>` logo), `[MIT](LICENSE)`, theme-aware `<picture>` `Star History` |
| `colbymchenry/codegraph` | 1,008 | `<div align="center">` with `# CodeGraph`, upgrade line, social callout, pitch, inline Rust `<picture>` | 3 `flat` rows separated by blank lines: package/license/provenance, 3 OS badges, 18 agent badges | `Follow [@getcodegraph](...) on X`; `### [Documentation & Website →]`; waitlist SVG CTA; `## Contents`; `<details>` alt install; `104×104` icon grid | `Troubleshooting`, `Contributing`, `License`, `---` + centered bug/feature footer |
| `langbot-app/LangBot` | 195 | `<p align="center">` linked logo (`width="130"`) + `<div align="center">` Trendshift + `<h3>`/`<h4>` taglines | Single row: Discord, X (`logo=x`), `github/v/release`, `github/stars?style=social` | Slash i18n links; `Website ｜ Docs ｜ Use Online ｜ ...`; `---` + `720px` dashboard screenshot; Cloud/Zeabur/Railway buttons | `Stay Updated` star GIF, app tables, agent prompt/`llms.txt`, `Community`, `contrib.rocks` `Contributors` |
| `BaaRai/ARTEX` | 1,282 | `<div align="center">` with `<img src="web/public/logo.svg" width="84" />` above `# ARTEX` + bold tagline | Row 1 (`color=6b34db`): `badgen` release, license, local `x-badge.svg`, CI, Go version, Discord; Row 2: `for-the-badge` Discord + `x-badge-big.svg` | Mid-dot inline nav between Row 1 and Row 2 badges; Markdown centered image tables (`\| :---: \| :---: \|`) + `<details>` extra shots | `Security`, `About this project`, `References and prior art`, detailed `License and disclaimer` (AGPL-3.0 + permitted/prohibited/disclaimer) |
| `PathOfBuildingCommunity/PathOfBuilding-PoE2` | 63 | Left-aligned `# Title` + `## Welcome...` | None; direct `[Releases]` link under `## Download` | `<p float="middle">` side-by-side screenshots (`width="48%"`) directly below opening | Nested `Features` bullets, `Changelog`, `Contribute`, `Licence` (`[MIT]` + 3rd-party `LICENSE.md`) |
| `cloudflare/security-audit-skill` | 288 | Left-aligned `# security-audit` + origin context | None | Dual-audience split: `## For humans` (prompts, expectations, email) → `## For agents` (install table, workflows, `Files` table) | `License` (`MIT -- see [LICENSE](LICENSE).`) |
| `mksglu/context-mode` | 700 | Left-aligned `# Context Mode` + bold positioning | Single compact `flat` row: `npm/dt`, `github/stars` (yellow), `Discord`, `License: ELv2` | Grounded stats line (`stats.json`); `<picture>` hero infographic; inline `**Contents:** ... · ...`; 50/50 chart `<table>`; `<details id="install-...">` tabs; 2×3 HTML feature grid | `Security and privacy` network table, 3-point `ELv2` summary, `Community` + videos |
| `zed-industries/gpui` | 83 | Left-aligned `# GPUI` | Single 5-badge row: `License Apache-2.0`, `Crates.io`, `Downloads`, `Docs.rs`, `Discord` (`#gpui`) | `Pre-1.0 Status` & MSRV notice, `Design Goals`, `## Docs` link bullets, `Optional Dependency Patches` | `Community`, `Contributing`, `Thanks`, `License` (`Apache-2.0` + per-asset font/SVG licenses) |

## Additional trending repositories inspected (22 non-duplicates)

- **Daily feed:** `koala73/worldmonitor`, `CopilotKit/OpenBot`, `NousResearch/hermes-agent`, `weave-os/router`, `twobirdsfly/Hentai-Park`
- **Weekly feed:** `magnitudedev/magnitude`, `jesdga95/basalt`, `BitterSecurity/Decepticon`, `thesysdev/openui`, `Niko1221/Strata`, `andrewyng/openworker`, `Infisical/infisical`, `stablyai/orca`
- **Monthly feed:** `elementalsouls/Claude-BugHunter`, `google-labs-code/stitch-skills`, `mvanhorn/last30days-skill`, `backnotprop/plannotator`, `p-e-w/heretic`, `HKUDS/CLI-Anything`, `lemomo-ai/lemo-opuscar`, `kajisho5/ffmpeg-skill`, `anthropics/skills`

## Key placement mechanics to carry into README Pro

1. **Centered identity hero & GitHub Markdown blank-line rule:** Repos place an icon, mascot, or lockup above the title using either `<div align="center">` with blank lines around inner `# Title`, `[![badge](...)](#)`, and `[Links](#)` (so GitHub parses Markdown inside HTML) or `<p align="center"><img ...></p>` + `<h1 align="center">Title</h1>` + `<p align="center">` with explicit HTML (`<a>`, `<strong>`, `<em>`, `<sub>`). Compact headers alternatively place a `64px` icon inline via `valign="middle"` inside `<h1 align="center">`.
2. **Cohesive badge architecture:** Badges share one visual style (`flat`, `flat-square`, `social`, or `for-the-badge`) and palette per row, link directly to real targets (`/stargazers`, `/releases/latest`, registry, workflow, `LICENSE`, Discord/X), and separate compact status badges from larger `for-the-badge` social/download buttons when both appear.
3. **Social & navigation routing:** Inline hero strips use `&nbsp;·&nbsp;` or `|` / `｜` (`Website · Docs · Quick start · Releases`); X/Discord channels appear as badges, hero text (`Follow [@handle](...)`), or under `## Community` / centered footers.
4. **Media grids & callouts:** Headerless HTML `<table>` cells (`<td width="50%">`) render side-by-side feature+screenshot pairs, 2×2 demo grids, and paired charts cleanly without an empty Markdown table header; `<p float="middle">` (`width="48%"`) pairs two screenshots lightly; GitHub callouts (`> [!NOTE]`, `> [!IMPORTANT]`, `> [!TIP]`) highlight prerequisites and deployment boundaries.
5. **Scaled licensing & closing blocks:** License presentation scales from `[MIT](LICENSE)` up to `Use Case | Allowed?` tables (`worldmonitor`), reserved-rights summaries (`context-mode`), permitted/prohibited terms (`ARTEX`), and per-asset third-party attributions (`gpui`). Public open-source showcases commonly close with `Community`, `Contributing`, `Contributors` (`contrib.rocks`), `Sponsors` (`<picture>`), theme-aware `Star History` (`<picture>`), and a centered bug/feature footer.
