---
sheet_id: 510A-00-07-knowledge-unit
course: 510A
title: How YAML and Markdown Make a Unit of Knowledge
summary: >
  How frontmatter and Markdown combine into one self-contained file that
  people can read and AI tools can find, check, and answer from.
topics:
  - markdown-yaml
  - content-infrastructure
  - retrieval
week: 0
sequence: 7
author: CM Lowry
created: 2026-11-25
updated: 2026-11-25
ai_use: edited
status: draft
version: 1.0
license: CC BY-NC 4.0
---

# How YAML and Markdown Make a Unit of Knowledge

**510A · Sheet 7 of 10 · Topics: Markdown and YAML, content infrastructure, retrieval**

> **Builds on:** This sheet puts Sheets 3 to 6 together: Markdown for the content, metadata decisions about what to record, frontmatter to record it, and a schema to keep it consistent.

## What this is

One Markdown file with frontmatter is a complete unit. The frontmatter says what the file is, who stands behind it, and whether it's current. The body says what's true about the topic. Together, they let people read the file and let machines find it, check it, and use it.

## How it works

```
---                                  ┐
title: Product name rules            │  METADATA LAYER (YAML)
author: CM Lowry                     │  Who, when, status, topic
updated: 2026-11-25                  │
status: published                    │
topics: [vocabulary]                 ┘
---
# Product name rules                 ┐
                                     │  CONTENT LAYER (Markdown)
The product is called Lumen.         │  The facts, explained
Never "the Lumen app" or "LUMEN."    │
                                     │
## Why                               │
Short names are easier to say        │
and search for.                      ┘
```

## Who uses which part

| | Frontmatter (metadata) | Body (content) |
|---|---|---|
| **People** | Check who wrote it, when, and whether it's final | Read it and understand the topic |
| **Machines** | Filter, sort, and decide whether to trust the file | Find answers and draft from them |

## What makes a good unit

- **One topic.** The file does one job.
- **States its own context.** The first lines say what the file is about.
- **Makes sense alone.** An AI tool may pull out one section without the rest of the file. Each part should still be clear.
- **Labeled.** Frontmatter is complete and follows the schema (Sheet 6).
- **Linked.** The file points to related files.

## People and machines

**People need** a mental model. What is this, why does it work this way, and what was left out on purpose (Breunig, 2026)? Write that in the body.

**Machines need** accurate content with clear structure and labels. They don't see layout, and they struggle with the big picture (Ferri Benedetti, 2025). The frontmatter and headings give them that structure.

**What they share:**
- Both need the connecting words that explain why. In one test, compressed versions that cut connecting words made AI answers worse. Versions that were rewritten but kept those connections held up (Ferri Benedetti, 2026).
- The human-written file stays the source of truth. Any machine-only version should be made from it, not written separately (Ferri Benedetti, 2026).

**The rule to follow:** Don't write a separate version for machines. Write one good file for people, then add clear structure and metadata so machines can use it too (Ferri Benedetti, 2025).

## Why it matters for communications work

- Each unit is something a person signed their name to, with a date. That's provenance.
- AI tools answer from units like this. Clear units lead to better answers.
- When something changes, you update one file, and everything that reads it gets the change.

## Not covered here

- How retrieval systems search and rank files.

## Sources

- Ferri Benedetti, Fabrizio. "Should you write documentation differently for LLMs?" (2025). https://passo.uno/writing-for-llms-ai-chatbots/
- Ferri Benedetti, Fabrizio. "You can write in LLMese, but you don't have to" (2026). https://passo.uno/write-docs-llms-language/
- Breunig, Drew. "What Do Humans Need From Docs?" (2026). https://www.dbreunig.com/2026/05/31/what-do-humans-need-from-docs.html

## In class

[Build 7: Make it stand alone](../builds/510A-00-07-knowledge-unit-build.md). Write one unit yourself and test whether it makes sense on its own.

## All 510A sheets


1. [Sheet 1: Docs as Code](510A-00-01-docs-as-code.md)
2. [Sheet 2: Defining the Problem](510A-00-02-problem.md)
3. [Sheet 3: Markdown](510A-00-03-markdown.md)
4. [Sheet 4: Metadata](510A-00-04-metadata.md)
5. [Sheet 5: YAML and Frontmatter](510A-00-05-yaml-frontmatter.md)
6. [Sheet 6: Schemas](510A-00-06-schema.md)
7. **Sheet 7: How YAML and Markdown Make a Unit of Knowledge** (this sheet)
8. [Sheet 8: GitHub for Writers](510A-00-08-github.md)
9. [Sheet 9: GitHub Desktop for Writers](510A-00-09-github-desktop.md)
10. [Sheet 10: VS Code for Writing Markdown](510A-00-10-vs-code.md)

[Glossary](510A-00-glossary.md): every term, A to Z

[Markdown cheat sheet](markdown-cheat-sheet.md): every Markdown mark, by Matt Cone, [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[Sheet index](README.md)
