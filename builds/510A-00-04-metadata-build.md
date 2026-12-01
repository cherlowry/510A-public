---
build_id: 510A-00-04-metadata-build
course: 510A
title: "Build: Questions Before Fields"
pairs_with: 510A-00-04-metadata
format: pairs, then groups of 4
time: 40 minutes
tools: paper
author: CM Lowry
updated: 2026-11-30
status: draft
---

# Build: Questions Before Fields

**510A · Build 4 · For [Sheet 4: Metadata](../sheets/510A-00-04-metadata.md)**

> **Goal:** Turn the questions people and AI tools ask about a document into metadata fields, starting from what you want the content to do.

## What you need

- Paper, or a shared table on a screen
- The Markdown file from [Build 3](510A-00-03-markdown-build.md), or any document type you know well

## How you'll work

Start in pairs, then join another pair to compare.

## Steps

1. **Write first (alone, 5 minutes).** Pick a type of document you work with, such as press releases, style guides, or policies. Write five questions a colleague would ask before using one.
2. **Merge (pairs, 5 minutes).** Combine your lists. Remove repeats. Mark who asks each question: a person, a tool, or both.
3. **Name the fields (pairs, 5 minutes).** Give each question a short label, such as `audience` or `review_date`. Use lowercase and no spaces.
4. **Work backward from a use case (pairs, 10 minutes).** Name one thing you'd want an AI tool to do with these documents. Fill in this table:

   | Use case | Capabilities it needs | Facts it needs about each file | Fields you record |
   |---|---|---|---|
   | *Answer staff questions about brand rules* | *Use approved rules only. Give the newest version. Say which file the answer came from.* | *Is it approved? When did it change? What's it called?* | *`status`, `updated`, `title`* |
   | Your use case | | | |

5. **Find the gaps (pairs, 5 minutes).** Which fields from step 3 does your use case need? Which fields does it need that you didn't list?
6. **Compare (groups of 4, 10 minutes).** Join another pair. Look for the same question with a different label, like `status: final` and `status: published`. Write those down. You'll need them in [Build 6](510A-00-06-schema-build.md).

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] You have at least five questions, each with a field name
- [ ] Your use case table is filled in
- [ ] You've listed where your labels differ from another pair's

## Watch for

- **Fields nobody asks about.** A field nobody uses is clutter. Cut it.
- **Starting from fields.** Start from questions and use cases. The fields come last.

---

[Build 1](510A-00-01-docs-as-code-build.md) · [Build 2](510A-00-02-problem-build.md) · [Build 3](510A-00-03-markdown-build.md) · **Build 4** · [Build 5](510A-00-05-yaml-frontmatter-build.md) · [Build 6](510A-00-06-schema-build.md) · [Build 7](510A-00-07-knowledge-unit-build.md) · [Build 8](510A-00-08-github-build.md) · [Build 9](510A-00-09-github-desktop-build.md) · [Build 10](510A-00-10-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
