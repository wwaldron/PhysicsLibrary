---
applyTo: "Assets/**,**/*.excalidraw.md"
---

# Figures and Excalidraw

All graphics are original. Do not import textbook or slide graphics. If asked to "reproduce a figure", redraw it from the physics, not by tracing a copyrighted image.

- Store drawings in `Assets/Excalidraw/` and images in `Assets/Images/`.
- Each Excalidraw note's front matter holds the accessibility metadata. Treat it as the source of truth:

```yaml
---
excalidraw-plugin: parsed
alt: "Short description of what the figure shows"
longdesc: "Fuller description for complex figures: objects, directions, labels, and the conclusion the figure supports"
tags:
  - a11y/needs-longdesc   # remove once longdesc is written
---
```

- Obsidian does not copy the `alt` property into an embed's alt text on its own. When embedding, write the alt text in the embed itself, for example `![[Figure.excalidraw|Short description]]`, and keep the property in sync. The CI check or build script is intended to inject the property into the exported HTML (pending pilot).
- Prefer SVG export for crisp scaling.
- Use a colorblind-safe palette, and distinguish elements by label, line style, or pattern as well as color. Meet 4.5:1 text contrast and 3:1 graphics contrast.
- Label vectors and axes in text inside the drawing. Use consistent conventions: force vectors, unit vectors with hats, and a stated coordinate system.
- Keep images small. Do not commit large binaries or video. Record sources and licenses for any third-party asset in `08-Reference/Credits.md` (once created), and prefer none.
