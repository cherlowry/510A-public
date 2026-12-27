---
build_id: 510A-00-06-schema-build
course: 510A
title: "Build: Agree on the Rules"
pairs_with: 510A-00-06-schema
format: teams of 3 or 4, then on your own
time: 105 minutes (60 in the build, 45 in teamwork)
tools: VS Code, GitHub Desktop, Claude
author: CM Lowry
updated: 2026-12-26
status: published
---

# Build: Agree on the Rules

**510A · Week 4 build · For [Sheet 4: Metadata](../sheets/510A-00-04-metadata.md), [Sheet 5: YAML and Frontmatter](../sheets/510A-00-05-yaml-frontmatter.md) and [Sheet 6: Schemas](../sheets/510A-00-06-schema.md)**

> **Goal:** Agree as a team on one shared schema, use it to label your own topics, and test whether the labels work.

## What you need

- The topics you've written so far, in your repository
- The course schema, [`templates/510A-sheet-schema.yaml`](../templates/510A-sheet-schema.yaml), as a model
- Claude, for the AI test

## How you'll work

Choose a facilitator who makes sure everyone is heard before the team decides.

| Shared by the team | Your own |
|---|---|
| `schema.yml`, in the team repository | `subjects.yml`, in your repository |
| Field names, required fields, allowed values | Labels for your subject area |

You write about different subject areas, so you each need your own subjects list. Sharing the same fields means one evaluation can work on every system later.

## Part 1: Build (60 minutes)

1. **Create the team repository (10 minutes).** One person does this, and everyone watches.
   1. **In GitHub Desktop:** create a new repository with your team's name, and publish it as private. The steps are the same as in [Set up your repository](510A-00-08-github-build.md).
   2. **On github.com:** go to **Settings > Collaborators** and invite each teammate and `cherlowry`.
   3. **Teammates:** accept the invitation from your email or GitHub notifications. Then, **in GitHub Desktop,** choose **File > Clone Repository**, pick the team repository, and click **Clone**.
   - *Why:* Cloning copies the shared repository to your computer, so you can work on it too.
2. **Start from questions (alone, 5 minutes).** Write three questions a person or an AI tool would ask before using one of your topics. Give each one a short label, such as `audience` or `status`. Those are your fields.
3. **Decide the fields (team, 12 minutes).** Put everyone's fields side by side. Look for the same question with a different label. For each field you keep, decide:
   - Is it **required** or **optional**?
   - What kind of value is it: text, a date, or a list?
   - Does it have a fixed list of **allowed values**?

   Keep a `status` field and a `subjects` field. You'll need both later.
4. **Write the schema (team, 10 minutes).** In the team repository, create `schema.yml`. Add one entry for each field:

   ```yaml
   status:
     description: Whether the topic is ready to use
     required: yes
     kind: one value from the list
     allowed: [draft, published, retired]
     example: published

   subjects:
     description: What the topic is about
     required: yes
     kind: a list of terms from the author's own subjects.yml
     example: [bins, food-scraps]
   ```

   Commit and push.
5. **Write your subjects list (alone, 8 minutes).** In **your** repository, create `subjects.yml`. List 5 to 10 terms for your subject area, each with a one-line definition:

   ```yaml
   bins: Containers for collecting and storing compost
   food-scraps: Kitchen leftovers that can be composted
   ```

6. **Label your topics (alone, 12 minutes).** Add frontmatter to each topic you've written:
   1. Click at the very start of the first line.
   2. Type `---` and press Return.
   3. Add one field per line, following the team schema.
   4. Type `---` on the line after your last field, then leave one blank line.

   Mark at least one topic `draft` and one `published`.
7. **Commit and push (3 minutes).**

## Part 2: Test it with your team (45 minutes)

8. **Swap test (15 minutes).** Open a teammate's topic and compare its frontmatter to the schema. Point out anything that doesn't follow the rules. Don't fix it for them.
9. **AI test (15 minutes).** Give Claude the team schema and one of your topics. Ask it to list anything in the frontmatter that breaks the rules. Then check its answer yourself. What did it miss, or get wrong?
10. **Fix the schema (10 minutes).** As a team, agree on up to three changes. Update `schema.yml`, and add a short note to the team repository's README saying what you changed and why.
11. **Reflect (5 minutes).** Whose words became the allowed values? Whose didn't? What would a new teammate need to know to follow these rules?

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] The team repository has a `schema.yml` file, with an entry for every field
- [ ] Your instructor and every teammate can open the team repository
- [ ] Your repository has a `subjects.yml` file
- [ ] Your topics have frontmatter that follows the schema
- [ ] You've noted what the swap test and the AI test showed

## Watch for

- **Fields nobody asks about.** A field nobody uses is clutter. Cut it.
- **Voting too fast.** Hear every option before deciding. The decision about which words count is the point of this build.
- **Too many required fields.** Require only what every topic truly needs.

| Mistake | Example | Fix |
|---|---|---|
| No space after the colon | `status:draft` | `status: draft` |
| Tabs used for indenting | (invisible) | Use two spaces |
| Missing closing dashes | Only one `---` line | Add `---` after the last field |
| Inconsistent field names | `Author` in one file, `author` in another | Pick one spelling. Field names are case-sensitive. |
| Colon inside unquoted text | `title: Voice: basics` | `title: "Voice: basics"` |
| Full-width punctuation from a Chinese input method | `title：Brand guide` | Switch to English input: `title: Brand guide` |

---

[Week 1: Trace one fact](510A-00-01-docs-as-code-build.md) · [Week 2: Set up your repository](510A-00-08-github-build.md) · [Week 2: Define the problem](510A-00-02-problem-build.md) · [Week 3: Write your first topic](510A-00-07-knowledge-unit-build.md) · **Week 4: Agree on the rules** · [Week 5: Find every name](510A-00-09-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
