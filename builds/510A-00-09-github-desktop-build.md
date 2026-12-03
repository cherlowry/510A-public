---
build_id: 510A-00-09-github-desktop-build
course: 510A
title: "Build: Commit and Push"
pairs_with: 510A-00-09-github-desktop
format: pairs
time: 40 minutes
tools: GitHub Desktop
author: CM Lowry
updated: 2026-11-30
status: draft
---

# Build: Commit and Push

**510A · Build 9 · For [Sheet 9: GitHub Desktop for Writers](../sheets/510A-00-09-github-desktop.md)**

> **Goal:** Connect your repository to your computer and practice the everyday loop of pulling, editing, reviewing, committing, and pushing, with commit notes a teammate can read.

## What you need

- GitHub Desktop, installed and signed in
- Your repository from [Build 8](510A-00-08-github-build.md)

## How you'll work

Pairs. Each partner works in their own repository, then reads the other's history.

## Steps

1. **Write first (alone, 3 minutes).** Write down three small changes you'll make to your files, one idea each.
   - *Why:* One idea per change means one clear commit note per change.
2. **Get the repo onto your computer (5 minutes).** **In GitHub Desktop:**
   1. Go to **File > Clone Repository**.
   2. Pick your repository. Choose a folder you'll remember, like Documents.
   3. Click **Clone**.
   - *Why:* Cloning makes your local copy: a regular folder on your computer, connected to your repository on GitHub. You only clone once. After that, you pull to get updates.
   - *How you know it worked:* Your repository's name shows under **Current Repository** in the top bar, and the folder is where you chose.
3. **Run the loop three times (20 minutes).** For each change from step 1:
   1. **In GitHub Desktop:** click **Fetch origin** in the top bar. If it changes to **Pull origin**, click it.
      - *Why:* This checks GitHub for changes your computer doesn't have yet, like the edits you made on the website in Build 8.
   2. **In GitHub Desktop:** choose **Repository > Open in Visual Studio Code**.
      - *Why:* This opens the repository folder itself, so you edit your local copy and not a file somewhere else.
   3. **In VS Code:** make the change and save.
      - *Why:* Saving works the same as always. GitHub Desktop notices the saved file on its own.
   4. **In GitHub Desktop:** look at the **Changes** list. Click each file to see what changed.
      - *Why:* This is your review. Read every change before it becomes part of the record.
   5. **In GitHub Desktop:** in the **Summary** box, write a note that says what changed, like `Fix product name in FAQ`. Click **Commit to main**.
      - *How you know it worked:* The Changes list says **No local changes**. The commit is saved, but only on your computer.
   6. **In GitHub Desktop:** click **Push origin**.
      - *Why:* This sends your commit to GitHub.
      - *How you know it worked:* The button in the top bar goes back to **Fetch origin**.
   7. **On github.com:** refresh your repository page.
      - *How you know it worked:* Your change and your commit note are there.
4. **Read each other's history (10 minutes).** **On github.com:** open your partner's repository and read their commit notes. Could a new teammate tell what changed and why, without opening the files?

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] Your three commits appear in the **History** tab
- [ ] The top bar no longer offers **Push origin**
- [ ] Your changes show up on GitHub
- [ ] Your partner could understand your commit notes

## Watch for

- **Vague notes.** "Updates" tells a reader nothing. Say what changed.
- **One big commit.** One idea per commit makes the history easy to read.
- **Committed but not pushed.** If your change isn't on GitHub, look at the top bar. If it says **Push origin**, click it.
- **Editing the wrong copy.** If GitHub Desktop doesn't show your change, you may have saved a file outside the repository folder. Open files with **Repository > Open in Visual Studio Code**.
- **A file called `.DS_Store`.** Your Mac makes it on its own. Uncheck it before you commit.
- **Traveling.** Committing works without internet. If GitHub is unreliable where you are, such as mainland China, keep committing and push when you can connect.

---

[Build 1](510A-00-01-docs-as-code-build.md) · [Build 2](510A-00-02-problem-build.md) · [Build 3](510A-00-03-markdown-build.md) · [Build 4](510A-00-04-metadata-build.md) · [Build 5](510A-00-05-yaml-frontmatter-build.md) · [Build 6](510A-00-06-schema-build.md) · [Build 7](510A-00-07-knowledge-unit-build.md) · [Build 8](510A-00-08-github-build.md) · **Build 9** · [Build 10](510A-00-10-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
