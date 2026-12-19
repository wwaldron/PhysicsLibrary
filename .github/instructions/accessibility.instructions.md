---
applyTo: "**/*.md"
---

# Accessibility (WCAG 2.1 AA; US ADA Title II)

Check these on every note you write or edit.

## Structure

- One H1 per note (the title). Headings never skip levels (H2 to H3 to H4).
- Descriptive link text. Never "click here" or a bare URL as link text.
- Use real Markdown tables with header rows for tabular data. Do not use tables for layout.
- Every note has a **plain-text Navigation section** with links to its parent, prerequisites, and next steps. K-Plex's graph canvas is not a sole route, because its screen-reader support is unverified (pending pilot).

## Images and figures

- Every image has meaningful alt text. Decorative images use empty alt text.
- Complex figures (field lines, free-body diagrams, graphs) also need a **long description** in the note body or a linked note, covering what a sighted reader would learn from the figure.
- Excalidraw figures keep `alt` and `longdesc` in their front matter (see the figure instructions).
- Never use color alone to convey meaning. Add labels, line styles, or patterns. Text contrast is at least 4.5:1 and graphical elements at least 3:1.

## Math

- Use LaTeX in notes. Do not use images of equations.
- The export must expose equations to screen readers via MathJax's accessibility support or MathML (pending pilot).
- Prefer defining symbols in text so the meaning does not depend on the rendering.

## Media

- Video needs captions and a transcript. Add audio description where the visuals carry content that speech does not.
- Interactive simulations must be keyboard operable and have a text alternative. Embed only simulations that pass.
- Link to media hosted elsewhere. Do not commit large video files to git.

## Checklist before `status/published`

1. Headings valid, links descriptive.
2. All images have alt text, and complex ones have long descriptions.
3. Equations are LaTeX, and nothing relies on color alone.
4. Media has captions and transcripts.
5. Navigation links are present in the body.
6. Exported HTML passes the automated check (axe-core or pa11y), and an occasional manual screen-reader spot check (NVDA).
