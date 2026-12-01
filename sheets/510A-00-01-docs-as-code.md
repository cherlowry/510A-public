---
sheet_id: 510A-00-01-docs-as-code
course: 510A
title: Docs as Code
summary: >
  What docs as code means, the habits it involves, and how people and
  AI tools use the same documents for different reasons.
topics:
  - content-infrastructure
  - github
  - markdown-yaml
week: 0
sequence: 1
author: CM Lowry
created: 2026-11-25
updated: 2026-11-25
ai_use: edited
status: draft
version: 1.0
license: CC BY-NC 4.0
---

# Docs as Code

Docs as code is a way of working. Writers use the same tools and habits that software teams use for code. The result is documents that both people and machines can read, check, and reuse.

[Good documentation is product development](https://passo.uno/what-docs-as-code-means/). AI relies on it to be correct, consistent and effective.

**Your writing becomes infrastructure you own.** In a word processor, each document is a one-off, locked in the tool that made it. With docs as code, your writing lives in structured files you control. You can reuse it, build on it, and feed it into new tools and projects, and it goes with you when you change jobs or tools. [You become a producer](https://passo.uno/tech-writing-role-split/), and your writing becomes your own database.

## How it works

1. **Write in plain text, using Markdown and YAML.**
 Markdown and YAML are common conventions for marking up plain text. 
   - **Markdown** uses simple symbols to show structure. This shows how the document is organized, for both people and machines. 
   Example: `#` marks a heading and `-` marks a list item. 
   - **YAML** uses `label: value` lines to record facts about the file. These facts help people and tools sort, find, and trust documents.
     Example: `author: CM Lowry` records who wrote the file.
2. **Store files in a repository.** A repository is a project folder that records every change: what changed, who changed it, and when. That record lets you undo mistakes, see how a document developed, and show where its information came from. We will use [GitHub](https://www.github.com) for this class.
3. **Review before publishing.** Someone checks each change before it becomes the official version.
4. **Point everything to the repository.** The file in the repository is the only copy. Anything that uses it, like a website or an AI tool, points to that file. You don't make separate copies for each use, so there are no outdated versions to track down. When you update the file, everything that points to it gets the change.

## Why it matters for communications work

- Style guides, source documents, and model instructions guide AI tools. Your writing becomes their source.
- Version control records who wrote what and when. You always know where information came from, and who's accountable.
- Review before publishing keeps a person in charge of what counts as true.

## Regular docs vs docs as code
There are a few important differences between regular docs and docs as code that make this approach effective for both effective automation and keeping people in charge of facts. 

| | Google Docs, Word, WPS | Docs as code |
|---|---|---|
| Formatting | Text mixed with hidden formatting | Plain text with visible formatting marks |
| Version history | Per document, often lost when files are copied | Every change to every file, kept permanently |
| Review | Comments inside the document | Comment history for every version |
| Use by AI tools | Formatting has to be stripped out first | Text and labels can be read as is |
| Proprietary tools | Doc type is tied to writing tool | Can be read and authored independent of tool type |
| Metadata | Hidden, predetermined, partially editable | Visible, you control |
| Taxonomy | Unstructured or in random folders | Structured for use by people and machines |

## People and machines
People and AI tools often read and use the same files. They need different things from them, but they have to work for both audiences.

| | People | Machines (AI tools and agents) |
|---|---|---|
| What they need | A mental model: what it is, why it matters, how it works. | Accurate, structured, labeled information. |
| How they read | Use formatting and layout to navigate information | Read text and labels. They don't see layout or font size (Ferri Benedetti, 2025) |
| What matters most | Accuracy, clarity, relevance, provenance (the source) | Consistent structure and metadata |

**What they share:** Both do better with one topic per file, clear headings, and plain language.

**The rule to follow:** [Write for people first](https://passo.uno/writing-for-llms-ai-chatbots/). Then make the content easy for machines to reach and read. One set of well-made documents can serve both.

## Reading

**[What docs as code really means](https://passo.uno/what-docs-as-code-means/).** | *Ferri Benedetti, Fabrizio. 2024*

**What it's about:** A documentation engineer argues that docs as code isn't just a set of tools. It means treating writing as part of the product, with the same review, care, and respect as the code.

**Why read it:** It makes the case that writing is infrastructure, not decoration, and that the people who write it belong at the center of the work.

**What to think about:** The author writes for software teams. Where do his points apply to communications work, and where don't they? Notice where he argues without giving evidence.

**What to read:** Read the whole post.

## In class

[Build 1: Trace one fact](../builds/510A-00-01-docs-as-code-build.md). Map every copy of one fact, change it, and redraw the map with one source.

## Index


1. **Sheet 1: Docs as Code** (this sheet)
2. [Sheet 2: Defining the Problem](510A-00-02-problem.md)
3. [Sheet 3: Markdown](510A-00-03-markdown.md)
4. [Sheet 4: Metadata](510A-00-04-metadata.md)
5. [Sheet 5: YAML and Frontmatter](510A-00-05-yaml-frontmatter.md)
6. [Sheet 6: Schemas](510A-00-06-schema.md)
7. [Sheet 7: How YAML and Markdown Make a Unit of Knowledge](510A-00-07-knowledge-unit.md)
8. [Sheet 8: GitHub for Writers](510A-00-08-github.md)
9. [Sheet 9: GitHub Desktop for Writers](510A-00-09-github-desktop.md)
10. [Sheet 10: VS Code for Writing Markdown](510A-00-10-vs-code.md)

[Glossary](510A-00-glossary.md): every term, A to Z

[Markdown cheat sheet](markdown-cheat-sheet.md): every Markdown mark, by Matt Cone, [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[Sheet index](README.md)
