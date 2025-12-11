# Copilot Instructions for "handbook"

These instructions guide AI coding agents working in this repository to be immediately productive. Focus on the repo’s documentation-first approach and the VS Code tooling section.

## Big Picture
- **Purpose:** Developer handbook with curated docs and utilities. Primary content is Markdown; no app build or runtime.
- **Structure:**
  - Root docs: `README.md`, `CHANGELOG.md`
  - VS Code tooling: `tools-and-utils/vscode/` with subfolders:
    - `extensions/` — extension-specific docs (e.g., `storm-search.md` + index `README.md`)
    - Planned: `settings/`, `shortcuts/` (referenced but may be absent yet)
- **Branching:** Current work-in-progress branch `add/storm-search-extension` adds/updates VS Code extension docs.

## Authoring Conventions
- **Language:** Russian across all docs. Keep Russian labels and phrasing.
- **Style:**
  - Use emoji-prefixed headings (e.g., `# 🧩 Расширения VS Code`, `# ⚡ Storm Search`).
  - Provide a brief description section, a contents section, and deep links.
  - End docs with a metadata footer: `Последнее обновление: YYYY-MM-DD` (ISO date) or include version/status lines, matching existing examples.
- **Links:** Prefer relative links within `tools-and-utils/vscode/**`. Cross-links between index pages (`extensions/README.md`) and detail pages (`storm-search.md`) should be present both ways.
- **Examples:** Include concrete usage examples and keybindings blocks formatted in fenced code blocks.

## VS Code Extensions Docs Pattern
- **Index page:** `tools-and-utils/vscode/extensions/README.md`
  - Lists extensions with short description, links to detail pages, Marketplace, and GitHub.
  - Contains a "Последнее обновление" footer.
- **Detail page:** `tools-and-utils/vscode/extensions/<name>.md` (e.g., `storm-search.md`)
  - Sections: Overview, capabilities, installation (CLI and UI), quick start (hotkeys), navigation, keybindings, examples, recommended settings (`settings.json`, `keybindings.json`), best practices, troubleshooting, related links.
  - Use tables and fenced blocks for hotkeys and settings.
  - Include metadata: publisher, extension ID, version range, license, links, language.

## Workflows
- **Add new extension docs:**
  - Create `tools-and-utils/vscode/extensions/<slug>.md` following `storm-search.md` structure.
  - Update `tools-and-utils/vscode/extensions/README.md` to add the extension to the list with:
    - Name + emoji, 1–2 line description
    - Links: `./<slug>.md`, Marketplace, GitHub
    - Quick-start hotkey summary
  - Update `tools-and-utils/vscode/README.md` if adding a featured extension under "Рекомендуемые расширения".
- **Metadata updates:** When editing docs, update the footer date line and version fields if applicable.
- **Cross-links:** Ensure back-links from detail pages to index pages and shortcuts docs remain valid; fix or create stubs if a referenced file is missing.

## Patterns and Examples
- **Footer pattern:**
  - Index pages: `**Последнее обновление:** YYYY-MM-DD`
  - Detail pages: include version + date + status lines:
    - `Документация для версии: X.Y.Z+`  
    - `Последнее обновление: YYYY-MM-DD`  
    - `Статус: ✅ Активно поддерживается`
- **Hotkeys blocks:** Use simple fenced code blocks listing key → action, mirroring `storm-search.md`.
- **Settings snippets:** JSON blocks for `settings.json` and `keybindings.json` with realistic defaults (exclude patterns, max results, etc.).

## Integrations & External Dependencies
- **Marketplace/GitHub:** Link to VS Code Marketplace and repo for each extension. Verify IDs (e.g., `Benxlabs.storm-search`).
- **CLI commands:** Provide `code --install-extension <publisher.extension>` in fenced bash blocks; add `ext install <publisher.extension>` for VS Code terminal.

## Quality Bar
- Keep docs concise, scannable, and consistent with emoji headings and Russian text.
- Prefer actionable content over generic advice; ground examples in this repo’s style.
- Validate internal links and referenced files. If a link target is missing (e.g., `shortcuts/README.md`), either create a placeholder or adjust the link.

## Key Files
- `tools-and-utils/vscode/README.md` — overview and featured extensions
- `tools-and-utils/vscode/extensions/README.md` — index of extensions
- `tools-and-utils/vscode/extensions/storm-search.md` — canonical detail page example
- `README.md` — root-level placeholder; expand only if needed

---

If any conventions are unclear or if you want me to add stubs for missing referenced files (e.g., `tools-and-utils/vscode/shortcuts/README.md`), tell me and I’ll update them to keep links consistent.