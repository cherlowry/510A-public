---
sheet_id: 510A-00-04-metadata
course: 510A
title: Metadata
summary: >
  What metadata is, how each field you choose unlocks something your
  content can do, and why you, not the AI tool, decide what that is.
topics:
  - content-infrastructure
  - classification
  - provenance
  - human-judgment
week: 0
sequence: 4
author: CM Lowry
created: 2026-11-27
updated: 2026-11-28
ai_use: edited
status: draft
version: 1.1
license: CC BY-NC 4.0
---

# Metadata

Metadata is information *about* a document, apart from the content itself. For example:  
- author name
- date and time created
- topics or categories
- publication status

You can see metadata at the top of this document, above the content you're reading right now.  Metadata turns a document into an information asset: something people and tools can find, sort, check, and reuse. 

Each piece of metadata is a **field**: a label and a value, like `status: published`.

```yaml
title: Product name rules
author: CM Lowry
updated: 2026-11-25
status: published
topics: [vocabulary]
```

## People and machines
Both people and machines use metadata to decide what to do with a document. Good metadata depends on someone deciding, ahead of time, what purpose each field has for people, machines or both. 

- **People** can read metadata to find and assess information. People need fields that answer the questions they actually ask. 
- **Machines** like AI tools, search engines, and websites, can use metadata to decide which actions to take, depending on the goal. Machines need fields that help them complete tasks correctly. 

Here is an example of how each might use a metadata field: 

| Field | People can | Machines can |
|---|---|---|
| `title` | Recognize the document | Return it accurately in a search |
| `author` | Decide whether to trust it | Name the author in a response |
| `updated` | Check that it's current | Use the latest of several versions |
| `status` | Know whether it's final | Only show approved answers in a response |
| `topics` | Find documents on a subject | Pick the right files for a question |
| `audience` | Find what applies to them | Give different answers to different audiences |
| `license` | Know whether they can reuse it | Draft only from content it's allowed to reuse |
| `ai_use` | Know how the document was made | Tell users whether AI helped write a source |

**You are the source. AI is the tool.** The AI tool doesn't decide what's true, current, approved, or licensed to use. You decide that, by applying the right metadata to documents. That's the difference between working from a source you manage and typing prompts into a tool that returns unverified information from an unknown source.

## Metadata answers a defined problem

There's no single right set of fields. Good metadata is the answer to a problem you've defined: what people and machines need to do with your content.

The same document can need different metadata for different purposes. A brand guide printed for a new-hire binder may need only a title and a date. The same guide used by an AI tool that answers staff questions also needs a `status`, so the tool can skip drafts and answer only from approved rules.

That's why the problem comes first and the fields follow. [Sheet 2](510A-00-02-problem.md) covers how to define the problem. In class, you'll practice turning a purpose into fields ([Build 4](../builds/510A-00-04-metadata-build.md)).

## Types of metadata

Here are three common categories of metadata ([Riley, 2017](https://www.niso.org/publications/understanding-metadata-2017)):

| Kind | What it does | Examples from this course |
|---|---|---|
| **Descriptive** | Helps people find a document and understand what it's about | `title`, `summary`, `topics` |
| **Administrative** | Helps people manage a document: who made it, when, its status, and how it can be reused | `author`, `created`, `updated`, `status`, `ai_use`, `license` |
| **Structural** | Shows how a document relates to others | `week`, `sequence` |

## Metadata and schemas

A *schema* is a file that lists your metadata fields and the words allowed in each one. It keeps labels and values consistent across files, which they need to be useful.

A schema is to metadata what a style guide is to writing: one agreed way of doing things, applied across a whole project.

## Reading

**[Understanding Metadata: What is Metadata, and What is it For?](https://groups.niso.org/higherlogic/ws/public/download/17446/Understanding%20Metadata.pdf).** | *Riley, Jenn. 2017*

**What it's about:** A primer from NISO, a US standards organization for information. It explains what metadata is, the main kinds, and how metadata is stored, shared, and standardized, with many examples. When she wrote it, the author was associate dean of digital initiatives at McGill University Library.

**Why read it:** It's the source for this sheet's three kinds of metadata. It also shows that metadata is a long-standing professional practice, not something invented for AI.

**What to think about:** Riley writes mostly for libraries, archives, and museums. Which of her ideas carry over to an organization's documents and the AI tools that read them?

**What to read:** Pages 1-7, through "Types of Metadata." The rest covers metadata standards used in libraries and is optional.

## In class

[Build 4: Questions before fields](../builds/510A-00-04-metadata-build.md). Work backward from what you want an AI tool to do, to the fields you need.

## All 510A sheets


1. [Sheet 1: Docs as Code](510A-00-01-docs-as-code.md)
2. [Sheet 2: Defining the Problem](510A-00-02-problem.md)
3. [Sheet 3: Markdown](510A-00-03-markdown.md)
4. **Sheet 4: Metadata** (this sheet)
5. [Sheet 5: YAML and Frontmatter](510A-00-05-yaml-frontmatter.md)
6. [Sheet 6: Schemas](510A-00-06-schema.md)
7. [Sheet 7: How YAML and Markdown Make a Unit of Knowledge](510A-00-07-knowledge-unit.md)
8. [Sheet 8: GitHub for Writers](510A-00-08-github.md)
9. [Sheet 9: GitHub Desktop for Writers](510A-00-09-github-desktop.md)
10. [Sheet 10: VS Code for Writing Markdown](510A-00-10-vs-code.md)

[Glossary](510A-00-glossary.md): every term, A to Z

[Markdown cheat sheet](markdown-cheat-sheet.md): every Markdown mark, by Matt Cone, [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[Sheet index](README.md)
