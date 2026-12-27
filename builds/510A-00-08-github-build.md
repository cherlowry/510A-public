---
build_id: 510A-00-08-github-build
course: 510A
title: "Build: Set Up Your Repository"
pairs_with: 510A-00-08-github
format: on your own, with a partner checking each step
time: 30 minutes
tools: GitHub Desktop, VS Code, the GitHub website
author: CM Lowry
updated: 2026-12-26
status: published
---

# Build: Set Up Your Repository

**510A · Week 2 build · For [Sheet 8: GitHub for Writers](../sheets/510A-00-08-github.md)**

> **Goal:** Set up a private repository for your content system, share it with your instructor, and make your first commit.

## What you need

- A GitHub account. Use a username you'd be comfortable showing an employer.
- GitHub Desktop, installed and signed in to your GitHub account
- VS Code, installed ([Sheet 9](../sheets/510A-00-09-vs-code.md))
- The subject area you chose for your content system
- Your instructor's GitHub username: `cherlowry`

## How you'll work

Each person sets up their own repository. Sit with a partner and check each step together.

## Part 1: Set up your repository (30 minutes)

1. **Write first (3 minutes).** Name your repository, using lowercase and hyphens, like `home-composting`. Write one sentence saying what it will hold.
   - *Why:* The name and that sentence are the first things a person or an AI tool learns about your repository.
2. **Create the repository (5 minutes).** **In GitHub Desktop:**
   1. Go to **File > New Repository**.
   2. Enter the name. Paste your sentence into **Description**.
   3. For **Local path**, choose a folder you'll remember, like Documents.
   4. Check **Initialize this repository with a README**.
   5. Click **Create repository**.
   - *Why:* This creates your local repository: a regular folder on your computer that GitHub Desktop keeps track of.
   - *How you know it worked:* Your repository's name shows under **Current Repository** in the top bar.
3. **Publish it to GitHub (5 minutes).** **In GitHub Desktop:** click **Publish repository** in the top bar. Leave **Keep this code private** checked. Click **Publish repository**.
   - *Why:* This creates your remote repository on GitHub. Private means only you, and the people you invite, can see it.
   - *How you know it worked:* **On github.com,** your repository has a **Private** label.
4. **Invite your instructor (4 minutes).** **On github.com:** open your repository, go to **Settings > Collaborators**, click **Add people**, and enter `cherlowry`.
   - *Why:* A private repository is visible only to the people you invite. Your instructor needs to see your work.
   - *How you know it worked:* `cherlowry` appears under Collaborators, as pending until the invitation is accepted.
5. **Make your first commit (10 minutes).**
   1. **In GitHub Desktop:** choose **Repository > Open in Visual Studio Code**.
   2. **In VS Code:** open `README.md`. Under the title, add two lines: the subject area of your system, and your name. Save.
   3. Follow steps 4 to 8 of the everyday steps in Part 2, below, to commit and push.
6. **Check it (3 minutes).** **On github.com:** refresh your repository page. Your change and your commit note are there.

**When your team forms,** invite each teammate the same way you invited your instructor. Teammates give you feedback and test your system, so they need to see it. Accept their invitations from your email or your GitHub notifications.

## Part 2: The everyday steps (use these every week)

Use these steps each time you change a file.

1. **In GitHub Desktop:** click **Fetch origin** in the top bar. If it changes to **Pull origin**, click it.
   - *Why:* This checks GitHub for changes your computer doesn't have yet.
2. **In GitHub Desktop:** choose **Repository > Open in Visual Studio Code**.
   - *Why:* This opens the repository folder itself, so you edit the files in your local repository and not somewhere else.
3. **In VS Code:** make one change and save.
4. **In GitHub Desktop:** look at the **Changes** list. Click each file to see what changed.
   - *Why:* This is your review. Read every change before it becomes part of the record.
5. **In GitHub Desktop:** in the **Summary** box, write a note that says what changed, like `Fix product name in FAQ`.
6. Click **Commit to main**.
   - *How you know it worked:* The Changes list says **No local changes**. Your commit is still only on your computer.
7. **In GitHub Desktop:** click **Push origin**.
   - *Why:* This sends your commit to GitHub.
   - *How you know it worked:* The button in the top bar goes back to **Fetch origin**.
8. **On github.com:** refresh your repository page. Your change and your commit note are there.

**To see the history of a file:** on github.com, click the file, then **History**. Click a commit to see what changed. Removed text shows in red, and added text shows in green. This history is provenance: who changed what, and when.

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] Your repository is private, and your instructor is invited as a collaborator
- [ ] Your README says what your repository will hold
- [ ] Your first commit is on GitHub, with a note that says what changed

## Watch for

- **Vague notes.** "Updates" tells a reader nothing. Say what changed.
- **Committed but not pushed.** If your change isn't on GitHub, look at the top bar. If it says **Push origin**, click it.
- **Editing outside the repository.** If GitHub Desktop doesn't show your change, you may have saved a file outside the repository folder. Open files with **Repository > Open in Visual Studio Code**.
- **Pull origin where you expected Push origin.** GitHub has changes your computer doesn't have yet, such as an edit made on the website. Click **Pull origin** first, then push.
- **Can't open a teammate's repository.** Check that they invited you, and that you accepted the invitation.
- **A file called `.DS_Store`.** Your Mac makes it on its own. Uncheck it before you commit.
- **Traveling.** Committing works without internet. If GitHub is unreliable where you are, such as mainland China, keep committing and push when you can connect.

---

[Week 1: Trace one fact](510A-00-01-docs-as-code-build.md) · **Week 2: Set up your repository** · [Week 2: Define the problem](510A-00-02-problem-build.md) · [Week 3: Write your first topic](510A-00-07-knowledge-unit-build.md) · [Week 4: Agree on the rules](510A-00-06-schema-build.md) · [Week 5: Find every name](510A-00-09-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
