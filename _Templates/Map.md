<%*
const cfg = {
  folder: "00-Maps",
  types: ["course", "unit"],
  main: "parent",
  mainPrompt: "parent: the course map (for a unit) or Home",
  mainFolders: ["00-Maps"],
  required: false,
  textPrompt: "Learning outcomes, one sentence (optional)",
  noLevel: true,
  menu: [
    ["similar", "related map", ["00-Maps"]],
    ["previous", "previous unit in the course", ["00-Maps"]],
    ["next", "next unit in the course", ["00-Maps"]]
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
if (/^Untitled/i.test(title)) title = await T.prompt("Map title (for example UP1 Mechanics, or Unit 3: Energy)", "", true);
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
const type = await T.suggester(["course map", "unit hub"], cfg.types, true, "Map type");
const courses = await multi("Courses", ["UP1", "UP2", "EM400"], true);
const aliases = (await ask("Aliases (comma-separated, optional)")).split(",").map(clean).filter(Boolean);
const text = await ask(cfg.textPrompt);
const rel = {};
rel[cfg.main] = await pick(cfg.mainPrompt, cfg.mainFolders, type === "unit");
const chosen = await multi("Optional relationships to fill in now", cfg.menu.map(m => `${m[0]} — ${m[1]}`));
for (const c of chosen) {
  const m = cfg.menu.find(x => c.startsWith(x[0] + " — "));
  rel[m[0]] = await pick(`${m[0]} — ${m[1]}`, m[2]);
}
const contents = await pick("Contents in syllabus order (pick one at a time, in order)", type === "course" ? ["00-Maps"] : ["01-Concepts"]);
const L = (k, a) => a.length ? `${k}:\n${a.map(n => `  - "[[${n}]]"`).join("\n")}` : `${k}: []`;
const lk = (a, todo) => a && a.length ? a.map(n => `[[${n}]]`).join(", ") : todo;
const cap = k => k.charAt(0).toUpperCase() + k.slice(1).replace(/_/g, " ");
const nav = [...Object.entries(rel).filter(([, a]) => a.length).map(([k, a]) => `- ${cap(k)}: ${lk(a)}`), "- Home: [[Home]]"].join("\n");
const list = contents.length ? contents.map((n, i) => `${i + 1}. [[${n}]]`).join("\n") : "1. TODO: link the first note in syllabus order.";
tR += ["---", "tags:", `  - type/${type}`, ...courses.map(c => `  - course/${c.toLowerCase().replace(/\s+/g, "-")}`), "  - status/draft",
  `Note type: ${type}`, ...Object.entries(rel).map(([k, a]) => L(k, a)),
  `courses: [${courses.join(", ")}]`, `aliases: [${aliases.map(a => JSON.stringify(a)).join(", ")}]`, "---"].join("\n") + "\n\n";
tR += `# ${title}\n\n## Learning outcomes\n\n${text || "TODO: What students can do after working through this " + (type === "course" ? "course." : "unit.")}\n\n## ${type === "course" ? "Units" : "Contents"} in order\n\n${list}\n\n## Navigation\n\n${nav}\n`;
if (!V.getAbstractFileByPath(cfg.folder)) await V.createFolder(cfg.folder);
await tp.file.move(`${cfg.folder}/${title}`);
-%>
