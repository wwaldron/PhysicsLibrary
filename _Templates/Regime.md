<%*
const cfg = {
  folder: "03-Models-Regimes",
  types: ["regime"],
  main: "parent",
  mainPrompt: "parent: governing theory, framework, or broader model",
  mainFolders: ["00-Maps", "03-Models-Regimes", "01-Concepts"],
  required: true,
  textPrompt: "The core assumption (one sentence, optional)",
  figure: false,
  menu: [
    ["approximation", "concrete approximation or sub-regime", ["03-Models-Regimes"]],
    ["similar", "companion regime or equivalent model", ["03-Models-Regimes"]],
    ["assumption", "assumption this model makes", ["03-Models-Regimes", "01-Concepts"]],
    ["counterexample", "case where the model fails", ["05-WorkedExamples", "04-Misconceptions"]],
    ["misconception", "common misuse of this model", ["04-Misconceptions"]],
    ["lower_fidelity", "simpler, coarser model", ["03-Models-Regimes"]],
    ["higher_fidelity", "next-order, more accurate model", ["03-Models-Regimes"]],
    ["reduces_to", "limit this model reduces to", ["03-Models-Regimes", "01-Concepts"]],
    ["previous", "previous note in the reading sequence", ["03-Models-Regimes"]],
    ["next", "next note in the reading sequence", ["03-Models-Regimes"]]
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

## What this model assumes

<% text || "TODO: State the idealization in one or two sentences." %>

## Validity criterion

TODO: A quantitative test where possible, for example $\text{quantity} \ll \text{scale}$, with every symbol defined and in SI units.

## What you gain

TODO: The simplification this model buys (the equations that become tractable).

> [!warning] When it fails
> TODO: The conditions that break the model and what goes wrong. See <% lk(rel.counterexample, "(link a worked example or misconception)") %>.

## Better and simpler models

- More accurate: <% lk(rel.higher_fidelity, "TODO") %>
- Simpler: <% lk(rel.lower_fidelity, "TODO") %>

## Navigation

<% nav %>
<%*
if (!V.getAbstractFileByPath(cfg.folder)) await V.createFolder(cfg.folder);
await tp.file.move(`${cfg.folder}/${title}`);
-%>
