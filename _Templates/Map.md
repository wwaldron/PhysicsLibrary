<%*
const cfg = {
  folder: "00-Maps",
  types: ["course", "unit"]
};
const T = tp.system;
const V = tp.app.vault;
const clean = s => (s ?? "").replace(/[\\/:*?"<>|#^\[\]]/g, "").trim();

let title = tp.file.title;
if (/^Untitled/i.test(title)) {
  title = await T.prompt("Map title (for example UP1 Mechanics, or Unit 3: Energy)", "", true);
}
title = clean(title);

const type = await T.suggester(["course map", "unit hub"], cfg.types, true, "Map type");
const section = type === "course" ? "Units" : "Contents";

tR += ["---",
  "tags:",
  `  - type/${type}`,
  "  - status/draft",
  `Note type: ${type}`,
  "parent: []",
  "similar: []",
  "previous: []",
  "next: []",
  "courses: []",
  "aliases: []",
  "---",
  "",
  `# ${title}`,
  "",
  `## ${section} in order`,
  "",
  "1. TODO: Add the first linked note.",
  "",
  "## Navigation",
  "",
  "- Parent: TODO",
  "- Previous: TODO",
  "- Next: TODO",
  "- Similar: TODO",
  ""
].join("\n");

if (!V.getAbstractFileByPath(cfg.folder)) await V.createFolder(cfg.folder);
await tp.file.move(`${cfg.folder}/${title}`);
-%>
