---
applyTo: "**/*.md"
---

# K-Plex Ontology and Front Matter

K-Plex reads relationships from YAML properties (and Dataview-style `key:: value` body fields). Source Markdown files are the source of truth.

## Relationship properties

| K-Plex role | Property | Meaning in physics |
|---|---|---|
| Parent | `parent` | Broader law, framework, or unit hub; the note's place in the hierarchy |
| Child | (derived) | Special case, application, or advanced treatment |
| Friend | `related` | Lateral "see also" links |
| Previous | `requires` | Prerequisites, including math tools |
| Next | `leads to` | What this idea enables |
| Previous / Next | `derived from` / `derives` | Derivation chains |
| Challenger | `misconception of`, `limit of` | Common errors and validity limits |

The `leads to` / `requires` and `derives` / `derived from` pairs are configured as paired fields in K-Plex, so each relationship is authored on one note only.

Rules:

- Write values as wikilinks in YAML lists: `parent: ["[[Electrostatics]]"]`.
- **Author each relationship on one note** (usually the child). Do not hand-write the inverse.
- **Every concept has at least one `parent`.** The `parent` graph must be acyclic. Cycles are allowed in `related`, `requires`, and the other relationships.
- Different depths of one concept: `Concept (Advanced)` has `parent: ["[[Concept]]"]` and `requires: ["[[Concept]]"]`.
- Course maps link to whichever depth applies to that course.
- Put prerequisites in `requires`, not only in body prose. Math prerequisites link to notes in `07-Math-Tools/` when it exists.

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
requires: []
related: []
level: intro        # intro | intermediate | advanced
courses: [UP2]
aliases: []
---
```

- Exactly **one `type/*` tag per note**, matching the `Note type` property (K-Plex uses it for icon/label styling). Types: `concept`, `law`, `derivation`, `regime`, `misconception`, `example`, `problem`, `math-tool`, `course`, `unit`.
- Course tags: `course/up1`, `course/up2`, `course/em400` (extend as courses are added; keep the prefix).
- Status tags: `status/stub`, `status/draft`, `status/published`. Only `status/published` notes are meant for the student export.
- Accessibility triage tags: `a11y/needs-alt`, `a11y/needs-longdesc`, `a11y/needs-captions`.
- Keep the tag namespaces flat and prefixed. Do not create ad-hoc topic tags; topic is expressed through `parent`.
- A figure shown as a node thumbnail uses K-Plex's `thumbnail:: [[image]]` field.

## Display style (K-Plex)

Compass is the default student view. K-Plex's graph canvas is not enough for navigation by itself. Every note must also contain plain-text links in its body (see the accessibility instructions).
