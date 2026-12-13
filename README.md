<div align="center">

<img src="assets/logo.svg" alt="README Pro violet document with gold sparkles" width="96" height="96" />

# README Pro

**An open-standard agent skill (`SKILL.md`) that turns a repository into a clear, credible, and polished project README.**

[![GitHub stars](https://img.shields.io/github/stars/eni-akin/readme_pro?style=flat-square&color=6D28D9)](https://github.com/eni-akin/readme_pro/stargazers) [![Latest release](https://img.shields.io/github/v/release/eni-akin/readme_pro?style=flat-square&color=6D28D9)](https://github.com/eni-akin/readme_pro/releases/latest) [![License: MIT](https://img.shields.io/badge/license-MIT-6D28D9?style=flat-square)](LICENSE) [![GitHub Issues](https://img.shields.io/github/issues/eni-akin/readme_pro?style=flat-square&color=6D28D9)](https://github.com/eni-akin/readme_pro/issues)

[Install](#install) &nbsp;·&nbsp; [Use it](#use-it) &nbsp;·&nbsp; [Examples](examples/before-after.md) &nbsp;·&nbsp; [Skill instructions](skills/readme-pro/SKILL.md) &nbsp;·&nbsp; [Releases](https://github.com/eni-akin/readme_pro/releases/latest)

</div>

---

Compatible with coding agents that support the Agent Skills format—including Codex, Claude Code, Antigravity, and OpenCode—README Pro helps an agent inspect what the project actually does, choose a structure for its readers, show useful proof, and document a path to the first working result. It supports creating a README, improving an existing one, and reviewing one without edits.

## What it brings to the page

- A specific explanation of the project and its value.
- Examples, screenshots, demos, or results that demonstrate real behavior.
- Setup and usage instructions checked against repository files and, when feasible, execution.
- Content priorities for applications, CLIs, libraries, APIs, AI/ML, data analysis, educational projects, and monorepos.
- Consistent formatting, useful navigation, accessible assets, and relevant badges.
- Honest limitations and a clear account of anything the agent could not verify.

The skill adapts the layout to the project and audience. It preserves useful existing content, attribution, and the project's voice. It never treats missing evidence as permission to invent a feature or result.

## Install

### Portable skill installation (all Agent Skills hosts)

The core skill under `skills/readme-pro/` is plain Markdown with `name` and `description` frontmatter (`SKILL.md`) plus relative reference files. No API key, external service, or runtime package is required by the skill itself.

Clone the repository and copy `skills/readme-pro/` into your agent's user or project skills directory (on macOS/Linux, `~/.agents/skills/` works as a shared user directory and `.agents/skills/` works at repository level):

```sh
git clone https://github.com/eni-akin/readme_pro.git
mkdir -p ~/.agents/skills
cp -R readme_pro/skills/readme-pro ~/.agents/skills/
```

Retain the bundled `references/`, `agents/`, and `LICENSE` files inside `readme-pro/`, and preserve any existing local customizations before copying. Install either via a portable copy or via the Codex plugin below—not both—to avoid duplicate skill discovery.

| Host | User skills directory | Verification status |
| --- | --- | --- |
| **Codex** | `~/.agents/skills/` or `~/.codex/skills/` | Runtime-verified (Codex CLI 0.159.0) |
| **Antigravity** | `~/.gemini/config/skills/` or `~/.gemini/antigravity/skills/` | Format-compatible (not separately runtime-tested here) |
| **Claude Code** | `~/.claude/skills/` | Format-compatible (not separately runtime-tested here) |
| **OpenCode** | `~/.config/opencode/skills/` | Format-compatible (not separately runtime-tested here) |

Other Agent Skills–compatible hosts can copy `skills/readme-pro/` into their documented skills path; invocation syntax and discovery vary by host.

<a id="codex"></a>

### Codex plugin (verified)

If you use Codex, you can install directly from this repository's Codex marketplace instead of copying manually:

```sh
codex plugin marketplace add eni-akin/readme_pro
codex plugin add readme-pro@eni-akin
```

Start a new Codex chat and ask it to use README Pro. Plugin registration and installation are tested with Codex CLI 0.159.0. No publisher account, API key, or server is required by the plugin; Codex itself requires its normal account and permissions.

To update an existing GitHub marketplace installation, refresh the marketplace and start a new Codex chat:

```sh
codex plugin marketplace upgrade eni-akin
```

The explicit upgrade from 0.1.0 to 0.1.1 was verified in isolated Codex state. Download versioned ZIPs and checksums from [GitHub Releases](https://github.com/eni-akin/readme_pro/releases/latest).

> [!NOTE]
> Plugin packaging currently targets the GitHub-backed Codex marketplace only. Submission to the official OpenAI directory is **deferred** at the maintainer's request; README Pro is not listed or approved there, and there is no scheduled directory submission. See the [release guide](docs/releasing.md).

## Use it

Ask your coding agent to invoke the skill on a repository:

```text
Use the readme-pro skill to create a README for this repository.
```

```text
Use the readme-pro skill to improve this README for developers evaluating the library.
Preserve our existing branding and contribution links.
```

```text
Use the readme-pro skill to review README.md without editing files.
Focus on setup accuracy and unsupported claims.
```

```text
Use the readme-pro skill to improve only the quick start. Leave the rest of the README as it is.
```

Depending on your host, the agent selects the skill automatically on matching requests or via explicit invocation—for example, `$readme-pro` in Codex or `/readme-pro` in slash-command hosts. You can specify the reader, documentation language, tone, or files in scope; otherwise the agent infers sensible choices from the repository.

## What to expect

The agent inspects relevant source, manifests, examples, tests, documentation, and assets. It selects content for the project type, writes within your requested scope, then checks facts, commands, links, and presentation. Its handoff identifies changed files, verification results, and remaining gaps.

Some checks depend on the host environment. Without a renderer, browser, credentials, or required hardware, the agent should state that limitation. It should ask for an essential missing fact, omit an unsupported optional claim, or suggest a useful missing capture. A README request does not authorize publishing, changing repository settings, or altering application behavior.

## Package layout

```text
skills/readme-pro/
├── SKILL.md
├── LICENSE
├── agents/openai.yaml
└── references/
    ├── project-types.md
    ├── presentation.md
    └── verification.md
```

`SKILL.md` holds the core Agent Skills workflow and works across compatible hosts without runtime scripts, external services, or visual templates. `references/` supplies project-type priorities, presentation decisions, and verification criteria; `agents/openai.yaml` provides optional Codex UI metadata. At the repository root, `plugin.json`, `.agents/plugins/marketplace.json`, [brand assets](assets/README.md), and release tooling supply optional Codex marketplace packaging.

## Development and contributions

See [the evaluation guide](docs/evaluation.md) for realistic acceptance cases. Improvements should address observed output problems, keep the entry point concise, and put conditional detail in the relevant reference. Include the request, minimal repository context, observed failure, and evidence that a proposed change fixes it. Remove secrets before sharing fixtures or outputs.

This repository contains the skill source; packaging does not itself establish that every agent or project has been tested. See [validation results](docs/validation.md) for the checks actually performed.

For release development, use Python 3.10 or newer and install the development-only YAML parser:

```sh
python3 -m pip install -r requirements-dev.txt
python3 -m unittest discover -s tests -v
python3 scripts/package_release.py
```

The last command validates metadata, builds a curated ZIP in `dist/`, checks an extracted copy, and writes a SHA-256 file. It refuses to overwrite an existing archive. The development dependency is not bundled in the plugin.

## Support and privacy

Use [GitHub Issues](https://github.com/eni-akin/readme_pro/issues) for sanitized questions or bug reports. Read the [privacy information](docs/privacy.md) and [terms](docs/terms.md). Do not post credentials or private repository content in public issues.

## Design references

The editorial direction draws on the [README research supplied by the author](https://chatgpt.com/share/6ae4f7ff-53bc-83e8-9a7d-798f5d06c1f0): help readers understand, evaluate, and try the project. The guidance is adapted into decisions rather than copied into a universal template. See [reference notes](docs/references.md) for further examples.

## License

[MIT](LICENSE) — copyright 2026 Eniola Akinpelumi.

---

<div align="center">

**README Pro — grounded, clear, and deliberate project READMEs.**

[Report Bug](https://github.com/eni-akin/readme_pro/issues) · [Request Feature](https://github.com/eni-akin/readme_pro/issues) · [Releases](https://github.com/eni-akin/readme_pro/releases/latest)

</div>
