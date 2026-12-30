# decision-skills-en

Three lightweight skills that help an AI coding agent decide the way you would: set the goal, choose an option, and check the facts. They are written for individuals with limited token budgets, and use the `SKILL.md` format supported by Codex, Claude Code, and Antigravity.

| When you are unsure about | Skill | What you get |
| --- | --- | --- |
| What counts as done | [project-goals](skills/project-goals/SKILL.md) | Outcome, conditions to protect, and how to check |
| Which option fits you | [design-principles](skills/design-principles/SKILL.md) | Recommendation, reasons, and what would reverse it |
| Whether an idea works | [empirical-research](skills/empirical-research/SKILL.md) | Adopt, reject, or hold, with evidence |

Use only the one you need. They are not meant to run as a fixed sequence.

## Install

1. Copy the three folders in `skills/` to your tool's skills directory. If a folder with the same name already exists, compare before replacing it.
2. Optional: append the contents of [AGENTS.md](AGENTS.md) to your tool's global rules file. This adds a one-time check for ways the work could look successful without being so, and a shared retry limit. These rules then apply to all your work, not only to the skills.

| Tool | Skills directory | Global rules file | Invoke with |
| --- | --- | --- | --- |
| Codex | `~/.codex/skills/` | `~/.codex/AGENTS.md` | `$project-goals` |
| Claude Code | `~/.claude/skills/` | `~/.claude/CLAUDE.md` | `/project-goals` |
| Antigravity | `~/.gemini/config/skills/` | `~/.gemini/config/GEMINI.md` | `/project-goals` |

Keep your existing rules when appending. If they already set a stricter retry limit, say which one wins.

## Try it

```text
/project-goals I want to cut a beginner's setup guide to half its length. First-time users must still be able to finish the setup. Only define the completion criteria. Don't save anything.
```

A good answer does not stop at the word count. It also checks that prerequisites, steps, and success checks survive, and that a real beginner can finish. More examples are in [GUIDE.md](GUIDE.md).

## Status

Testing so far is light: a few trial prompts, not a benchmark. No claim is made about token savings or how often the skills prevent bad outcomes.

## Credits

Inspired by the three decision skills described by Lauren Tan (@poteto) and by the diagrams of them by @Av1dlive. This is an independent adaptation for personal use and is not affiliated with or endorsed by either of them.

## License

[MIT](LICENSE)
