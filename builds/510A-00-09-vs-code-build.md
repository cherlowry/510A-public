---
build_id: 510A-00-09-vs-code-build
course: 510A
title: "Build: Find Every Name"
pairs_with: 510A-00-09-vs-code
format: on your own, with a partner for comparing
time: 25 minutes
tools: VS Code, GitHub Desktop
author: CM Lowry
updated: 2026-12-26
status: published
---

# Build: Find Every Name

**510A · Week 5 build · For [Sheet 9: VS Code for Writing Markdown](../sheets/510A-00-09-vs-code.md)**

> **Goal:** Find every name you use for the same thing, choose the one your system should use, and start your terms list.

## What you need

- Your repository, with the topics you've written so far

## How you'll work

Search your own repository, then compare with a partner.

Shortcuts are for Mac. On Windows, use **Ctrl** instead of **Cmd**.

## Steps

1. **Write first (3 minutes).** Pick one important term in your topics, like a product name or a role. List every other way people say it.
2. **Search every file (6 minutes).** Open your repository from GitHub Desktop with **Repository > Open in Visual Studio Code**. Press **Cmd+Shift+F**. Search for each version from step 1, and write down how many times each one appears.
3. **Decide (pairs, 4 minutes).** Tell your partner which version your system should use, and why. Which versions are fine to understand but not to write? Which should never appear?
4. **Start your terms list (7 minutes).** Create a file called `terms.yml`, and add your first entry:

   ```yaml
   - preferred: grower
     variants: [farmer, producer]
     avoid: [supplier]
     definition: A person or farm that raises the flowers we sell
   ```

5. **Make it consistent (3 minutes).** Change the other versions in your topics to the preferred term.
6. **Commit and push (2 minutes).** Write a note like `Use "grower" consistently`.

Your terms list and your subjects list do different jobs. `subjects.yml` labels what a topic is about, so it can be found. `terms.yml` tells the AI which words to use when it writes.

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] `terms.yml` has at least one full entry
- [ ] Your term is used the same way in every topic
- [ ] The change is committed and pushed

## Watch for

- **Committing in VS Code.** VS Code has its own Source Control panel. In this course, commit with GitHub Desktop so all review happens in one place.
- **Changing a word inside another word.** Searching for `grow` also finds `grower`. Check each match before you change it.

---

[Week 1: Trace one fact](510A-00-01-docs-as-code-build.md) · [Week 2: Set up your repository](510A-00-08-github-build.md) · [Week 2: Define the problem](510A-00-02-problem-build.md) · [Week 3: Write your first topic](510A-00-07-knowledge-unit-build.md) · [Week 4: Agree on the rules](510A-00-06-schema-build.md) · **Week 5: Find every name**

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
