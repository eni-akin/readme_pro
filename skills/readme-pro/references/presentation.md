# Deliberate presentation

## Opening and rhythm

Give the name, specific description, useful action links, and representative proof enough visual space. Keep a decorative banner proportionate to the information it contributes. Preserve established branding; a logo is optional. Use a logical heading hierarchy, compact paragraphs, and parallel capability bullets. Reserve tables for information readers compare and diagrams for relationships that prose obscures.

Use the project's tone. Restraint is a default when no style is specified, not a ban on personality, centered introductions, or tasteful emoji. Choose a coherent treatment rather than mixing multiple decorative systems. Replace generic praise with observable behavior. Avoid repeated introductions, 20-badge technology walls, visitor counters, unsolicited star-begging banners, and exhaustive dependency lists.

Choose between two coherent opening shapes based on repository assets and audience:

- **Centered identity hero** (suited for projects with an icon, character/mascot, logo, or product identity): arrange elements top-to-bottom inside a centered opening while keeping longer explanations and setup instructions left aligned:
  1. **Project character, icon, or logo** centered at top (`width="72"`–`"220"` for an icon or mascot; `width="300"`–`"720"` for a wordmark or lockup). Wrap light/dark variants in `<picture><source media="(prefers-color-scheme: dark)" srcset="..."><img src="..." width="..." alt="..."></picture>`. For compact headers, an inline `64px` icon beside the title (`<h1 align="center"><img ... width="64" valign="middle" />&nbsp; Name</h1>`) is an accepted alternative.
  2. **Project title** directly below the icon (`# Name` inside `<div align="center">`, or `<h1 align="center">Name</h1>`). Keep the product name available as text when a visual mark carries it alone, or in descriptive `alt` text.
  3. **Tagline and concise positioning**: one scannable tagline (`<em>`, `<strong>`, or `###`) plus 1–2 specific sentences explaining what the project does.
  4. **Compact language switcher** (only when translations exist): `<sub>` or a single line separated by `·` or `/`.
  5. **Cohesive badge strip(s)** for stars, releases, package version, CI, runtime/platforms, license, and social links (see [Badges and trust](#badges-and-trust)).
  6. **Inline action and navigation strip**: `[Website](...) · [Docs](...) · [Quick start](#quick-start) · [Releases](...)` separated by `&nbsp;·&nbsp;` or `|` / `｜`.
  7. **Horizontal divider (`---`) and/or centered hero proof** (a representative screenshot, dark/light card, or demo capture).
- **Text-led engineering hero** (suited for minimal crates, agent skills, or focused utilities without a visual identity): lead with left-aligned `# Name`, a sharp summary, an optional single compact badge strip, and the primary route or side-by-side proof immediately below.

When centering in GitHub Markdown, observe GFM HTML block rules: inside `<div align="center">`, leave **blank lines** around Markdown blocks (`# Name`, `[![badge](...)](#)`, `[Link](#)`) so GitHub parses them as Markdown rather than literal text. Inside `<p align="center">` without blank lines, use explicit HTML tags (`<a>`, `<img>`, `<strong>`, `<em>`, `<sub>`, `<br>`).

Give one primary task visual priority, with a small set of descriptive secondary links such as Download, Try, Quick start, or Docs when those destinations exist. Place supporting evidence near the question it answers: a workflow preview for comprehension, a qualified comparison for differentiation, or compatibility limits for suitability. Sponsor, community, and translation links should leave that route easy to find while preserving existing commitments.

## Proof and assets

Use real repository assets or authorized captures showing a recognizable task. For a CLI, readable output may communicate better than a GIF. For AI/data work, include labels, units, and context with figures. For libraries, executable code and its result often provide the strongest demonstration.

Reuse the repository's asset convention; if none exists, `docs/assets/` is a reasonable home. Use descriptive filenames and relative links for local assets. Check asset reuse rights and strip private data from screenshots. Essential instructions must remain available as text. Give informative images meaningful alternative text.

Inspect images at practical GitHub widths and against light and dark backgrounds. Prefer opaque backgrounds or existing theme variants where transparency makes content disappear. Keep animations few and focused; a static preview linking to a longer recording often reads better. A diagram must describe implemented components, not proposed architecture disguised as current behavior.

Arrange multi-asset proofs cleanly so they fit standard desktop and narrow widths:

- **Single hero proof:** center a representative screenshot or `<picture>` card (`width="720"`–`"960"` or `100%`) directly under the hero links or first section.
- **Side-by-side pairs:** place two matching screenshots beside each other with `<p float="middle">` (`width="48%"`) or a two-column centered Markdown table (`| View A | View B |` / `| :---: | :---: |`) when titles belong above images.
- **Feature + media grids without empty headers:** use a headerless HTML `<table>` with two percentage cells (`<td width="50%" valign="middle">` or `width="40%"` / `width="60%"`) for alternating feature summaries and screenshots, 2×2 demo GIF grids, or paired comparison charts. Keep cells concise so narrow viewports remain legible.

## Navigation and Markdown

Use GitHub-compatible Markdown and modest supported HTML only where it improves the page. Do not depend on JavaScript, arbitrary CSS, or unsupported embeds. Name fenced-code languages; distinguish commands from their output and keep copyable commands free of shell prompt prefixes. State the working directory when it changes. Use `---` horizontal rules sparingly between major sections to separate distinct reading stages.

Use GitHub callout alerts (`> [!NOTE]`, `> [!IMPORTANT]`, `> [!TIP]`, `> [!WARNING]`) for high-signal prerequisites, breaking changes, or hosted-versus-local distinctions rather than burying them inside long paragraphs.

Use compact task links for a few destinations, a contents list for substantial in-page navigation, or a short documentation directory with descriptions for separate guides. Mark audience changes with clear headings or routes. Repeated choice fields such as platform, architecture, and release channel suit a compact table; exploratory topics and long explanations suit lists or sections.

Use descriptive link text. Link local files relative to the README and verify heading fragments. Preserve existing anchors referenced elsewhere or provide compatible targets when headings change. Add a manual contents list only when it helps readers navigate a substantial page.

## Badges and trust

Include badges only when their targets match a verified repository remote, workflow/branch, release, manifest package, license file, or active community channel. Omit unknown badge targets instead of filling placeholders or inventing social accounts.

Keep badge strips visually cohesive and easy to scan:

- **Match style and palette per row:** pick one Shields/Badgen style (`flat`, `flat-square`, `social`, or `for-the-badge`) and a unified color palette (e.g., monochrome `color=111111` or a single project accent hex) across each strip rather than mixing mismatched styles. Keep Markdown `[![...]](...)` badges space-separated on one line per row (or use raw HTML `<a href="..."><img ...></a>` inside `<p align="center">`) so narrow viewports wrap naturally without GFM line-break renderers inserting `<br>` stacks; use `&nbsp;` between prominent CTA buttons.
- **Tier status badges separately from large CTA buttons:**
  - **Status, availability & terms row (`flat`, `flat-square`, or `social`):**
    - **Stars** (`img.shields.io/github/stars/OWNER/REPO` or `?style=social`) → link to `/stargazers`
    - **Releases** (`img.shields.io/github/v/release/OWNER/REPO` or `badgen.net/github/release/OWNER/REPO`) → link to `/releases/latest`
    - **Package & downloads** (`npm/v`, `crates/v`, `pypi/v`, `npm/dt`, `crates/d`) → link to the registry entry
    - **Build/test status** (`actions/workflows/<file>/badge.svg?branch=<branch>`) → link to workflow runs
    - **Runtime/platform & coverage** (`go-mod/go-version`, `python`, `macOS | Windows | Linux`, or a real coverage report) → link to support policy or report
    - **License** (`img.shields.io/github/license/OWNER/REPO` or `badge/License-<SPDX>-<color>`) → link to `LICENSE`
  - **Social media & community placement:** place verified community links (Discord `img.shields.io/discord/<id>?logo=discord&logoColor=white`, X `img.shields.io/badge/X-%40handle-000000?logo=x&logoColor=white`, Matrix, Website, Docs) in one of three clean positions—inline in the hero status strip, as a second centered row of `style=for-the-badge` / custom SVG action buttons below the inline nav strip, or as a compact hero text line (`Follow [@handle](...)`) paired with a `## Community` section near the bottom.

Stars, downloads, and trending badges reflect repository attention or release activity; they are not evidence of correctness, security, or fitness. Link each badge to its actual destination (`/stargazers`, `/releases/latest`, registry, workflow, `LICENSE`, or invite).

## Detail placement

Summarize enough to help the next decision and link the rest. Common destinations are existing architecture docs, API references, benchmark reports, contribution guides, changelogs, security policies, and model/data documentation. Create supporting files only when the assignment needs them. Keep important limitations and costly prerequisites visible rather than hiding them in collapsible sections.

Use labeled `<details>` blocks for optional integrations, advanced examples, extra screenshot galleries, or historical context when they help selective reading. For multi-harness or multi-platform installs, pair an inline jump bar (`[Tool A](#install-a) · [Tool B](#install-b)`) with anchored `<details id="install-...">` blocks while keeping the primary recommended route expanded. Retain existing translation routes compactly; offer language links only for available translations.

## License and closing blocks

Scale the `## License` section to the project's actual terms rather than repeating boilerplate:

- **Standard permissive licenses (`MIT`, `Apache-2.0`, `BSD`):** state the license name and link `[LICENSE](LICENSE)` (plus copyright or `NOTICE` when present).
- **Copyleft, source-available, or dual-use licenses (`AGPL-3.0`, `ELv2`, dual licenses):** add a plain-language summary of reserved rights or a compact `Use Case | Allowed?` compatibility table grounded in the actual `LICENSE` file and documented maintainer terms.
- **Mixed-asset or third-party terms:** explicitly cite separate licenses for bundled fonts, example artwork, models, or `THIRD_PARTY.md` notices.

When supported by verified repository facts and appropriate for a public open-source project (skip on small private utilities or targeted edits), organize closing sections cleanly:

- **`## Community` / `## Support`:** verified Discord, X/Twitter, GitHub Discussions, issue links, or documented contact channels.
- **`## Contributing`:** link `CONTRIBUTING.md` alongside the short local test/check commands.
- **`## Contributors` / `## Thanks`:** link `/graphs/contributors` (or `contrib.rocks/image?repo=OWNER/REPO` for multi-contributor public repositories) and retain upstream acknowledgments or prior art.
- **`## Sponsors`:** theme-aware `<picture>` sponsor logos or sponsor badges only when real sponsors exist.
- **`## Star History`:** optional closing block for public GitHub repositories using a theme-aware `<picture>` (`api.star-history.com/chart?repos=OWNER/REPO&type=Date&theme=dark` with light fallback).
- **Centered mini-footer:** finish long landing pages with `---` and a compact `<div align="center">` closing line plus verified action links such as `[Report Bug](.../issues) · [Request Feature](.../issues)` or site/docs links.
