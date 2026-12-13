# README Pro 0.2.0 release validation

Validated December 12, 2026 with Codex CLI 0.159.0 and PyYAML 6.0.4. The layout improvements and cross-agent updates were merged into `main` at `0fdc395`, and version `0.2.0` plus `PyYAML>=6.0.4,<7` were prepared at `046d18f`.

## Changes and checks

- Updated `skills/readme-pro/` with centered hero sequence guidance (character/icon above title, `<div align="center">` blank-line rule, `<picture>` dark/light variants, inline action strip), cohesive stars/releases/license/social badge placement, media grids, callouts, scaled license presentations, optional public OSS closing blocks, and an **Agent skill or plugin** profile.
- Updated `README.md`, `plugin.json`, `docs/privacy.md`, and `docs/terms.md` for cross-agent Agent Skills (`SKILL.md`) compatibility while preserving Codex marketplace packaging and validation.
- Updated `requirements-dev.txt` to `PyYAML>=6.0.4,<7` (Python 3.10 or newer).
- Both packaging unit tests in `tests/test_package_release.py` passed (`2 tests` OK).
- `scripts/package_release.py` validated `plugin.json`, `skills/readme-pro/` frontmatter and relative reference links, `LICENSE` parity, the 1024 × 1024 PNG icon, ZIP inventory and CRC, and extracted byte equality against the source repository.
- In an isolated Codex CLI `0.159.0` profile with `0.1.1` installed from `https://github.com/eni-akin/readme_pro.git`, `codex plugin marketplace upgrade eni-akin --json` upgraded to `0.2.0` with zero errors (`installed: true`, `enabled: true`).
- A fresh isolated Codex CLI `0.159.0` installation (`codex plugin marketplace add eni-akin/readme_pro` + `codex plugin add readme-pro@eni-akin`) installed `0.2.0`, and all 9 installed plugin files matched repository bytes.
- Desktop (`1440 × 1200`) and mobile (`390 × 844`) browser checks on GitHub `/markdown` GFM output for `README.md` confirmed zero horizontal overflow, loaded hero/badge images, inline horizontal badge alignment, and `#user-content-codex` anchor preservation.

## Artifact

File: `readme-pro-0.2.0.zip`

SHA-256:

```text
9c60879994b12fe285e41e3164db3775d322d56111421ba6eb85423673e01c6d
```

The plugin ZIP contains `plugin.json`, `LICENSE`, `assets/icon.png`, and the complete `skills/readme-pro/` directory. Published `0.1.0` and `0.1.1` archives and checksums remain preserved.

## Limits

- The behavioral six-case and research-contrast evaluation suite was not re-run across the new `0.2.0` instruction updates; see the [0.1.0 record](release-validation.md) for the initial six-case behavioral baseline.
- Automatic Codex plugin update timing and live non-Codex agent installations (Claude Code, Antigravity, OpenCode) were not tested.
- Official OpenAI directory submission remains deferred: this GitHub release does not constitute an OpenAI directory submission, approval, or publication.
