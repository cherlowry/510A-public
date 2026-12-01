---
sheet_id: 510A-00-05-yaml-frontmatter
course: 510A
title: YAML and Frontmatter
summary: >
  How to write metadata into a file as YAML frontmatter, and how to
  avoid the most common errors.
topics:
  - markdown-yaml
  - provenance
week: 0
sequence: 5
author: CM Lowry
created: 2026-11-25
updated: 2026-11-27
ai_use: edited
status: draft
version: 2.0
license: CC BY-NC 4.0
---

# YAML and Frontmatter

YAML, which stands for Yet Another Markdown Language (really), is a simple way to write facts as labeled pairs. In this class, we will use it to write metadata at the top of our markdown files. This is known as *frontmatter*.

When writing frontmatter: 

- Nothing can come before it in your document, not even a blank line.
- It starts and ends with a line of **three dashes**: `---`

**Example: a Markdown file with frontmatter**

```markdown
---
title: Brand voice guide
author: CM Lowry
updated: 2026-11-25
status: draft
---

# Brand voice guide

Our voice is plain, warm, and direct.
```

Everything between the two `---` lines is metadata. Everything after the second `---` is the content.

> **Dashes or backticks?** In these sheets, examples sit inside **code blocks**, which start and end with three backticks: ```` ``` ````. A code block is a Markdown feature that shows text exactly as typed, and the word after the opening backticks, like `yaml`, labels what's inside. The backticks aren't part of your file. In a real file, frontmatter starts and ends with three dashes: `---`.


Five rules cover almost everything you'll write.

1. **One field per line.** Write the key, a colon, a space, then the value.

   ```yaml
   title: Brand voice guide
   author: CM Lowry
   status: draft
   ```

2. **Lists use dashes.** Put each item on its own line, starting with a dash and a space.

   ```yaml
   topics:
     - content-standards
     - vocabulary
   ```

3. **Indents show what belongs to what.** Use spaces, never tabs. Here, `name` and `role` belong to `reviewer` because they're indented under it.

   ```yaml
   reviewer:
     name: Maria Lopez
     role: Legal
   ```

4. **`#` starts a comment.** Machines ignore everything after it on that line. Comments are notes for people.

   ```yaml
   status: draft   # draft, published, or retired
   ```

5. **Quote text that contains a colon.** Without quotes, the second colon confuses the machine reading the file.

   ```yaml
   title: "Brand voice: the basics"
   ```


## Reading

**[Using YAML frontmatter](https://docs.github.com/en/contributing/writing-for-github-docs/using-yaml-frontmatter).** | *GitHub Docs. Updated regularly*

**What it's about:** The guide GitHub's own writers follow. Every Markdown file on GitHub's help site starts with frontmatter, and this page lists each field, what it's for, and the rules for its values.

**Why read it:** It shows frontmatter working at scale on a real docs-as-code site. GitHub also uses a schema to check every page's frontmatter automatically, which is where Sheet 6 picks up.

**What to think about:** Which fields are for people, which are for machines, and which serve both? Which would matter for your own content?

**What to read:** Read "About YAML frontmatter," then the entries for `title`, `shortTitle`, and `intro`. The rest is a reference. Skim the field names to see how many decisions a large team writes down.

### Supplemental reading

**[What is YAML?](https://www.redhat.com/en/topics/automation/what-is-yaml).** | *Red Hat. 2023*

**What it's about:** A short introduction to YAML on its own terms: what it is, its syntax rules, and what it's used for. It explains that the name stresses YAML is for data, not documents.

**Why read it:** It covers the rules in this sheet, plus a few more, outside the context of documentation.

**What to think about:** Red Hat sells automation software that uses YAML, and the second half of the page promotes it. YAML was designed mainly for software settings. What does it mean that writers now use it to describe documents?

**What to read:** Optional. Read "Overview," "YAML syntax," and "YAML syntax example." Skip the sections about Ansible, Kubernetes, and Red Hat products.

## In class

[Build 5: Label your file](../builds/510A-00-05-yaml-frontmatter-build.md). Add frontmatter to your file and check a partner's.

## All 510A sheets


1. [Sheet 1: Docs as Code](510A-00-01-docs-as-code.md)
2. [Sheet 2: Defining the Problem](510A-00-02-problem.md)
3. [Sheet 3: Markdown](510A-00-03-markdown.md)
4. [Sheet 4: Metadata](510A-00-04-metadata.md)
5. **Sheet 5: YAML and Frontmatter** (this sheet)
6. [Sheet 6: Schemas](510A-00-06-schema.md)
7. [Sheet 7: How YAML and Markdown Make a Unit of Knowledge](510A-00-07-knowledge-unit.md)
8. [Sheet 8: GitHub for Writers](510A-00-08-github.md)
9. [Sheet 9: GitHub Desktop for Writers](510A-00-09-github-desktop.md)
10. [Sheet 10: VS Code for Writing Markdown](510A-00-10-vs-code.md)

[Glossary](510A-00-glossary.md): every term, A to Z

[Markdown cheat sheet](markdown-cheat-sheet.md): every Markdown mark, by Matt Cone, [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[Sheet index](README.md)
