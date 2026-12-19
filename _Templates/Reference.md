<%*
const cfg = {
  folder: "08-Reference",
  type: "reference",
  menu: [
    ["similar", "related reference page", ["08-Reference"]],
    ["source", "note this reference supports", ["01-Concepts"]]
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
if (/^Untitled/i.test(title)) title = await T.prompt("Note title (for example Equation Sheet, Constants, Glossary, Credits)", "", true);
title = clean(title);
const all = V.getMarkdownFiles().filter(f => !f.path.startsWith("_Templates") && f.basename !== title);
const pick = async (label, folders = []) => {
  const first = all.filter(f => folders.some(p => f.path.startsWith(p + "/"))).map(f => f.basename).sort();
  const rest = all.map(f => f.basename).filter(n => !first.includes(n)).sort();
  return multi(label, [...first, ...rest], true);
};
const kinds = ["Equation sheet", "Constants", "Glossary", "Image credits", "Other"];
const kind = await T.suggester(kinds, kinds, true, "Kind of reference page");
const courses = await multi("Courses", ["UP1", "UP2", "EM400"], true);
const rel = { parent: await pick("parent: map or page this belongs to (optional)", ["00-Maps", "08-Reference"]) };
const chosen = await multi("Optional relationships to fill in now", cfg.menu.map(m => `${m[0]} — ${m[1]}`));
for (const c of chosen) {
  const m = cfg.menu.find(x => c.startsWith(x[0] + " — "));
  rel[m[0]] = await pick(`${m[0]} — ${m[1]}`, m[2]);
}
const L = (k, a) => a.length ? `${k}:\n${a.map(n => `  - "[[${n}]]"`).join("\n")}` : `${k}: []`;
const lk = a => a.map(n => `[[${n}]]`).join(", ");
const cap = k => k.charAt(0).toUpperCase() + k.slice(1).replace(/_/g, " ");
const nav = [...Object.entries(rel).filter(([, a]) => a.length).map(([k, a]) => `- ${cap(k)}: ${lk(a)}`), "- Home: [[Home]]"].join("\n");
const bodies = {
  "Equation sheet": "## Equations by topic\n\nTODO: One subsection per topic. Each equation in LaTeX, a link to its concept note, and conditions of validity.\n\n| Equation | Name | Concept note | Valid when |\n| --- | --- | --- | --- |\n| $x$ | TODO | TODO | TODO |\n",
  "Constants": "## Constants\n\nUse SI values. State the source and the number of significant figures.\n\n| Symbol | Name | Value | SI unit |\n| --- | --- | --- | --- |\n| $c$ | Speed of light in vacuum | TODO | TODO |\n",
  "Glossary": "## Terms\n\nWrite each definition in original words and link the concept note.\n\n**TODO term**\n: TODO definition. Link the concept note here.\n",
  "Image credits": "## Credits\n\nPrefer original figures, so this list should stay short. Record every third-party asset with its source and license.\n\n| File | Source | License | Used in |\n| --- | --- | --- | --- |\n| TODO | TODO | TODO | TODO |\n",
  "Other": "## Contents\n\nTODO.\n"
};
tR += ["---", "tags:", `  - type/${cfg.type}`, ...courses.map(c => `  - course/${c.toLowerCase().replace(/\s+/g, "-")}`), "  - status/draft",
  `Note type: ${cfg.type}`, ...Object.entries(rel).map(([k, a]) => L(k, a)),
  `courses: [${courses.join(", ")}]`, "aliases: []", "---"].join("\n") + "\n\n";
tR += `# ${title}\n\n${bodies[kind]}\n## Navigation\n\n${nav}\n`;
if (!V.getAbstractFileByPath(cfg.folder)) await V.createFolder(cfg.folder);
await tp.file.move(`${cfg.folder}/${title}`);
-%>
