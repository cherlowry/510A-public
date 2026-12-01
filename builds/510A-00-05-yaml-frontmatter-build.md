---
build_id: 510A-00-05-yaml-frontmatter-build
course: 510A
title: "Build: Label Your File"
pairs_with: 510A-00-05-yaml-frontmatter
format: pairs
time: 30 minutes
tools: a text editor such as VS Code
author: CM Lowry
updated: 2026-11-30
status: draft
---

# Build: Label Your File

**510A · Build 5 · For [Sheet 5: YAML and Frontmatter](../sheets/510A-00-05-yaml-frontmatter.md)**

> **Goal:** Write the fields you chose in Build 4 as frontmatter at the top of your Markdown file, and check each other's work.

## What you need

- Your Markdown file from [Build 3](510A-00-03-markdown-build.md)
- Your field list from [Build 4](510A-00-04-metadata-build.md)

## How you'll work

Pairs. Each partner labels their own file, then swaps to check the other's.

## Steps

1. **Write first (alone, 3 minutes).** From your Build 4 list, pick four to six fields that matter most for this file. Write down the value each one should have.
2. **Add the frontmatter (alone, 10 minutes).**
   1. Open your Markdown file.
   2. Click at the very start of the first line.
   3. Type `---` and press Return.
   4. Add one field per line, such as `title:`, `author:`, and `updated:`.
   5. Type `---` on the line after your last field.
   6. Leave one blank line, then start the content.
   7. Save the file.
3. **Swap and check (pairs, 10 minutes).** Check your partner's file against the list under "You're done when." Point out anything that doesn't match. Don't fix it for them.
4. **Fix and compare (pairs, 7 minutes).** Fix your own file. Then compare: did you use the same field names for the same things?

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] The file starts with `---` on line 1
- [ ] Every field has a space after the colon
- [ ] Colons, dashes, and quotes were typed in English input mode
- [ ] The block ends with a second `---`
- [ ] Key names match the spelling your course or team uses

## Watch for

| Mistake | Example | Fix |
|---|---|---|
| No space after the colon | `status:draft` | `status: draft` |
| Tabs used for indenting | (invisible) | Use two spaces |
| Missing closing dashes | Only one `---` line | Add `---` after the last field |
| Inconsistent key names | `Author` in one file, `author` in another | Pick one spelling. Keys are case-sensitive. |
| Colon inside unquoted text | `title: Voice: basics` | `title: "Voice: basics"` |
| Full-width punctuation from a Chinese input method | `title：Brand guide` | Switch to English input for colons, dashes, and quotes: `title: Brand guide` |

---

[Build 1](510A-00-01-docs-as-code-build.md) · [Build 2](510A-00-02-problem-build.md) · [Build 3](510A-00-03-markdown-build.md) · [Build 4](510A-00-04-metadata-build.md) · **Build 5** · [Build 6](510A-00-06-schema-build.md) · [Build 7](510A-00-07-knowledge-unit-build.md) · [Build 8](510A-00-08-github-build.md) · [Build 9](510A-00-09-github-desktop-build.md) · [Build 10](510A-00-10-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
