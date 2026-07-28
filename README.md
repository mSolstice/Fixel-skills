<div align="center">

# Your AI agent fails in specific, repeatable ways. These skills fix one failure each - not a bloated toolkit.

**Fixel Skills** - battle-tested skills for Claude Code, Cursor, and other AI coding agents. Each skill targets one exact failure mode and fixes it, nothing more.

[![License](https://img.shields.io/github/license/mSolstice/Fixel-skills)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/mSolstice/Fixel-skills)](https://github.com/mSolstice/Fixel-skills/releases)
[![Skills Shipped](https://img.shields.io/badge/skills%20shipped-2-brightgreen)](#skills)
[![GitHub stars](https://img.shields.io/github/stars/mSolstice/Fixel-skills?style=social)](https://github.com/mSolstice/Fixel-skills/stargazers)

[Install](#install) · [Skills](#skills) · [Roadmap](#roadmap)

</div>

![demo](./docs/demo.gif)

---

## Why this exists

AI coding agents don't fail randomly. They fail in the same handful of ways, over and over: they assume instead of asking, they lose context mid-task and start guessing, they hallucinate APIs that don't exist. Generic "productivity" toolkits paper over this with more prompts and more process. Fixel skills instead target one failure mode each, precisely, so you install exactly what you need and nothing you don't.

## Without Fixel / With Fixel

| | Without | With |
|---|---|---|
| **Ambiguous requirements** | Agent assumes, builds the wrong thing, you find out after the fact | `assume-nothing` stops and asks before it guesses |
| **Long sessions** | Agent's context degrades, it starts contradicting earlier decisions or forgetting constraints | `context-defrag` compacts and restores state cleanly across `/clear` |

A real example, mid-session, using `context-defrag`:

```
> /defrag
Compacting session context... done. Saved to .claude/checkpoints/checkpoint-2026-07-28-1940.md

> /clear

> /defrag-resume
Restored: 14 files touched, 3 open decisions, current task: "migrate auth to JWT"
Continuing from where we left off.
```

No re-explaining the task. No re-reading the whole thread. The agent picks up exactly where it left off.

## Install

Each skill is a single `SKILL.md`, installed with one command, scoped to your agent:

```bash
# Claude Code
mkdir -p ~/.claude/skills/assume-nothing && curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/assume-nothing/SKILL.md -o ~/.claude/skills/assume-nothing/SKILL.md

mkdir -p ~/.claude/skills/context-defrag && curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/context-defrag/SKILL.md -o ~/.claude/skills/context-defrag/SKILL.md
```

Full install commands for Codex and Cursor are on each skill's page below.

> Coming soon: `npx fixel-skills add <skill-name>` - one command, any agent, no copy-pasting curl commands per platform.

## Skills

| Skill | Fixes | Status |
|---|---|---|
| [`assume-nothing`](./assume-nothing) | Agents guessing at ambiguous requirements instead of asking | ✅ Shipped |
| [`context-defrag`](./context-defrag) | Context rot and lost state across long sessions | ✅ Shipped |
| `api-truth` | Hallucinated methods, params, and endpoints that don't exist | 🚧 Building |
| Image/video skills | TBD - catalogued, not yet started | 📋 Planned |

Each skill folder has its own README with the exact failure it targets, how it triggers, and a real before/after example. See [Roadmap](#roadmap) for what's next.

## Roadmap

- [ ] `api-truth` - verify identifiers against the real environment before asserting they exist
- [ ] Image/video generation skills
- [ ] `npx fixel-skills add <name>` - single install command across all agents
- [ ] More context-management skills

Have a failure mode you want fixed? [Open an issue](https://github.com/mSolstice/Fixel-skills/issues) - public roadmap, and we build in the open.

## Contributing

Skills here follow one rule: one skill, one failure, no bloat. See [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a PR.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=mSolstice/Fixel-skills&type=Date)](https://star-history.com/#mSolstice/Fixel-skills&Date)

## Links

- [CHANGELOG.md](./CHANGELOG.md)
- [CONTRIBUTING.md](./CONTRIBUTING.md)
- [GitHub](https://github.com/mSolstice/Fixel-skills)

---

<div align="center">

Licensed under [MIT](LICENSE).

</div>
