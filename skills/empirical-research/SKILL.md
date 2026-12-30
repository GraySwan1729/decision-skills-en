---
name: empirical-research
description: Use when facts or measured effects would change whether to adopt something. Verifies with primary sources, data, or small experiments, and judges whether past results can be reused. Do not use for choices of pure preference.
---

# Empirical Research

Example request: `Does caching make search faster? Decide from the existing measurements. Don't implement anything.`

## Look for evidence that would change the decision

- State the hypothesis and what would reject it, in light of the goals and principles. Use a past measurement only if its version, inputs, conditions, and validity period still apply. For a rejected idea, first check whether the conditions for reconsidering it have changed. If they have not, reuse the reason; if unknown, do not assume. Do not skip research the user asked for.
- Look for counterexamples in existing data and primary sources first. Run a small experiment, within what is permitted, only if a remaining question could change the decision. Keep conditions equal and report unfavorable results too. Do not assert an effect from a proxy metric. Stop when the evidence is sufficient.

## Give the conclusion

Answer adopt, reject, or hold, and briefly give the source or steps to reproduce, the observed facts, and the limits. If evidence is insufficient, hold and name the smallest check needed next. Keep proposed experiments separate from actual measurements. A decision to adopt is not permission to implement or publish.

Treat reusable lessons as candidate revisions to the principles or goals.

Only when needed, pull the relevant lines (usually up to 3, valid ones first) from `## Evidence` in `decision-notes.md` at the root of the target project. Never base a decision on an expired result; use it only to see which conditions need rechecking. Only when asked to save, read the [shared rules](references/memo.md) once and update that section.
