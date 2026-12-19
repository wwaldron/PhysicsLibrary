---
applyTo: ".github/**,.gitignore,.obsidian/**,_Templates/**"
---

# Repository, Templates, CI, and Publishing

## Git and `.obsidian`

- `.gitignore` ignores everything under `.obsidian/` except `app.json`, `core-plugins.json`, `community-plugins.json`, and `plugins/k-plex/data.json`. Do not widen that list without a reason.
- `appearance.json`, `workspace.json`, and other plugin settings are personal and stay untracked. Do not commit plugin `main.js` files.
- `community-plugins.json` lists the author's full plugin set. Do not trim it. Students install K-Plex and Excalidraw themselves.
- Commit messages are short and imperative. Prefer commits grouped by topic.

## Templates (`_Templates/`)

Templater templates exist (or should exist) for: concept, derivation, regime, misconception, example, problem, math-tool, course/unit, and Excalidraw figure. Each template:

- creates the standard front matter from the ontology instructions, including the single `type/*` tag and `status/draft`
- includes the section skeleton for its type
- contains no personal paths or secrets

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
