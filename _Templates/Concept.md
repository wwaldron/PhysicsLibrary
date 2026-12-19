<%*
const cfg = {
  folder: "01-Concepts",
  types: ["concept", "law"],
  main: "parent",
  mainPrompt: "parent: broader law, framework, or unit hub",
  mainFolders: ["00-Maps", "01-Concepts"],
  required: true,
  textPrompt: "Learning objective (one sentence, optional)",
  figure: true,
  menu: [
    ["source", "foundational principle this builds on", ["01-Concepts"]],
    ["derived_from", "derivation or law it comes from", ["02-Derivations", "01-Concepts"]],
    ["warmup", "prerequisite concept", ["01-Concepts"]],
    ["math_tool", "required math tool", ["07-Math-Tools"]],
    ["yields", "result or theorem that follows", ["01-Concepts"]],
    ["leads to", "next development", ["01-Concepts"]],
    ["similar", "analogy or dual", ["01-Concepts"]],
    ["supports", "idea this note gives evidence for", ["01-Concepts"]],
    ["assumption", "regime or model note", ["03-Models-Regimes"]],
    ["misconception", "common trap", ["04-Misconceptions"]],
    ["counterexample", "edge case or counterexample", ["05-WorkedExamples", "04-Misconceptions"]],
    ["previous", "previous note in the reading sequence", ["01-Concepts"]],
    ["next", "next note in the reading sequence", ["01-Concepts"]],
    ["reduces_to", "limit this reduces to", ["01-Concepts", "03-Models-Regimes"]]
  ]
};
const T = tp.system, V = tp.app.vault;
const clean = s => (s ?? "").replace(/[\\/:*?"<>|#^\[\]]/g, "").trim();
const ask = async (q, d = "") => (await T.prompt(q, d, false)) ?? "";
const multi = async (label, items, allowNew = false) => {
  const got = [];
  for (;;) {
    const rest = items.filter(i => !got.includes(i));
    const c = await T.suggester(
      ["✔ Done: " + label, ...(allowNew ? ["✎ Type a new entry…"] : []), ...rest],
      ["", ...(allowNew ? ["__new__"] : []), ...rest], false, label);
    if (!c) break;
    if (c === "__new__") { const n = clean(await ask("New entry for " + label)); if (n) got.push(n); }
    else got.push(c);
  }
  return got;
};
let title = tp.file.title;
if (/^Untitled/i.test(title)) title = await T.prompt("Note title (Title Case, no special characters)", "", true);
title = clean(title);
const all = V.getMarkdownFiles().filter(f => !f.path.startsWith("_Templates") && f.basename !== title);
const pick = async (label, folders = [], required = false) => {
  const first = all.filter(f => folders.some(p => f.path.startsWith(p + "/"))).map(f => f.basename).sort();
  const rest = all.map(f => f.basename).filter(n => !first.includes(n)).sort();
  for (;;) {
    const got = await multi(label, [...first, ...rest], true);
    if (got.length || !required) return got;
    new Notice("At least one is required: " + label);
  }
};
const type = cfg.types.length > 1 ? await T.suggester(cfg.types, cfg.types, true, "Note type") : cfg.types[0];
const levels = ["intro", "intermediate", "advanced"];
const level = cfg.noLevel ? null : await T.suggester(levels, levels, true, "Level");
const courses = await multi("Courses", ["UP1", "UP2", "EM400"], true);
const aliases = (await ask("Aliases (comma-separated, optional)")).split(",").map(clean).filter(Boolean);
const text = cfg.textPrompt ? await ask(cfg.textPrompt) : "";
const rel = {};
rel[cfg.main] = await pick(cfg.mainPrompt, cfg.mainFolders, cfg.required);
const chosen = cfg.menu.length ? await multi("Optional relationships to fill in now", cfg.menu.map(m => `${m[0]} — ${m[1]}`)) : [];
for (const c of chosen) {
  const m = cfg.menu.find(x => c.startsWith(x[0] + " — "));
  rel[m[0]] = await pick(`${m[0]} — ${m[1]}`, m[2]);
}
const fig = cfg.figure ? await T.suggester(["Yes", "No"], [true, false], false, "Add a figure placeholder?") : false;
const L = (k, a) => a.length ? `${k}:\n${a.map(n => `  - "[[${n}]]"`).join("\n")}` : `${k}: []`;
const lk = (a, todo) => a && a.length ? a.map(n => `[[${n}]]`).join(", ") : todo;
const cap = k => k.charAt(0).toUpperCase() + k.slice(1).replace(/_/g, " ");
const nav = [...Object.entries(rel).filter(([, a]) => a.length).map(([k, a]) => `- ${cap(k)}: ${lk(a)}`), "- Home: [[Home]]"].join("\n");
tR += ["---", "tags:", `  - type/${type}`, ...courses.map(c => `  - course/${c.toLowerCase().replace(/\s+/g, "-")}`), "  - status/draft",
  `Note type: ${type}`, ...Object.entries(rel).map(([k, a]) => L(k, a)),
  ...(level ? [`level: ${level}`] : []), `courses: [${courses.join(", ")}]`, `aliases: [${aliases.map(a => JSON.stringify(a)).join(", ")}]`, "---"].join("\n") + "\n\n";
-%>
# <% title %>

## Learning objective

<% text || "TODO: One sentence on what a student can do after reading this note." %>

**Physical statement:** TODO: one sentence, with SI units or dimensions.

## Core equation(s)

$$
\text{TODO}
$$

| Symbol | Meaning | SI unit |
| --- | --- | --- |
| $x$ | TODO | TODO |

> [!warning] Regime and validity
> TODO: When does this hold? See <% lk(rel.assumption, "(link a note in 03-Models-Regimes)") %>.

> [!warning] Common misconception
> TODO: The most common trap. See <% lk(rel.misconception, "(link a note in 04-Misconceptions)") %>.
<%* if (fig) { tR += `
## Figure

TODO: Draw in Excalidraw (save in Assets/Excalidraw/) and embed it with alt text, for example \`![[${title} Figure.excalidraw|Alt text]]\`.

**Long description:** TODO: objects, directions, labels, and the conclusion the figure supports.
`; } -%>

## Navigation

<% nav %>
<%*
if (!V.getAbstractFileByPath(cfg.folder)) await V.createFolder(cfg.folder);
await tp.file.move(`${cfg.folder}/${title}`);
-%>
