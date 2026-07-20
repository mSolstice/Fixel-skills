# assume-nothing

A pre-implementation commitment gate for coding agents. Stops your AI coding assistant from confidently building the wrong thing by surfacing the load-bearing assumptions it would otherwise silently make — before it writes code.

## Install

**Claude Code**

```bash
mkdir -p ~/.claude/skills/assume-nothing && curl -sL https://fixel.dev/s/assume-nothing -o ~/.claude/skills/assume-nothing/SKILL.md
```

**Codex**

```bash
curl -sL https://fixel.dev/s/assume-nothing >> AGENTS.md
```

**Cursor**

```bash
mkdir -p .cursor/rules && curl -sL https://fixel.dev/s/assume-nothing -o .cursor/rules/assume-nothing.mdc
```

## How it works

Before committing to an implementation on a non-trivial task, the gate inspects the repo and conversation for existing answers, classifies every relevant decision as verified, reversible, or load-bearing, and stops to confirm only the load-bearing ones — three or fewer, by default. Reversible choices get a sensible default and no interruption.

Full docs: [fixel.dev/skills/assume-nothing](https://fixel.dev/skills/assume-nothing)

## License

MIT — see [LICENSE](../LICENSE).
