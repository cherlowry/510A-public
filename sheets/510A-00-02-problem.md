---
sheet_id: 510A-00-02-problem
course: 510A
title: Defining the Problem
summary: >
  What a problem statement is, why every content project starts with one,
  and how the problem you define shapes your content, metadata, and tools.
topics:
  - human-judgment
  - content-infrastructure
week: 0
sequence: 2
author: CM Lowry
created: 2026-12-01
updated: 2026-12-01
ai_use: edited
status: draft
version: 1.0
license: CC BY-NC 4.0
---

# Defining the Problem

Every content project starts with a problem: someone needs information to do something, and right now they can't get it, trust it, or use it. This sheet covers how to describe that problem before you decide what to build. The sheets that follow, on Markdown, metadata, and schemas, all depend on it.

## What a problem statement is

A problem statement is a short description of who has a problem, what they need to do, and why it matters. You write it before anyone decides on a solution.

Designers often call this a user need statement. Nielsen Norman Group describes it as a summary of who the user is, what they need, and why the need matters to them (Gibbons, 2019). It follows a simple pattern: "[A user] needs [need] in order to accomplish [goal]."

A problem statement describes the problem, not the fix. "We need a chatbot" is a solution. "New staff need to answer customer questions quickly and correctly" is a problem.

## Why the problem comes first

- **It gives every later decision something to answer to.** What you write, which metadata you record, and which tools you use all depend on what the content is for. Without a defined problem, metadata becomes bookkeeping.
- **It keeps the tool from choosing the project.** It's easy to start with "We have an AI tool. What can we do with it?" That's how products end up with features nobody asked for.
- **It keeps the focus on real people.** Without talking to the people who have the problem, it's easy to design for your own habits and preferences instead of theirs. Designers call this self-referential design.

## The parts of a content problem statement

| Part | Question it answers | Example |
|---|---|---|
| **Who** | Who has the problem? Name a real group, not "everyone." | New sales staff at a regional bike company |
| **Task** | What are they trying to do? | Answer customer questions about prices and product names during calls |
| **Information** | What do they need to know to do it? | Current prices, approved product names, the return policy |
| **What goes wrong now** | What happens today? | Answers are scattered across old slide decks and emails, so staff guess or interrupt a manager, and customers get different answers |
| **What good looks like** | How will you know it's solved? | Staff find the current, approved answer in under a minute, and know where it came from |
| **What must never happen** | What's the worst outcome? | Staff quote a price that's out of date or was never approved |

Written together, it reads like this:

> New sales staff need to answer customer questions about prices and product names during calls. Today the answers are scattered across old slide decks and emails, so staff guess or interrupt a manager, and customers get different answers. Success means staff find the current, approved answer in under a minute and know where it came from.

## Does it need AI?

A defined problem lets you ask a question that's easy to skip: does this need AI at all?

Google's guide for teams building AI products suggests that AI is often not the best fit when predictability matters most, when the information rarely changes, when mistakes are costly, or when people don't want the task automated (Google PAIR, 2019). A simpler solution is also easier to build, explain, and fix.

For the bike company, if there are 40 products and prices change twice a year, a well-organized page might solve the problem. An AI assistant might help if staff ask the same question in many different ways, as long as it answers only from approved sources.

The same guide separates **automating** a task, handing it to a machine, from **augmenting** it, helping a person do it better while they stay in charge. Most content problems in this course call for augmenting.

## People and machines

| | People | Machines (AI tools and agents) |
|---|---|---|
| Their role | Talk to the people who have the problem, decide what matters, and decide what must never happen | Help research, summarize interview notes, and test ideas against the problem |
| What they can't do | Skip the problem and still build something useful | Decide which problem is worth solving, or for whom |

**What they share:** Both do better work when the problem is written down. A machine given a clear problem statement can be checked against it. A machine given no problem will work efficiently on whatever you hand it, including the wrong thing.

## How the problem shapes everything after

| The problem decides | Covered in |
|---|---|
| Which sources you write, and what they cover | Sheets 3 and 7 |
| Which metadata fields matter | Sheet 4 |
| What your schema requires | Sheet 6 |
| What you build, and how you test whether it worked | The builds and the course project |

## Why it matters for communications work

- Defining an audience and a purpose is already a core communications skill. A problem statement is that skill, written down so a team and a tool can use it.
- When AI tools make it cheap to build things, deciding what's worth building becomes the valuable skill.
- A written problem statement makes a human decision visible, so someone can be accountable for it.

## Reading

**[User Need Statements: The 'Define' Stage in Design Thinking](https://www.nngroup.com/articles/user-need-statements/).** | *Gibbons, Sarah. 2019*

**What it's about:** A design researcher at Nielsen Norman Group explains user need statements: a short format for saying who has a need, what it is, and why it matters, before anyone designs a solution.

**Why read it:** It gives you a tested format and a way to critique your own statement. Both carry over directly to content projects.

**What to think about:** The article is about designing digital products. What changes when the solution is a set of documents and the tools that read them?

**What to read:** Read "What Are User Need Statements?" and "Format: 3-Part." The process section is optional.

### Supplemental reading

**[User Needs + Defining Success](https://pair.withgoogle.com/chapter/user-needs/).** | *Google PAIR. 2019, updated 2021*

**What it's about:** The first chapter of Google's guide for teams building AI products. It helps teams decide whether AI adds real value, or whether a simpler solution would work as well.

**Why read it:** It's practical about when not to use AI, which is rare in material about AI.

**What to think about:** A company that builds AI wrote this. Notice where it still recommends simpler solutions without AI. Why might it do that?

**What to read:** Optional. Read "Find the intersection of user needs and AI strengths" and "Assess automation vs. augmentation."

## In class

[Build 2: Define the problem](../builds/510A-00-02-problem-build.md). Interview a partner about a real information problem, and write a problem statement a stranger could act on.

## All 510A sheets


1. [Sheet 1: Docs as Code](510A-00-01-docs-as-code.md)
2. **Sheet 2: Defining the Problem** (this sheet)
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
