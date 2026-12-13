# Verification before delivery

Use checks proportional to the requested edit. A wording change does not require installing the project. A new quick start needs stronger evidence. Record performed checks separately from suggestions and blocked checks.

## Facts and integrity

- Trace material capability, status, compatibility, ownership, license (including copyleft summaries and per-asset attributions), social channels, and metric claims to implementation, authoritative project files, or explicit user statements.
- Compare advertised commands against manifests, public exports, help, examples, and tests as applicable. Check names, flags, working directories, configuration names, and startup order.
- Compare opening claims, displayed counts, version/platform tables, badge labels, screenshots, and linked documentation for agreement, including collapsed content. Qualify differences in scope or date; a differing lower bound or old URL alone does not establish a false claim or broken link.
- Ensure existing user work, useful warnings, attribution, and necessary links survive the edit.
- Use placeholders for secrets and synthetic example data. Check changed prose, URLs, logs, and images for exposed private data.

## First result

When safe and feasible, run the documented minimal path in a clean temporary checkout/environment, including one useful operation and its expected outcome. Inspect scripts first. A successful command in an already prepared environment does not establish a fresh-clone setup.

If execution needs unavailable hardware, credentials, downloads, paid services, or permission, verify the available sources and state exactly what remains untested. Do not invent expected output; use actual output, existing fixtures, or clearly identified illustrative output. Numerical results need enough context to be interpreted and, when claimed reproducible, an actual reproduction route.

## Links and presentation

- Resolve every added or changed relative file/image path (including `<picture>` light/dark `srcset` paths) from the document's directory and check heading fragments.
- Check external links when network access is available; distinguish a responding URL from a tested demo or authenticated service. Otherwise report them as unverified.
- Check heading nesting, blank lines around Markdown inside `<div align="center">` containers, code fences, HTML/Markdown table readability, navigation, cohesive badge styles and inline row rendering (no unintended vertical `<br>` stacks), and image alt text.
- Inspect a GitHub-compatible rendered preview when available at normal reading width and a narrow viewport, including theme-sensitive graphics in light/dark views. Check wrapping of badge/action rows, table readability, and whether stacked branding or media delays the primary task. Report source-only review and any unavailable viewport/theme checks.
- Remove scaffold text, empty headings, broken placeholders, duplicated material, and unsupported promotional claims. Credential placeholders inside instructions are intentional and should remain clearly labeled.

## Reader acceptance

The opening explains the purpose and intended use. Evidence demonstrates something the project actually does. The recommended path identifies prerequisites and a recognizable success state. Important limits and attribution are accurate. Deeper material has useful links. The page feels like this project rather than a generic checklist.

Finish with the actual verification results and unresolved limits. For review-only requests, prioritize actionable findings with locations and evidence; keep the repository unchanged.
