---
name: design-principles
description: Use when choosing between options according to the user's own priorities, or when extracting or revising principles from past decisions. Do not use for fact-checking alone.
---

# Design Principles

Example request: `Compare adding advanced settings with simplifying the current controls. Don't save anything this time.`

## Choose

- Look at the current constraints and at recent decisions with their reasons. Among the options that meet every hard requirement, compare by the user's stated priorities first, then by established defaults. If there are neither, choose by the goal of this request. Do not guess preferences.
- Reconsider when the premises change. Never drop an explicit constraint without permission. An exception applies only once. If recent history or notes show 2 or more independent exceptions of the same kind to the same principle, propose a revision with reasons. Do not count duplicates or unclear cases.
- Briefly give the recommended option and its basis, why the others were passed over, and what would reverse the conclusion. If the user asked for a deliverable, produce it.

## Develop principles

A single correction is a candidate. Repetition across independent cases makes it provisional. Only what the user explicitly says should keep applying is confirmed. Do not treat silence, or the same case raised again, as approval. When changing a principle, check for exceptions against past decisions that were not used to derive it, where possible.

Only when needed, pull the relevant lines (usually up to 3) from `## Principles` in `decision-notes.md` at the root of the target project. Only when asked to save, read the [shared rules](references/memo.md) once and update that section.
