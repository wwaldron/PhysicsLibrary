<%*
const cfg = {
  folder: "04-Misconceptions",
  types: ["misconception"],
  main: "parent",
  mainPrompt: "parent: the concept(s) this misconception distorts",
  mainFolders: ["01-Concepts"],
  required: true,
  textPrompt: "The wrong idea, as a student would say it (optional)",
  figure: false,
  menu: [
    ["target_concept", "additional concept being targeted", ["01-Concepts"]],
    ["similar", "confused with (near-miss idea)", ["04-Misconceptions", "01-Concepts"]],
    ["challenger", "concept or regime note that resolves it", ["01-Concepts", "03-Models-Regimes"]],
    ["assumption", "regime or assumption that fixes it", ["03-Models-Regimes"]],
    ["counterexample", "worked example that disproves it", ["05-WorkedExamples"]]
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

## The wrong idea

> [!warning] Misconception
> <% text || "TODO: State the misconception the way a student would say it." %>

## Why it is tempting

TODO: The everyday experience, partial truth, or notation that makes this feel right.

## The correct idea

TODO: The right statement, with the governing law in LaTeX and every symbol defined (SI units).

$$
\text{TODO}
$$

## Quick test

TODO: A one-line sanity check or question that exposes the error (units, a limiting case, or a sign check).

## Where it comes from

- Distorts: <% lk(rel.parent) %>
- Resolved by: <% lk(rel.challenger || rel.counterexample, "TODO: link the concept, regime, or example that disproves it") %>

## Navigation

<% nav %>
<%*
if (!V.getAbstractFileByPath(cfg.folder)) await V.createFolder(cfg.folder);
await tp.file.move(`${cfg.folder}/${title}`);
-%>
