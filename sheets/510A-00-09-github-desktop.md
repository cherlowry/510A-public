---
sheet_id: 510A-00-09-github-desktop
course: 510A
title: GitHub Desktop for Writers
summary: >
  What GitHub Desktop does, the everyday loop for saving and sharing
  writing, and how it lets you review every change before it's recorded.
subjects:
  - github
  - human-judgment
week: 0
sequence: 9
author: CM Lowry
created: 2026-11-25
updated: 2026-11-25
ai_use: edited
status: draft
version: 1.0
license: CC BY-NC 4.0
---

# GitHub Desktop for Writers

GitHub Desktop is an app on your computer that moves your work between your computer and GitHub. GitHub (Sheet 8) is the website where your repository lives. GitHub Desktop is where you manage your files day to day. You need both.

You don't need to type any commands. You see what changed, describe it, and send it to GitHub with a few clicks.

## Save, commit, and push

These are three different steps.

| Step | Where | What it does |
|---|---|---|
| **Save** | Your editor, such as VS Code | Saves the file on your computer, the same as always |
| **Commit** | GitHub Desktop | Saves a labeled snapshot of your changes on your computer. Think of it as "save with a caption." |
| **Push** | GitHub Desktop | Sends your commits to GitHub |

- GitHub Desktop notices every file you save in your repository folder. You don't have to add files to it.
- Nothing leaves your computer until you push. A commit that isn't pushed exists only on your computer, so push right after you commit.

## When to commit

Commit when you've done something worth keeping a version of: you finished a draft, added a section, or made a significant edit. You don't need to commit every time you save. Keep each commit to one change, with a note that says what changed.

## The everyday loop

```
 Pull  →  Edit  →  Review  →  Commit  →  Push
  ↑                                        │
  └────────────────────────────────────────┘
```

1. **Pull.** Get the latest version from GitHub.
2. **Edit.** Write in your editor, such as VS Code (Sheet 10).
3. **Review.** Look at the Changes list in GitHub Desktop.
4. **Commit.** Save a snapshot with a note.
5. **Push.** Send it to GitHub.

## People and machines

GitHub Desktop is a tool for the person. It turns each save into a deliberate step: you look at what changed, then you put your name and a note on it.

That matters when AI tools work in the same folder. If an AI tool edits your files, the changes show up in GitHub Desktop just like your own edits. You can read every line before you commit. Nothing becomes part of the record until a person approves it.

## Why it matters for communications work

- Every commit is a small act of review and sign-off.
- Clear commit notes become a readable log of decisions.
- You can work on writing without learning command-line tools.

## Not covered here

- Branches and merge conflicts. These help teams of developers who work on the same files at the same time. You don't need them when you work in your own repository.

## In class

[Build 9: Commit and push](../builds/510A-00-09-github-desktop-build.md). Practice the everyday loop with commit notes a teammate can read.

## All 510A sheets


1. [Sheet 1: Docs as Code](510A-00-01-docs-as-code.md)
2. [Sheet 2: Defining the Problem](510A-00-02-problem.md)
3. [Sheet 3: Markdown](510A-00-03-markdown.md)
4. [Sheet 4: Metadata](510A-00-04-metadata.md)
5. [Sheet 5: YAML and Frontmatter](510A-00-05-yaml-frontmatter.md)
6. [Sheet 6: Schemas](510A-00-06-schema.md)
7. [Sheet 7: Topics](510A-00-07-knowledge-unit.md)
8. [Sheet 8: GitHub for Writers](510A-00-08-github.md)
9. **Sheet 9: GitHub Desktop for Writers** (this sheet)
10. [Sheet 10: VS Code for Writing Markdown](510A-00-10-vs-code.md)

[Glossary](510A-00-glossary.md): every term, A to Z

[Markdown cheat sheet](markdown-cheat-sheet.md): every Markdown mark, by Matt Cone, [The Markdown Guide](https://www.markdownguide.org/cheat-sheet/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[Sheet index](README.md)
