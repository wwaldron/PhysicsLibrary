<%*
const cfg = {
  folder: "02-Derivations",
  types: ["derivation"],
  main: "proves",
  mainPrompt: "proves: the law or concept this derivation establishes",
  mainFolders: ["01-Concepts"],
  required: true,
  textPrompt: "Result being derived (one line, optional)",
  figure: false,
  menu: [
    ["parent", "additional unit hub or broader framework", ["00-Maps", "01-Concepts"]],
    ["derived_from", "earlier derivation or step this builds on", ["02-Derivations"]],
    ["derives", "next derivation or step", ["02-Derivations"]],
    ["lemma", "side result or aside used in a step", ["02-Derivations"]],
    ["math_tool", "math identity or technique used", ["07-Math-Tools"]],
    ["assumption", "hidden or explicit assumption, regime", ["03-Models-Regimes"]],
    ["misconception", "common error in this derivation", ["04-Misconceptions"]],
    ["previous", "previous note in the reading sequence", ["02-Derivations"]],
    ["next", "next note in the reading sequence (for example a worked example)", ["02-Derivations", "05-WorkedExamples"]]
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

## Goal

Derive: <% text || "TODO: the result, stated as one equation or sentence." %>

This derivation proves <% lk(rel.proves) %>.

## Starting point and assumptions

- TODO: the law or definition we start from.
- TODO: each assumption, with the regime where it holds (<% lk(rel.assumption, "link a note in 03-Models-Regimes") %>).

## Steps

1. **TODO: first step.**

   $$
   \text{TODO}
   $$

   *Why:* TODO: the one-sentence justification for this step.

2. **TODO: second step.**

   $$
   \text{TODO}
   $$

   *Why:* TODO.

## Result

$$
\text{TODO}
$$

| Symbol | Meaning | SI unit |
| --- | --- | --- |
| $x$ | TODO | TODO |

## Checks

- **Units:** TODO: confirm the dimensions match.
- **Limiting cases:** TODO: a limit where the answer is known.
- **Dropped terms:** TODO: what was neglected and when that fails.

## Navigation

<% nav %>
<%*
if (!V.getAbstractFileByPath(cfg.folder)) await V.createFolder(cfg.folder);
await tp.file.move(`${cfg.folder}/${title}`);
-%>
