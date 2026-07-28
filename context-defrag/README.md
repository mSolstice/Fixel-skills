# context-defrag

Creates a verified continuation checkpoint from a long Claude Code session, and resumes work cleanly in a fresh session from that checkpoint — before the noise makes the session hard to steer.

## Install

**Claude Code**

```bash
mkdir -p ~/.claude/skills/context-defrag && curl -sL https://fixel.dev/s/context-defrag -o ~/.claude/skills/context-defrag/SKILL.md
```

**Codex**

```bash
curl -sL https://fixel.dev/s/context-defrag >> AGENTS.md
```

**Cursor**

```bash
mkdir -p .cursor/rules && curl -sL https://fixel.dev/s/context-defrag -o .cursor/rules/context-defrag.mdc
```

## How it works

Run `/defrag` before a long session gets hard to steer. It extracts the current objective, repository state, key decisions, modified files, and the next action, verifies each against the actual repo, and writes a checkpoint. Run `/defrag-resume` in a fresh session to load it back in, with any drift since the checkpoint surfaced up front instead of hidden.

Full docs: [fixel.dev/skills/context-defrag](https://fixel.dev/skills/context-defrag)

## License

MIT — see [LICENSE](../LICENSE).
