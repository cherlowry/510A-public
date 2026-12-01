---
build_id: 510A-00-03-markdown-build
course: 510A
title: "Build: Mark the Meaning"
pairs_with: 510A-00-03-markdown
format: pairs
time: 45 minutes
tools: printed page, a text editor such as VS Code, an AI chat tool
author: CM Lowry
updated: 2026-11-30
status: draft
---

# Build: Mark the Meaning

**510A · Build 3 · For [Sheet 3: Markdown](../sheets/510A-00-03-markdown.md)**

> **Goal:** Tag each part of a document by what it is, not how it looks, then write it in Markdown and see the same marks in an AI tool's answers.

## What you need

- A printed, formatted document, such as a one-page press release (one per pair)
- Pens or highlighters
- A text editor that saves plain text. VS Code is best. See [Build 10](510A-00-10-vs-code-build.md) if it isn't set up yet.
- Any AI chat tool

## How you'll work

Pairs. One partner types while the other reads aloud, then switch halfway.

## Steps

**Part A: on paper (15 minutes)**

1. **Write first (alone, 3 minutes).** Look at the page. Which part tells you it's the most important? How can you tell?
2. **Label the meaning.** Next to each part of the page, write what it *is*, not how it looks: title, section heading, list item, emphasis, link, quote. Ignore font size and color.
3. **Find the hidden meaning.** Is there any part where you can only tell its role from how it looks, like bold text that's really a heading? Circle it.

**Part B: in Markdown (20 minutes)**

4. Create a new file ending in `.md`, such as `press-release.md`.
5. Type the document using Markdown marks for each label from step 2. Use the table in Sheet 3 or the [Markdown cheat sheet](../sheets/markdown-cheat-sheet.md).
6. Open the preview. In VS Code, press **Cmd+K**, then **V** (Windows: **Ctrl+K**, then **V**).
7. Compare the preview with the printed page. What looks different? Did any meaning get lost?

**Part C: in an AI tool (10 minutes)**

8. Ask an AI chat tool a question that needs a list in the answer.
9. Copy the answer and paste it into a new `.md` file. Find the Markdown marks underneath the formatting.

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] Your printed page is labeled by meaning
- [ ] The file name ends in `.md`
- [ ] There's one `#` title, and sections use `##` headings
- [ ] Blank lines separate paragraphs, lists, and headings
- [ ] The preview looks the way you expect

## Watch for

- **Bold text used as a heading.** A machine reads it as emphasis, not a section. Use `##`.
- **Full-width marks.** Type `#`, `-`, and `*` in English input mode. A full-width `＃` won't make a heading.
- **No blank lines.** Lists and headings run together without a blank line before and after them.

---

[Build 1](510A-00-01-docs-as-code-build.md) · [Build 2](510A-00-02-problem-build.md) · **Build 3** · [Build 4](510A-00-04-metadata-build.md) · [Build 5](510A-00-05-yaml-frontmatter-build.md) · [Build 6](510A-00-06-schema-build.md) · [Build 7](510A-00-07-knowledge-unit-build.md) · [Build 8](510A-00-08-github-build.md) · [Build 9](510A-00-09-github-desktop-build.md) · [Build 10](510A-00-10-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
