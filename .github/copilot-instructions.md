# Physics Library: Repository Instructions

This repository is an Obsidian vault that works as a class "Wikipedia" for undergraduate physics students (University Physics 1 and up). Dr. Will Waldron is the sole author. Students read it as a static site exported with the K-Plex plugin (faculty webpage), or by cloning this repo into Obsidian.

When these instructions refer to **K-Plex**, they mean the software stored at https://github.com/zsviczian/KPlex.

Detailed rules are in `.github/instructions/*.instructions.md`. Read the one matching the files you edit.

## Principles

1. **Atomic notes.** One idea per note, about one screen. Split rather than grow. The vault supplements a textbook; it does not replace one.
2. **Structure lives in the ontology, not folders.** Folders say what *kind* of note it is. K-Plex relationship properties say where it fits.
3. **Original content only.** Do not copy textbook text or graphics, and do not use lecture slides. Describe figures to be drawn in Excalidraw instead of embedding third-party images. The repo is licensed CC BY-SA 4.0 (`LICENSE.txt`).
4. **Accessibility is a requirement (WCAG 2.1 AA).** Required alt text, accessible math, no color-only meaning, a proper heading hierarchy.
5. **Reuse concept notes across courses.** Different depths of one idea are separate linked notes, for example `Current Density` and `Current Density (Advanced)`.

## Folder layout

| Folder | Contents |
|---|---|
| `00-Maps/` | Course maps and unit hubs (`#type/course`, `#type/unit`) |
| `00 - What is Physics/` | Existing intro notes on the nature of physics |
| `01-Concepts/` | Atomic concept and law notes |
| `02-Derivations/` | Step-by-step derivations |
| `03-Models-Regimes/` | Idealizations, approximations, validity limits |
| `04-Misconceptions/` | Common errors (K-Plex Challenger targets) |
| `05-WorkedExamples/` | Short canonical worked examples |
| `Assets/` | Excalidraw drawings, images, video (`Assets/Excalidraw/`, `Assets/Images/`, `Assets/Video/`) |
| `_Templates/` | Templater templates |

Planned but not yet created: `06-Problems/`, `07-Math-Tools/`, `08-Reference/` (equation sheet, constants, glossary, image credits), `_Admin/` (style guide). Create them when first needed, and update this table.

Filenames: Title Case, no special characters that break URLs. `Home.md` is the entry point.

## Tooling

- **Obsidian** is the primary authoring environment. Plugins: K-Plex (primary navigator and static export), Excalidraw (+ Extras), Templater, Linter, Tag Wrangler, Git.
- **Dataview and Meta-Bind are author-only.** Do not use them on student-facing pages, because they are not guaranteed to render in the K-Plex export.
- **VS Code** is for batch edits, front-matter normalization, link checks, and diff review.
- `.obsidian/` is mostly gitignored. Only `app.json`, `core-plugins.json`, `community-plugins.json`, and `plugins/k-plex/data.json` are tracked. Do not edit or commit anything else in `.obsidian/`, and treat committed `data.json` changes as deliberate configuration.

## Working rules for agents

- Make surgical edits. Do not rename or move notes without being asked, because links and published URLs depend on filenames.
- Preserve existing front matter and relationships. Never remove a `parent`.
- Do not invent physics. If unsure of a value, formula, or derivation, say so. Prefer SI units, state conventions, and define every variable.
- If a rule here conflicts with the user's request, follow the request and mention the conflict.
- Items still pending the K-Plex export pilot are marked "(pending pilot)" in the instruction files. Do not treat them as verified.
