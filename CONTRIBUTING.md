# Contributing to Fixel Skills

Thanks for considering a contribution. This project has one rule that shapes everything else:

**One skill, one failure, no bloat.**

## Before you open a PR

- A skill should fix exactly one repeatable agent failure mode. If your idea fixes two things, it's two skills.
- Include a real before/after example — not hypothetical, an actual transcript or output showing the failure and the fix.
- Keep the skill's README to the same structure as existing skills: what failure, how it triggers, what it does, before/after, install command.

## Adding a new skill

1. Fork the repo and create a folder at the repo root: `<your-skill-name>/`.
2. Include a `README.md` following the existing skill format.
3. Add install commands for at least Claude Code; other agents are welcome but not required.
4. Add your skill to the table in the root `README.md`.
5. Open a PR describing the failure mode you're fixing and how you validated the fix.

## Reporting a failure mode

Don't have time to build the skill yourself? [Open an issue](https://github.com/mSolstice/Fixel-skills/issues) describing the failure you're seeing — include a transcript if you can. That's often more valuable than a half-built PR.

## Code of conduct

Be direct, be kind, assume good faith.
