---
build_id: 510A-00-10-vs-code-build
course: 510A
title: "Build: Find Every Name"
pairs_with: 510A-00-10-vs-code
format: pairs
time: 35 minutes
tools: VS Code, GitHub Desktop
author: CM Lowry
updated: 2026-11-30
status: draft
---

# Build: Find Every Name

**510A · Build 10 · For [Sheet 10: VS Code for Writing Markdown](../sheets/510A-00-10-vs-code.md)**

> **Goal:** Set up VS Code for writing, then use search across files to find every name used for the same thing and make your files consistent.

## What you need

- VS Code, installed
- Your repository from [Build 9](510A-00-09-github-desktop-build.md), on your computer

## How you'll work

Pairs. Partners agree on one term to check across both repositories.

Shortcuts are for Mac. On Windows, use **Ctrl** instead of **Cmd**.

## Steps

1. **Write first (alone, 3 minutes).** Pick one important term in your files, like a product name or a role. List every other way people say it.
2. **Open your repo (5 minutes).** From GitHub Desktop, go to **Repository > Open in Visual Studio Code**. Your files should appear in the Explorer on the left.
3. **Set up the view (5 minutes).**
   - Open a file and press **Cmd+K**, then **V**, for a side-by-side preview.
   - Turn on word wrap if long lines run off the screen: **View > Word Wrap**.
   - Optional: to show menus in another language, open the Command Palette (**Cmd+Shift+P**), type `Configure Display Language`, and choose one.
4. **Search every file (10 minutes).** Press **Cmd+Shift+F**. Search for each version of your term from step 1. Write down how many times each one appears.
5. **Make it consistent (7 minutes).** Choose the preferred term. Change the others. Save with **Cmd+S**. A dot on a file's tab means it has unsaved changes.
6. **Commit (5 minutes).** In GitHub Desktop, commit with a note like `Use "grower" consistently`, then push.

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] Your repo folder is open and its files show in the Explorer
- [ ] You can open the side-by-side preview
- [ ] Your term is used the same way in every file
- [ ] The change is committed and pushed

## Watch for

- **Committing in VS Code.** VS Code has its own Source Control panel. In this course, commit with GitHub Desktop so all review happens in one place.
- **Changing a word inside another word.** Searching for `grow` also finds `grower`. Check each match before you change it.

---

[Build 1](510A-00-01-docs-as-code-build.md) · [Build 2](510A-00-02-problem-build.md) · [Build 3](510A-00-03-markdown-build.md) · [Build 4](510A-00-04-metadata-build.md) · [Build 5](510A-00-05-yaml-frontmatter-build.md) · [Build 6](510A-00-06-schema-build.md) · [Build 7](510A-00-07-knowledge-unit-build.md) · [Build 8](510A-00-08-github-build.md) · [Build 9](510A-00-09-github-desktop-build.md) · **Build 10**

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
