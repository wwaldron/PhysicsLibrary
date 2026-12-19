---
applyTo: "00-Maps/**,01-Concepts/**,02-Derivations/**,03-Models-Regimes/**,04-Misconceptions/**,05-WorkedExamples/**,06-Problems/**,07-Math-Tools/**,08-Reference/**,00 - What is Physics/**"
---

# Authoring Notes

Audience: undergraduate physics students. Tone is clear, direct, and concise. Notes supplement a textbook.

## Concept note anatomy (one screen)

1. **Learning objective** and a one-sentence physical statement, with SI units/dimensions.
2. **Core equation(s)** in LaTeX, followed by a glossary of every variable with units.
3. **Regime / validity** callout linking to `03-Models-Regimes/`.
4. **Top misconception** callout linking to `04-Misconceptions/`.
5. **Navigation links** section of plain links: Parent, Requires, Leads to, Examples, Problems.

If a note covers two ideas or runs past about two screens, split it.

## By type

- **Derivation:** numbered steps, one idea per step, justification for each step. Chain with `derived_from` / `derives`, and link the law with `proves` or `target_concept`.
- **Regime:** state the assumption, when it fails, and a quantitative criterion where possible.
- **Misconception:** state the wrong idea, why it is tempting, and the correct idea. Link the governing concept with `parent` or `target_concept`; on the concept, list the trap with `misconception`.
- **Worked example:** givens, unknown, strategy, solution, and a sanity check (units, limits). Link the concepts it uses.
- **Problem:** statement, hints if useful, and the solution inside a collapsed callout: `> [!solution]- Solution`.
- **Math tool:** prerequisite math with a physics-flavored example. Link it from concepts that need it with `math_tool`.
- **Course / unit map:** ordered list of links following the syllabus. Every published concept is reachable from one.

## Math

- Write LaTeX natively: inline `$...$`, display `$$...$$`.
- Define every symbol. Use SI units. Use `\vec{}` for vectors and `\hat{}` for unit vectors, consistently.
- Do not paste equations as images. Do not put critical meaning only in color.

## Style

- Callouts for regime and misconception warnings use the native Obsidian callout syntax, with a text title that carries the meaning (not only an icon or color).
- Use wikilinks to concepts on first mention. Link text must be descriptive.
- Originality: write from physical understanding. Do not reproduce textbook wording, problem statements, or figures.
