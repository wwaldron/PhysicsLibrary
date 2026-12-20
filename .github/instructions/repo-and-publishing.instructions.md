---
applyTo: ".github/**,.gitignore,.obsidian/**,_Templates/**"
---

# Repository, Templates, CI, and Publishing

In these instructions, **K-Plex** means the software stored at https://github.com/zsviczian/KPlex.

## Git and `.obsidian`

- `.gitignore` ignores everything under `.obsidian/` except `app.json`, `core-plugins.json`, `community-plugins.json`, and `plugins/k-plex/data.json`. Do not widen that list without a reason.
- `appearance.json`, `workspace.json`, and other plugin settings are personal and stay untracked. Do not commit plugin `main.js` files.
- `community-plugins.json` lists the author's full plugin set. Do not trim it. Students install K-Plex and Excalidraw themselves.
- Commit messages are short and imperative. Prefer commits grouped by topic.

## Templates (`_Templates/`)

Templater templates live in `_Templates/`, one per content folder:

| Template | Creates in | `Note type` |
|---|---|---|
| `Map.md` | `00-Maps/` | `course` or `unit` (prompted) |
| `Concept.md` | `01-Concepts/` | `concept` or `law` (prompted) |
| `Derivation.md` | `02-Derivations/` | `derivation` |
| `Regime.md` | `03-Models-Regimes/` | `regime` |
| `Misconception.md` | `04-Misconceptions/` | `misconception` |
| `Worked Example.md` | `05-WorkedExamples/` | `example` |
| `Problem.md` | `06-Problems/` | `problem` |
| `Math Tool.md` | `07-Math-Tools/` | `math-tool` |
| `Reference.md` | `08-Reference/` | `reference` (equation sheet, constants, glossary, image credits) |

The Excalidraw figure template is separate. Except for `Concept.md`, the note templates prompt for the title (when the note is still "Untitled"), level, courses, aliases, and the required relationship (`parent`, or `proves` for derivations). They also offer a menu of optional relationships and fill only the ones chosen, picking targets from existing notes (or typing a new placeholder name).

Each template includes a section skeleton with `TODO:` markers and a plain-text Navigation section, and moves the note to its folder (creating the folder if needed). Templates contain no personal paths or secrets.

`Concept.md` is an exception: it prompts only for the title when needed and the note type. Its empty `parent` must be filled in manually, along with the corresponding Navigation link, before the note is published. Add other metadata, relationships, and figures manually as needed.

The other templates share a prompt code block, with only the `cfg` object differing (Map and Reference are slight variants); keep shared changes in sync among them. The templates have not yet been run in Obsidian (pending pilot).

When the schema changes, update the templates, the instruction files, and (once present) the CI validators together.

## CI (planned GitHub Actions)

Checks to implement, in roughly this order:

1. Markdown lint and front-matter validation, with required properties by `type`.
2. Every concept has a `parent`, and `parent` chains contain no cycles.
3. Relationship property names are from the allowed list.
4. Every note has one `type/*` tag and one `status/*` tag.
5. No broken wikilinks or orphan notes, and no skipped heading levels.
6. Every embedded figure has alt text, and every drawing has `alt` front matter.
7. After the export pilot, run axe-core or pa11y over the exported HTML.

Prefer clear failure messages that name the file and rule. CI should block publishing, not commits.

## Publishing

- Use K-Plex's **Publish static site**, or **Export offline HTML** for a single file. Exports are read-only.
- Exporting into a folder that has its own `.git` preserves that `.git`. A separate site repo (for example on GitHub Pages) can receive the export.
- Prefer bundling the K-Plex web runtime over loading it from jsDelivr, for stability and student privacy.
- Verify what the faculty server allows (JavaScript, file types) before relying on the export.
- Only `status/published` notes go to students.

## Pilot status

K-Plex is new, so the export has not yet been verified for MathJax/MathML, alt-text carry-through, and keyboard/screen-reader navigation. Until that pilot is done, state these as assumptions and do not claim they work.
