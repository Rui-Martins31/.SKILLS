---
name: scientific-writing
description: Writes and edits scientific and academic documents — papers, theses, literature reviews, technical reports — and their LaTeX sources. Use whenever drafting, editing, or reviewing academic prose, .tex files, references, or citation work, even if the user does not mention style. Covers impersonal academic register, citation discipline, introduction conventions, and LaTeX label, citation, and formatting conventions.
---

# Scientific Writing

Write academic prose that is impersonal, evidence-bound, and structured as an argument — and LaTeX sources that follow the project's conventions.

## Register and voice

- Formal English, academic register. No first-person singular ("I", "we") unless the user writes that way.
- Write impersonally: "Each paper was screened in three steps". Leave sentences that are already impersonal as they are.
- Never call the person writing the document "the author". "The authors" is only for cited papers.

## Evidence discipline

- Cite every statement, claim, and number.
- Never make anything up. If no available source supports a sentence, remove it or flag it to the user.
- Interpretation must be recognisable as such: keep the line between what a source reports and what the document concludes from it.

## Structure

- Each section should lead to the next; do not list papers one after another.
- In the Introduction, write as if almost nothing is known about the topic yet: give context, motivation, and the open problem. Do not anticipate the findings of the review.

## LaTeX conventions

Follow the project's existing files (e.g. `report/main.tex` and the chapter files) as the style reference, and keep these conventions:

- **Labels** use the full path: `chapter:<name>`, `chapter:<name>:section:<name>`, `...:subsection:<name>`, and `chapter:<name>:table:<name>` or `chapter:<name>:figure:<name>`. Names are in snake_case and the label goes on the same line as the heading.
- **Sections** are preceded by a `%% ----` separator line; the content under it is indented by 4 spaces.
- **Citation keys** are `paper:`, `article:`, or `preprint:` plus the title in snake_case. Use `\textcite{}` when the authors are part of the sentence, `~\cite{}` otherwise, and `\ac{BLV}` for the acronym. Never change citation keys or commands.
- **Headings** are short noun phrases in Title Case (`Data Extraction`, `Seed Papers`); the label repeats the full heading in snake_case.
- **Indentation** inside tables and lists uses tabs.

## Working with the files

The user edits these files too. Read the current version of every file before changing anything, and keep the user's changes. Edit only prose and structure; never reformat markup, commands, or data that already works.

## Checklist

1. Register is impersonal and formal.
2. Every claim and number has a citation; nothing is invented; unsupported sentences removed or flagged.
3. Sections flow into one another; the Introduction does not anticipate results.
4. Labels, citation keys, and commands follow the conventions above and match the project's files.