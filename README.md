# Fixel Skills

Skills for AI coding agents (Claude Code, Codex, Cursor) that fix specific, named failure modes. One folder per skill — install just the ones you need.

## Skills

| Skill | What it stops | Install |
|---|---|---|
| [`assume-nothing`](./assume-nothing) | Your AI agent confidently building the wrong thing on an underspecified task | `curl -sL https://fixel.dev/s/assume-nothing -o SKILL.md` |
| [`context-defrag`](./context-defrag) | A long session drifting into noisy, hard-to-steer context | `curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/context-defrag/SKILL.md -o SKILL.md` |

More skills land here as they ship. See [fixel.dev](https://fixel.dev) for the full studio and docs.

## Usage

Each skill folder is self-contained: a `SKILL.md` with the agent-facing instructions and frontmatter, plus a skill-specific `README.md`. Install commands are on each skill's page, or in its folder's README.

## Contributing

Issues and forks welcome. If you're proposing a new skill, open an issue first describing the failure mode it addresses — skills here are scoped to one problem each, not general-purpose prompt libraries.

## License

MIT — see [LICENSE](./LICENSE).
