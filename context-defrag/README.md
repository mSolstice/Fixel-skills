# context-defrag

Creates a verified continuation checkpoint from a long Claude Code session, and resumes work cleanly in a fresh session from that checkpoint - before the noise makes the session hard to steer.

## Install

**Claude Code**

```bash
mkdir -p ~/.claude/skills/context-defrag && curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/context-defrag/SKILL.md -o ~/.claude/skills/context-defrag/SKILL.md
```

**Codex**

```bash
curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/context-defrag/SKILL.md >> AGENTS.md
```

**Cursor**

```bash
mkdir -p .cursor/rules && curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/context-defrag/SKILL.md -o .cursor/rules/context-defrag.mdc
```

## How it works

Run `/defrag` before a long session gets hard to steer. It extracts the current objective, repository state, key decisions, modified files, and the next action, verifies each against the actual repo, and writes a checkpoint. Run `/defrag-resume` in a fresh session to load it back in, with any drift since the checkpoint surfaced up front instead of hidden.

## Before / after

**Scenario:** a session that's been running for hours - migrated auth to JWT, touched 14 files, hit and resolved three unrelated bugs along the way. Context is bloated with stack traces and superseded approaches, and the session is getting hard to steer.

**Without `context-defrag`:** you run `/clear` to reclaim context. The real state - which files changed, why the token refresh approach was rejected, what's still blocked - goes with it. The next session re-reads the whole thread or re-explains from scratch, and sometimes re-litigates a decision that was already settled.

**With `context-defrag`:**

```
> /defrag
Compacting session context... verifying against repo... done.
Saved to .claude/checkpoints/checkpoint-2026-07-28-1940.md

> /clear

> /defrag-resume
Restored: 14 files touched, 3 open decisions, current task: "migrate auth to JWT"
No drift detected against current repo state.
Continuing from where we left off.
```

The checkpoint is verified against `git status`/`git diff` before it's trusted, so a stale or drifted checkpoint gets flagged instead of silently resumed.

Full docs: [fixel-skills.vercel.app](https://fixel-skills.vercel.app/index.html)

## License

MIT - see [LICENSE](../LICENSE).
