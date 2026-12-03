---
build_id: 510A-00-06-schema-build
course: 510A
title: "Build: Agree on the Rules"
pairs_with: 510A-00-06-schema
format: groups of 4 to 6
time: 45 minutes
tools: paper, a text editor
author: CM Lowry
updated: 2026-11-30
status: draft
---

# Build: Agree on the Rules

**510A · Build 6 · For [Sheet 6: Schemas](../sheets/510A-00-06-schema.md)**

> **Goal:** Settle the differences between your files by agreeing, as a group, on shared fields and allowed values, and notice whose words become the rule.

## What you need

- Each person's labeled file from [Build 5](510A-00-05-yaml-frontmatter-build.md)
- The list of differences from step 6 of [Build 4](510A-00-04-metadata-build.md)
- The course schema, [`templates/510A-sheet-schema.yaml`](../templates/510A-sheet-schema.yaml), as a model
- A text editor

## How you'll work

Groups of 4 to 6. Choose a facilitator who makes sure everyone's file is heard before the group decides.

## Steps

1. **Write first (alone, 3 minutes).** Look at your own frontmatter. Which field would you fight to keep? Which value words would you choose for `status`?
2. **Lay out the differences (group, 10 minutes).** Put everyone's frontmatter side by side. List every field, and every spelling of each field and value. Example: `status: final`, `status: published`, `status: done`.
3. **Decide the fields (group, 10 minutes).** For each field, decide together:
   - Is it **required** in every file, or **optional**?
   - What kind of value is it: text, a date, a number, or a list?
   - Does it have a fixed list of **allowed values**? If so, what are they?
4. **Write it down (group, 10 minutes).** Create a file called `schema.yaml`. Add one entry for each field, following the course schema as a model. Each entry records:
   - `description`: what the field is for
   - `required`: yes or no
   - `kind`: what kind of value it takes, such as text, a date, or one value from a list
   - `allowed`: the only values it accepts, if it has a fixed list
   - `example`: a correct value

   ```yaml
   status:
     description: Whether the file is ready to use
     required: yes
     kind: one value from the list
     allowed: [draft, published, retired]
     example: published
   ```

   **A good practice: organize it with comments.** It isn't required, but it makes a schema easier for people to read. Machines skip comments, so you can use them freely:
   - Add a **key** at the top that explains the five parts of each entry.
   - Add **category labels** that group fields answering the same question.

   ```yaml
   # For each field:
   #   description: what the field records
   #   required:    whether every file must have it
   #   kind:        what kind of value it takes
   #   allowed:     the only values it accepts (if there's a fixed list)
   #   example:     a correct value

   # == Provenance: who made it, when, and how? ==

   author:
     description: Who wrote the file and stands behind it
     required: yes
     kind: text
     example: Jordan Lee
   ```
5. **Check every file (alone, 7 minutes).** Compare your own file to the group's schema. Fix anything that doesn't follow the rules. Optional: give an AI tool your schema and your file, and ask it to list anything that breaks the rules. Then check its answer yourself.
6. **Reflect (group, 5 minutes).** Whose words became the allowed values? Whose didn't? What would a new teammate need to know to follow these rules?

## Share out

Show one result. Finish these sentences:

- We expected…
- We found…
- This shows…

## You're done when

- [ ] Your group has a `schema.yaml` file with an entry for every field
- [ ] Every file in the group follows it
- [ ] You can say whose words became the rule, and why

## Watch for

- **Voting too fast.** Hear every option before deciding. The decision about which words count is the point of this build.
- **Too many required fields.** Require only what every file truly needs.

---

[Build 1](510A-00-01-docs-as-code-build.md) · [Build 2](510A-00-02-problem-build.md) · [Build 3](510A-00-03-markdown-build.md) · [Build 4](510A-00-04-metadata-build.md) · [Build 5](510A-00-05-yaml-frontmatter-build.md) · **Build 6** · [Build 7](510A-00-07-knowledge-unit-build.md) · [Build 8](510A-00-08-github-build.md) · [Build 9](510A-00-09-github-desktop-build.md) · [Build 10](510A-00-10-vs-code-build.md)

[All builds](README.md) · [Glossary](../sheets/510A-00-glossary.md)
