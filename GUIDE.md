# Guide

The examples use `/`, as in Claude Code and Antigravity. In Codex, replace it with `$`.

## Examples

### Compare options

```text
/design-principles Compare two ways to shorten the guide. A cuts the explanation of the initial setup. B merges repeated background sections. Prioritize first-time users finishing on their own. This decision is for this time only.
```

### Weigh evidence

```text
/empirical-research The original is 2,000 words and the draft is 960. First-time users must also be able to finish, but only the author has tried it. Decide whether this is enough to recommend publishing. Don't publish anything.
```

The draft meets the length target, but there is not enough evidence that beginners can finish. Judge the length and the decision to publish separately.

### When the decision is hard

| Situation | What the skills do |
| --- | --- |
| Brevity conflicts with ease of use | Keep only options that meet the hard requirements, then choose by your stated priorities, then by your defaults. |
| The word count alone would meet the target | Identify the steps most likely to be lost. Hold if it is unknown whether beginners can finish. Reject a draft that is missing necessary steps. |
| A rejected idea comes back | Check first whether the reason for rejecting it still applies. Test on a small scale only if the result could change the decision. |

## Keeping notes

By default, nothing is saved. To reuse a decision later, ask to save it in `decision-notes.md` at the root of your project. Leave out personal and confidential information, since anyone with access to the folder can read it.

```text
/design-principles For this guide, always put first-time users finishing the setup ahead of brevity. Revisit this if the audience becomes experts. Save this principle in decision-notes.md.
```

Next time, add "refer to the principles for this guide in decision-notes.md".

- Skills normally read only the relevant lines, usually up to 3 each. The [saving rules](skills/project-goals/references/memo.md) are read only when you ask to save.
- Each entry is one bullet line, with no fixed limit on number or length. Point to long procedures and URLs by file and section name.
- If duplicates, expired entries, or contradictions turn up while saving, you get one combined cleanup proposal. Nothing is deleted or merged without your approval.
- Expired evidence is never used to justify a decision, only to see what needs rechecking.

A made-up example:

```md
## Principles

- 2026-12-01 [confirmed] Setup guide / audience: put beginners finishing ahead of brevity. Basis: stated by the user. Revisit when: the audience becomes experts.

## Goals

- 2026-12-02 [in progress] Setup guide / shortening: cut 2,000 words to 1,000 or fewer, and beginners finish on their own. Basis: to be checked by word count and a trial read; not yet measured. Revisit when: the setup steps change.

## Evidence

- 2026-12-03 [on hold] Setup guide / still completable after shortening: draft 2 is 960 words; only the author has finished it. Basis: trial-notes.md. Revisit when: a beginner has tried it.
```

## What the shared rules add

[AGENTS.md](AGENTS.md) covers the one-time check for apparent success (reward hacking) and the shared retry limit. If you install only the skills, that check does not run, and the retry limit applies only while you use `project-goals`.

After the first attempt, the default is at most 2 more attempts at the same goal, counting alternatives. If option A fails and then B and C fail too, the agent stops and reports what is in the way instead of trying D. If B succeeds, it does not try C. Comparisons you explicitly ask for do not count toward this limit.

## Maintaining the skills

`references/memo.md` is the same file in all three skills, so that each works on its own. Change all three together. This PowerShell check, run from the repository root, fails if they differ:

```powershell
$files = 'design-principles','project-goals','empirical-research' | ForEach-Object { "skills/$_/references/memo.md" }
$hashes = $files | ForEach-Object { (Get-FileHash -LiteralPath $_ -Algorithm SHA256 -ErrorAction Stop).Hash }
if (($hashes | Sort-Object -Unique | Measure-Object).Count -ne 1) { throw 'The saving rules do not match' }
```

Installed copies do not update themselves. After changing a skill, copy it to each tool again. `agents/openai.yaml` is display metadata for Codex and is not needed by the other tools.
