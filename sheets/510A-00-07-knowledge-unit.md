---
sheet_id: 510A-00-07-knowledge-unit
course: 510A
title: Topics
summary: >
  What a topic is, what it contains, and why a topic, not a document,
  is the unit that people trust and AI tools use.
subjects:
  - content-infrastructure
  - content-standards
  - provenance
  - retrieval
week: 0
sequence: 7
author: CM Lowry
created: 2026-11-25
updated: 2026-12-02
ai_use: edited
status: draft
version: 1.0
license: CC BY-NC 4.0
---

# Topics

A **topic** is a unit of knowledge about one subject. It's complete enough for a person to understand or a machine to use on its own.

In this course, we will write topics, and each one will be a Markdown file with frontmatter. These files will serve as a **knowledge base** for your content project. A knowledge base is the content in a content pipeline: the facts and information the pipeline uses to build things, answer questions, and do other tasks. Your topics are your project's source of epistemic truth.

A topic can be a few lines or several pages. It might be:

- A term and its definition
- An explainer about how something works or why it matters
- A policy or a set of rules
- A profile of a product, a place, an event, or a person
- A set of steps for doing something

## What a topic contains

A topic has two parts.

**Metadata** (YAML frontmatter) says who stands behind the topic, when it was last updated, whether it's final, and what it's about. This is the topic's provenance and labels.

**Content** (Markdown) is the knowledge itself. Good content usually has:

- **A core idea.** One subject, named in the title and stated in the first lines. Everything in the topic serves that idea.
- **Supporting details.** The facts, reasons, and examples that explain the core idea, including the words that say why.
- **Boundary information, if relevant.** What the topic leaves out, so people and machines know where this topic ends and another one begins.

Here's where each part lives in a file. This example is short so it fits on the page. Most topics in your project will be longer.

```
---                                  ┐
title: Product name rules            │  METADATA (YAML frontmatter)
author: CM Lowry                     │  Who stands behind it, when,
updated: 2026-11-25                  │  whether it's final, and
status: published                    │  what it's about
subjects: [vocabulary]               │
---                                  ┘
# Product name rules                 ┐  CONTENT (Markdown)
                                     │
The product is called Lumen.         │  Core idea:
Never "the Lumen app" or "LUMEN."    │  one subject, stated first
                                     │
## Why                               │  Supporting details:
Short names are easier to say        │  the reason, explained
and search for.                      │
                                     │
## Not covered here                  │  Boundary (if relevant):
Product names in other languages.    ┘  where this topic ends
```

## Topics and documents

A **document** is a print-era idea. It's a container, like a report, a manual, or a handbook. It has a first page and a last page, and it expects you to read in order. One document can hold many topics.

On the web and in AI tools, people rarely read in order. They arrive from a search, a link, or an AI answer that uses one piece of a larger source. Mark Baker calls this "[every page is page one](https://blog.adobe.com/en/publish/2013/10/10/7-principles-for-designing-help-topics-in-the-age-of-the-web)."  It works wherever the reader starts. 

| | Document | Topic |
|---|---|---|
| **Defined by** | Its container | Its subject |
| **Structure** | Linear: one page follows another | Modular: no set order |
| **Read** | In order, start to finish | From wherever the reader arrives |
| **Connected by** | Page order | Links and shared subjects, so any topic can connect to any other |
| **Length** | As long as the container holds | As long as the subject needs |

Topics work like building blocks. Each one is complete on its own, so you can combine and link them in many ways: into a web page, a guide, or an answer from an AI tool.

## People and machines

**People need** a [mental model](https://www.dbreunig.com/2026/05/31/what-do-humans-need-from-docs.html). What is this, why does it work this way, and what was left out on purpose.

**Machines need** accurate content with clear structure and labels. They [don't see layout](https://passo.uno/writing-for-llms-ai-chatbots/), and they struggle with the big picture (Ferri Benedetti, 2025).

**Both need** the words that explain why. [In one test](https://passo.uno/write-docs-llms-language/), shortened versions that cut those connecting words made AI answers worse.

So write one topic for people, then add structure and metadata so machines can use it too. Don't write a separate version for machines.

## Reading

**[7 Principles for Designing Help Topics in the Age of the Web](https://blog.adobe.com/en/publish/2013/10/10/7-principles-for-designing-help-topics-in-the-age-of-the-web).** | *Baker, Mark. 2013*

**Context:** Baker wrote this in 2013 for technical writers who wrote help content. The web had changed how people found that content. Readers no longer started at page one of a manual. They arrived from a search, anywhere in the content. AI tools work the same way today: they use one topic to answer a question. As you read, think of "help topic" as any topic.

**What it's about:** Seven traits of a topic that works on its own. It is self-contained, has one specific purpose, follows a consistent type, establishes its own context, assumes a capable reader, stays at one level of detail, and links to related topics.

**Why read it:** It's a short, clear list of what makes a topic a good building block. Several principles match ideas in this sheet: one specific purpose (the core idea), self-contained (building blocks), and linking richly (connections between topics).

**What to think about:** Baker wrote for people arriving from a search engine. Which of the seven principles matter most when the reader is an AI tool? Which matter most for a person?

**What to read:** The whole post. It's about 1,400 words. You can skip the short introduction about Adobe products.

### Supplemental reading

**[Evergreen notes should be atomic](https://notes.andymatuschak.org/Evergreen_notes_should_be_atomic).** | *Matuschak, Andy. Undated*

A short note about size. Each note should be about one thing, and cover it fully. Notes that are too broad and notes that are too broken up both cause problems.

**[Should you write documentation differently for LLMs?](https://passo.uno/writing-for-llms-ai-chatbots/).** | *Ferri Benedetti, Fabrizio. 2025*

A current look at whether writing for AI tools needs new rules. His answer is mostly no: clear structure, good labels, and content written for people work for machines too.

## In class

[Build 7: Make it stand alone](../builds/510A-00-07-knowledge-unit-build.md). Write one topic yourself and test whether it makes sense on its own.

## All 510A sheets


1. [Sheet 1: Docs as Code](510A-00-01-docs-as-code.md)
2. [Sheet 2: Defining the Problem](510A-00-02-problem.md)
3. [Sheet 3: Markdown](510A-00-03-markdown.md)
4. [Sheet 4: Metadata](510A-00-04-metadata.md)
5. [Sheet 5: YAML and Frontmatter](510A-00-05-yaml-frontmatter.md)
6. [Sheet 6: Schemas](510A-00-06-schema.md)
7. **Sheet 7: Topics** (this sheet)
8. [Sheet 8: GitHub for Writers](510A-00-08-github.md)
9. [Sheet 9: GitHub Desktop for Writers](510A-00-09-github-desktop.md)
10. [Sheet 10: VS Code for Writing Markdown](510A-00-10-vs-code.md)

[Glossary](510A-00-glossary.md): every term, A to Z

[Markdown cheat sheet](markdown-cheat-sheet.md): every Markdown mark, by Matt Cone, [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[Sheet index](README.md)
