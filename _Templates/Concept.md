<%*
const folder = "01-Concepts";
const T = tp.system, V = tp.app.vault;
const clean = s => (s ?? "").replace(/[\\/:*?"<>|#^\[\]]/g, "").trim();
let title = tp.file.title;
if (/^Untitled/i.test(title)) title = await T.prompt("Note title (Title Case, no special characters)", "", true);
title = clean(title);
const types = ["concept", "law"];
const type = await T.suggester(types, types, true, "Note type");
tR += ["---", "tags:", `  - type/${type}`, "  - status/draft",
  `Note type: ${type}`, "parent: []", "courses: []", "aliases: []", "---"].join("\n") + "\n\n";
-%>
# <% title %>

> [!important] Physical Statement
> TODO: one sentence, with SI units or dimensions.

## Core equation(s)

$$
\text{TODO}
$$

| Symbol | Meaning | SI unit |
| --- | --- | --- |
| $x$ | TODO | TODO |

> [!warning] Regime and validity
> TODO: When does this hold? See (link a note in 03-Models-Regimes).

> [!warning] Common misconception
> TODO: The most common trap. See (link a note in 04-Misconceptions).

## Navigation

- Parent: TODO: Add a parent link.
<%*
if (!V.getAbstractFileByPath(folder)) await V.createFolder(folder);
await tp.file.move(`${folder}/${title}`);
-%>
