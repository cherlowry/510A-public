---
sheet_id: 510A-00-03-markdown
course: 510A
title: Markdown
summary: >
  What Markdown is, why structure matters more than formatting for
  reuse and AI tools, and the handful of marks you need.
topics:
  - markdown-yaml
week: 0
sequence: 3
author: CM Lowry
created: 2026-11-25
updated: 2026-11-28
ai_use: edited
status: draft
version: 1.1
license: CC BY-NC 4.0
---

# Markdown

Markdown is a simple set of characters you add to plain text documents to indicate structure. 

**Markdown marks what each part is, not how it looks.**

- **Structure** is what each part is and how the parts relate. A level 1 heading ranks above a level 2 heading. A bullet marks one point in a list.
- **Formatting** is how the document looks: font, size, color, spacing.

You set a document's *structure* with Markdown. The tool that displays the file decides the *formatting*.

**A quick test:** strip away all the formatting. If you can still tell what every part is, the structure is in the document. If you can't, it only existed in how the document looked.

## Why structure matters more than formatting

Formatting makes a document look right once, for one reader, in one app. Structure turns it into an asset: something you can reuse, search, update, and hand to AI tools without rewriting it.

| | Formatting | Structure |
|---|---|---|
| Who it works for | One reader, in the app that made it | People, screen readers, search, AI tools, and channels that don't exist yet |
| When the file moves | Often lost when it's copied, converted, or opened in another tool | Travels with the text |
| Reusing it | Redo the look by hand for each output | Each output, such as a web page, slide, PDF, or chatbot, applies its own look |
| When a fact changes | Fix every copy | Fix and approve the source once. Every channel gets the same approved words. |

**Example:** In Word or Google Docs, you can make a line large and bold so it looks like a heading. A person sees a heading. A screen reader or an AI tool sees an ordinary bold sentence, with no sign that a new section starts there. Typed as `## Product names`, the line *is* a heading, however each tool chooses to show it. Word processors can mark structure with styles, but only inside their own file format. Markdown puts the structure in the text itself.

Formatting is a cost you pay every time content moves. Structure is an investment that pays back every time it does.

## How it works

This table covers the marks you'll use most. For every mark, see the [Markdown cheat sheet](markdown-cheat-sheet.md) in this repository, by Matt Cone of [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/) ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).

| You type | You get |
|---|---|
| `# Title` | Heading level 1, used once per file for the title |
| `## Section` | Heading level 2 |
| `### Subsection` | Heading level 3 |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `- item` | A bullet point |
| `1. step` | A numbered step |
| `[link text](https://example.com)` | A link |
| `> quoted text` | A block quote |
| `` `code` `` | Text shown exactly as typed, in a code font |

## Why use it

- **It makes your writing reusable.** Plain text isn't tied to one app, so it outlasts the tools you write it in. That's what lets you treat your writing as infrastructure you take with you.
- **Readable as is.** The raw text is easy to read, even unformatted.
- **Works almost everywhere.** Nearly every tool can accept Markdown and produce formatted output.
- **AI tools use it.** AI chat tools usually format their answers in Markdown, and many instruction files for AI agents are Markdown files.

## Where you'll see it

| Where | What Markdown does there |
|---|---|
| AI chat tools | Answers come back with `#` headings, `**bold**`, and lists. When you paste an answer somewhere, you're pasting Markdown. |
| Instructions for AI tools | Style guides, rules, and "skills" that AI agents read are often Markdown files. |
| GitHub | READMEs and documents in repositories are Markdown, shown formatted on the page. |
| Documentation and help sites | Many are built from Markdown files. GitHub's own help site is one example. |
| Notes apps | Obsidian stores notes as Markdown files. Notion can export pages as Markdown. |
| Chat and messaging | Slack, Discord, and similar tools use Markdown-style marks for bold, lists, and code. |

## People and machines
| | People | Machines (AI tools and agents) |
|---|---|---|
| How they use headings | To skim and find the section they need | As labels that say what each section is about, and as places to split a long file into sections they can retrieve one at a time |
| How they see formatting | Size, weight, and spacing | Only the marks in the text. They don't see font size or layout (Ferri Benedetti, 2025). |
| What this means for you | Write clear, specific headings | Use real heading marks (`##`), not just bold text, so the structure is visible to the machine |

**What they share:** Both read the same file. Many AI agent "skills" are mostly Markdown files in folders, so the format you write for people is also the format agents work from.

## Other languages

- **Save files as UTF-8.** That's the text format GitHub and most tools expect. VS Code uses it by default.
- **Type marks in half-width (regular) characters.** Chinese and Japanese keyboards often switch to full-width punctuation. A full-width `＃` or `＊` is a different character, so it won't make a heading or bold text. Switch to half-width or English while you type marks.
- **Bold can fail next to Chinese punctuation.** If the bold text ends in punctuation like `。` or `」` and a character follows with no space, the asterisks show up as plain text. Example: `前面**文字。**继续写`. Move the punctuation outside the marks instead: `前面**文字**。继续写`. Some tools fix this and others don't, so check your preview.
- **Line breaks inside a paragraph can add stray spaces.** Markdown joins the lines of a paragraph, and the result usually displays as a space. In English that's correct. In Chinese or Japanese it puts a gap between characters. Keep each paragraph on one line and let the editor wrap it (VS Code: View > Word Wrap).
- **Right-to-left languages.** Markdown has no setting for text direction. GitHub detects Arabic, Hebrew, and other right-to-left text on its own, but other tools may not. Lines that mix directions can look scrambled in the editor even when they display correctly.
## Limits to know

- [No official body owns Markdown](https://passo.uno/pros-cons-markdown/), so flavors differ. A table may look different from one tool to the next.
- The closest thing to a standard is [CommonMark](https://spec.commonmark.org/).
- GitHub uses [GitHub Flavored Markdown](https://github.github.com/gfm/), which is CommonMark plus extras like tables and task lists.
- It's not built for complex page layout. It's built for structured writing.

## Quick references

Keep one of these open while you write.

| Reference | Best for |
|---|---|
| [Markdown cheat sheet](markdown-cheat-sheet.md), by Matt Cone, from [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/) | A chart of every mark, saved in this repository. Basic marks work everywhere. Extended marks, like tables, work in many tools but not all. |
| [CommonMark help](https://commonmark.org/help/) | A quick reference card and a short interactive tutorial. Good for beginners. |
| [GitHub: Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) | Exactly how Markdown looks on GitHub. |

## Reading

 **[Sustainable Authorship in Plain Text using Pandoc and Markdown](https://doi.org/10.46430/phen0041).** | *Tenen, Dennis, and Grant Wythoff. 2014*

**What it's about:** Two humanities scholars argue that the software you write in shouldn't decide whether your work survives. Write in plain text with Markdown, and your writing stays readable, searchable, and yours long after today's apps are gone.

**Why read it:** It explains why to write this way at all. Plain text keeps your writing readable for decades, keeps you independent of any one company's software, and separates what you say from how it looks.

**What to think about:** The authors write for academics in 2014, before AI tools. Which of their reasons matter even more now that AI reads your files?

**What to read:** Read Objectives, Philosophy, and Principles. The rest is a hands-on tutorial for Pandoc, a tool that converts Markdown into Word, PDF, and HTML. It's optional, and some of its commands may be out of date.

### Supplemental reading

**[Markdown](https://daringfireball.net/projects/markdown/).** | *Gruber, John. 2004*

**What it's about:** Markdown's creator explains what he built and why. His main goal was that a Markdown file should read cleanly as plain text, before any tool formats it.

**Why read it:** It's the original source. It shows that Markdown was designed for readability first, which is why the raw files are easy for both people and machines to read.

**What to think about:** Gruber built Markdown to make writing for the web easier, not to help writers own their work. How did a tool made for one purpose end up serving another?

**What to read:** Optional. Read the Introduction. The rest of the page covers downloads and settings for his original software, which you won't need.

## In class

[Build 3: Mark the meaning](../builds/510A-00-03-markdown-build.md). Label a page by what each part is, write it in Markdown, and find the Markdown in an AI tool's answers.

## Index


1. [Sheet 1: Docs as Code](510A-00-01-docs-as-code.md)
2. [Sheet 2: Defining the Problem](510A-00-02-problem.md)
3. **Sheet 3: Markdown** (this sheet)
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
