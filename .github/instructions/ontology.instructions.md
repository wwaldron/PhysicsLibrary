---
applyTo: "**/*.md"
---

# K-Plex Ontology and Front Matter

In these instructions, **K-Plex** means the software stored at https://github.com/zsviczian/KPlex.

K-Plex reads relationships from YAML properties (and Dataview-style `key:: value` body fields). Source Markdown files are the source of truth.

## Relationship properties

The source of truth is `hierarchy` in `.obsidian/plugins/k-plex/data.json`. Each K-Plex Compass direction accepts several property names (aliases). The canonical key is the default; use an alias when it reads more naturally as physics. If the config and this file disagree, the config wins; update this file.

| Compass direction | Canonical key | Aliases (same direction) | Use for |
|---|---|---|---|
| North (parent) | `parent` | `source`, `derived_from`, `proves`, `target_concept`, `origin`, `inception` | Broader law, framework, or unit hub; the law a derivation establishes |
| South (child) | `child` | `leads to`, `derives`, `yields`, `lemma`, `approximation` | Special cases, applications, results, derivation steps, approximations |
| West (left friend) | `friend` | `similar`, `supports`, `math_tool` | Analogies, dualities, required math tools |
| East (right friend) | `challenger` | `opposes`, `misconception`, `counterexample`, `assumption` | Misconceptions, counterexamples, hidden assumptions, validity limits |
| Previous | `previous` | `Before`, `warmup`, `lower_fidelity` | Earlier step, warm-up, simpler model |
| Next | `next` | `After`, `reduces_to`, `higher_fidelity` | Later step, correspondence limit, refinement |

Paired fields (`parent/child`, `up/down`, `previous/next`, `Before/After`, `derives/derived_from`, `lower_fidelity/higher_fidelity`) are configured so one note authors the link and K-Plex shows the inverse on the other note.

Per-type keys (prefer these):

- **Concept:** `parent`, `source`/`derived_from`, `yields`, `leads to`, `math_tool`, `similar`/`supports`, `misconception`, `counterexample`, `warmup`, `previous`/`next`, `reduces_to`.
- **Derivation:** `proves`/`target_concept` (the law), `derived_from`/`derives` (chain), `lemma`, `math_tool`, `assumption`, `previous`/`next`.
- **Regime/model:** `parent`, `approximation`, `similar`, `assumption`, `counterexample`, `lower_fidelity`/`higher_fidelity`.
- **Misconception:** `parent` or `target_concept` (concept it distorts), `similar` (confused-with), `challenger` (concept or regime note that resolves it).

Rules:

- Write values as wikilinks in YAML lists: `parent: ["[[Electrostatics]]"]`.
- **Author each relationship on one note.** Do not hand-write the inverse (`alsoWriteInverseOntology` is configured in K-Plex). Never write both `derives` on A and `derived_from` on B for the same link.
- **Every concept has at least one `parent`.** Controlled circularity is allowed: cycles are fine in friend, challenger, and aliased north/south keys (for example `derived_from` / `yields` between two laws), for genuine dualities, reciprocity, or concept-misconception pairs. Keep the canonical `parent` chain acyclic and ending at a course or unit map, so there is always an exit ramp.
- No self-loops. Do not link a note to itself in any key. Do not use A → A or two-note loops in `previous`/`next`, which are for step-by-step reading order.
- Different depths of one concept: `Concept (Advanced)` has `parent: ["[[Concept]]"]` and `warmup: ["[[Concept]]"]`.
- Course maps link to whichever depth applies to that course.
- Put prerequisites in `warmup` (concepts) or `math_tool` (math), not only in body prose. Math tool links go to notes in `07-Math-Tools/` when it exists.
- When a note has about 8 or more relationships, use the lens presets below rather than dropping links.

## Standard properties

```yaml
---
tags:
  - type/concept
  - course/up2
  - status/draft
Note type: concept
parent:
  - "[[Parent Note]]"
warmup: []
math_tool: []
similar: []
level: intro        # intro | intermediate | advanced
courses: [UP2]
aliases: []
---
```

- Exactly **one `type/*` tag per note**, matching the `Note type` property (K-Plex uses it for icon/label styling). Types: `concept`, `law`, `derivation`, `regime`, `misconception`, `example`, `problem`, `math-tool`, `reference`, `course`, `unit`.
- Course tags: `course/up1`, `course/up2`, `course/em400` (extend as courses are added; keep the prefix).
- Status tags: `status/stub`, `status/draft`, `status/published`. Only `status/published` notes are meant for the student export.
- Accessibility triage tags: `a11y/needs-alt`, `a11y/needs-longdesc`, `a11y/needs-captions`.
- Keep the tag namespaces flat and prefixed. Do not create ad-hoc topic tags; topic is expressed through `parent`.
- A figure shown as a node thumbnail uses K-Plex's `thumbnail:: [[image]]` field.

## Display style (K-Plex)

Compass is the default student view. K-Plex's graph canvas is not enough for navigation by itself. Every note must also contain plain-text links in its body (see the accessibility instructions).

The selected K-Plex theme, **Physics note types (light)**, uses nine light-mode color families and text prefixes. The styles read `Note type`, not the note's folder; untyped notes keep the default appearance.

| Note type | Node prefix | Category |
|---|---|---|
| `course`, `unit` | Map | Maps |
| `concept`, `law` | Concept | Concepts and laws |
| `derivation` | Derivation | Derivations |
| `regime` | Regime | Models and regimes |
| `misconception` | Misconception | Misconceptions |
| `example` | Example | Worked examples |
| `problem` | Problem | Problems |
| `math-tool` | Math tool | Math tools |
| `reference` | Reference | Reference |

Prefixes provide a non-color cue; check the graph in light mode and do not assume the fixed colors are suitable for dark mode. K-Plex export accessibility remains pending pilot.

## Graph lenses (pending pilot)

Lenses live in `graphLenses` in `data.json` (tracked; edit deliberately). A lens has a scope (`node` or `edge`), a mode (`include`, `exclude`, `style`), and an expression. Useful fields: `file.hasTag("x")`, `file.inFolder("x")`, `edge.role` (`parent`, `child`, `left`, `right`, `previous`, `next`, `sibling`), and `edge.definition.equals("key")`. Prefer `edge.role` over listing aliases, so new aliases are covered automatically.

Limits: a lens cannot cap hops (use the global `graphDepth`, currently 1), and it cannot dim. "Soften" means thin, gray, dotted edges. Meaning must never rely on color alone: emphasis also changes stroke style and width, and shows labels.

| Preset (toggle these lenses together) | Audience | Effect |
|---|---|---|
| Always on: `Hide stubs`, `Core Spine` | First-time readers | Hides `status/stub` notes. Parent, child, previous, and next edges stay at normal weight. Friend and challenger edges become thin dotted gray. |
| Trap Radar (`radar-traps`, `radar-hide-sequence`) | Exam review | Challenger edges become thick, dashed, red, and labeled. Previous and next edges are hidden. |
| Derivation Bridge (`bridge-derivation-math`, `bridge-hide-traps`) | Students stuck on proofs or calculus | `proves`, `target_concept`, `derived_from`, `derives`, `lemma`, and `math_tool` edges become thick, solid, blue, and labeled. Challengers are hidden. |
| Dualities and Limits (`dualities-limits`, `dualities-hide-examples`) | Synthesis weeks | Friend edges, `reduces_to`, and the fidelity links become thick, solid, purple, and labeled. Worked examples are hidden. |
| Full Web | Explorers | Turn off every lens except `Hide stubs`. |

Rules:

- Never hide `00-Maps/`. Course and unit maps are the exit ramp from any loop.
- Pin only hub maps, never leaf notes.
- Color by note type, not by course. Use course tags as filters. Style by note type only with text labels or icons too.
- Each lens preset needs a one-line caption on the faculty page ("what this view answers"), for example: Core Spine = syllabus order; Trap Radar = why formulas fail.
- Combination rules (from K-Plex's portable preset docs): `include` lenses union, `exclude` lenses subtract, and `style` lenses layer on matching items. Keep a style lens later in the list than any style lens it should override (for example `radar-traps` after `core-spine`). Verify the layering order in the pilot.
- A lens has no portable `enabled` flag; imports always start disabled. Lens ids start with a letter or digit and are at most 48 characters. Style widths are 0.5 to 8. Valid edge roles are `parent`, `child`, `left`, `right`, `previous`, `next`, `sibling`; do not invent others.
- `file.inFolder` is a private path selector. Exporting such a lens needs the explicit privacy acknowledgement. Custom `this.*` properties do not work in standalone lenses.
