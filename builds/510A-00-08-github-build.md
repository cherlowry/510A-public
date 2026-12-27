---
build_id: 510A-00-08-github-build
course: 510A
title: "Build: Set Up and Commit"
pairs_with: 510A-00-08-github
format: pairs
time: 60 minutes
tools: GitHub Desktop, VS Code, the GitHub website
author: CM Lowry
updated: 2026-12-08
status: draft
---

# Build: Set Up and Commit

**510A · Build 8 · For [Sheet 8: GitHub for Writers](../sheets/510A-00-08-github.md)**

> **Goal:** Set up a private repository for your work, share it with your instructor, and practice pulling, saving, committing, and pushing, with commit notes a teammate can read.

## What you need

- A GitHub account. Create one at github.com if you don't have one. Use a username you'd be comfortable showing an employer.
- GitHub Desktop, installed and signed in to your GitHub account
- VS Code, installed ([Sheet 9](../sheets/510A-00-09-vs-code.md))
- Your files from earlier builds
- Your instructor's GitHub username

## How you'll work

Pairs. Each partner sets up and works in their own repository, with the other partner checking each step. At the end, partners read each other's history.

## Part 1: Set up your repository (25 minutes)

1. **Write first (alone, 3 minutes).** Name your repository, using lowercase and hyphens, like `brand-rules`. Write one sentence saying what it will hold.
   - *Why:* The name and that sentence are the first things a person or an AI tool learns about your repository.
2. **Create the repository (5 minutes).** **In GitHub Desktop:**
   1. Go to **File > New Repository**.
   2. Enter the name. Paste your sentence into **Description**.
   3. For **Local path**, choose a folder you'll remember, like Documents.
   4. Check **Initialize this repository with a README**.
   5. Click **Create repository**.
   - *Why:* This creates your local repository: a regular folder on your computer that GitHub Desktop keeps track of.
   - *How you know it worked:* Your repository's name shows under **Current Repository** in the top bar.
3. **Add your files (5 minutes).**
   1. **In GitHub Desktop:** choose **Repository > Show in Finder** (on Windows, **Show in Explorer**).
   2. Copy your `.md` files from earlier builds into that folder.
   3. **In GitHub Desktop:** look at the **Changes** list. Your files are there. In the **Summary** box, write `Add topics from earlier builds`. Click **Commit to main**.
   - *Why:* Your files are now part of your history, but only on your computer.
   - *How you know it worked:* The Changes list says **No local changes**.
4. **Publish it to GitHub (5 minutes).** **In GitHub Desktop:** click **Publish repository** in the top bar. Leave **Keep this code private** checked. Click **Publish repository**.
   - *Why:* This creates your remote repository on GitHub and sends your commits there. Private means only you, and the people you invite, can see it.
   - *How you know it worked:* **On github.com,** your repository has a **Private** label, and your files are in it.
5. **Invite your instructor (5 minutes).** **On github.com:** open your repository, go to **Settings > Collaborators**, click **Add people**, and enter your instructor's GitHub username.
   - *Why:* Your instructor needs to see your work, and a private repository is visible only to the people you invite.
   - *How you know it worked:* Your instructor's username appears under Collaborators, as pending until they accept.

## Part 2: Practice the everyday steps (25 minutes)

6. **Write first (alone, 3 minutes).** Write down three small changes you'll make to your files, one idea each.
   - *Why:* One idea per change means one clear commit note per change.
7. **Run the steps three times (20 minutes).** For each change from step 6:
   1. **In GitHub Desktop:** click **Fetch origin** in the top bar. If it changes to **Pull origin**, click it.
      - *Why:* This checks GitHub for changes your computer doesn't have yet.
   2. **In GitHub Desktop:** choose **Repository > Open in Visual Studio Code**.
      - *Why:* This opens the repository folder itself, so you edit the files in your local repository and not somewhere else.
   3. **In VS Code:** make the change and save.
   4. **In GitHub Desktop:** look at the **Changes** list. Click each file to see what changed.
      - *Why:* This is your review. Read every change before it becomes part of the record.
   5. **In GitHub Desktop:** in the **Summary** box, write a note that says what changed, like `Fix product name in FAQ`. Click **Commit to main**.
      - *How you know it worked:* The Changes list says **No local changes**.
   6. **On github.com (first time through only):** refresh your repository page.
      - *Why:* To see that a commit stays on your computer until you push.
      - *What you'll see:* The old version. Your change isn't on GitHub yet.
   7. **In GitHub Desktop:** click **Push origin**.
      - *Why:* This sends your commit to GitHub.
      - *How you know it worked:* The button in the top bar goes back to **Fetch origin**.
   8. **On github.com:** refresh your repository page.
      - *How you know it worked:* Your change and your commit note are there.

## Part 3: Read each other's history (10 minutes)

8. **Invite your partner.** **On github.com:** invite your partner the same way you invited your instructor in step 5. Your partner accepts the invitation from their email or GitHub notifications.
   - *Why:* Anyone you invite can also edit your files. In class, that's fine. At work, you'd decide who gets that access.
9. **Read your partner's history.** **On github.com:** open your partner's repository. Click a file, then **History**. Click a commit to see exactly what changed. Removed text shows in red, and added text shows in green.
   - *Why:* This history is provenance: who changed what, and when.
   - Could a new teammate tell what changed and why from the commit notes alone, without opening the files?

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] Your repository is private, and your instructor is invited as a collaborator
- [ ] Your files from earlier builds are on GitHub
- [ ] Your three commits appear in the **History** tab, with notes that say what changed
- [ ] You can find who last changed a file, and when
- [ ] A frontmatter block shows as a small table at the top of your files on GitHub

## Watch for

- **Vague notes.** "Updates" tells a reader nothing. Say what changed.
- **One big commit.** One idea per commit makes the history easy to read.
- **Committed but not pushed.** If your change isn't on GitHub, look at the top bar. If it says **Push origin**, click it.
- **Editing outside the repository.** If GitHub Desktop doesn't show your change, you may have saved a file outside the repository folder. Open files with **Repository > Open in Visual Studio Code**.
- **Pull origin where you expected Push origin.** GitHub has changes your computer doesn't have yet, such as an edit made on the website. Click **Pull origin** first, then push.
- **Not sure which version is current.** The version on GitHub is the official one. Pull to get it.
- **Can't open your partner's repository.** Check that they invited you, and that you accepted the invitation.
- **A file called `.DS_Store`.** Your Mac makes it on its own. Uncheck it before you commit.
- **Traveling.** Committing works without internet. If GitHub is unreliable where you are, such as mainland China, keep committing and push when you can connect.

---

[Build 1](510A-00-01-docs-as-code-build.md) · [Build 2](510A-00-02-problem-build.md) · [Build 3](510A-00-03-markdown-build.md) · [Build 4](510A-00-04-metadata-build.md) · [Build 5](510A-00-05-yaml-frontmatter-build.md) · [Build 6](510A-00-06-schema-build.md) · [Build 7](510A-00-07-knowledge-unit-build.md) · **Build 8** · [Build 9](510A-00-09-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
