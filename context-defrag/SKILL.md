---
name: context-defrag
description: Creates a verified continuation checkpoint from a long Claude Code session, and resumes work cleanly in a fresh session from that checkpoint. Use when a session has grown long, noisy, or hard to steer, or when the user runs /defrag or /defrag-resume.
---

# Context-Defrag

Long sessions accumulate noise: repeated debugging, duplicate explanations, resolved issues, large tool output, superseded decisions. None of that is needed to keep working, but a plain `/clear` throws away the real state along with the noise.

This skill gives the session two commands: one that extracts and verifies a compact continuation checkpoint, and one that reloads it cleanly.

## Activating this skill

Activate when the user types `/defrag` or `/defrag-resume`, or when they describe the session as long, cluttered, drifting, or hard to manage and ask what to do about it.

## `/defrag`

When the user runs `/defrag`:

1. Reread the session and identify, in this order:
   - **Current objective**: what the user is actually trying to accomplish right now, not the original ask if it has since narrowed or shifted.
   - **Repository state**: current branch, and a summary of what has and has not been committed.
   - **Important decisions**: choices that were debated or reasoned through, with the reasoning kept, not just the outcome.
   - **Modified files**: every file touched in this session, with a one-line note on what changed and why.
   - **Known blockers**: anything unresolved that the next session needs to pick back up.
   - **Immediate next action**: the single next concrete step, phrased as an instruction, not a summary.

2. Explicitly discard:
   - Repeated debugging loops that ended in a resolution (keep only the resolution).
   - Duplicate explanations of the same concept.
   - Resolved issues that no longer affect the current state.
   - Large tool output (test logs, file dumps, stack traces) beyond what's needed to justify a decision.
   - Proposals or approaches that were superseded by a later decision.

3. Verify before saving. Cross-check the draft checkpoint against the actual repository:
   - Do the listed modified files match `git status` / `git diff`?
   - Does the stated next action still make sense given the current file contents?
   - Is any blocker listed actually still unresolved?
   If something doesn't check out, correct the checkpoint, don't save a checkpoint you know is stale.

4. Write the checkpoint to `.claude/checkpoints/checkpoint-<YYYY-MM-DD-HHmm>.md` in the repository root, using this structure:

   ```markdown
   # Checkpoint · <date> <time>

   ## Objective
   <one to three sentences>

   ## Repository state
   - Branch: <branch>
   - Uncommitted changes: <yes/no, summary>

   ## Decisions
   - <decision>: <why>

   ## Modified files
   - <path>: <what changed>

   ## Blockers
   - <blocker, or "None">

   ## Next action
   <one concrete instruction>
   ```

5. Confirm to the user with the checkpoint's file path and a one-line summary. Do not run `/clear` automatically, that's the user's call.

## `/defrag-resume`

When the user runs `/defrag-resume`:

1. Find the most recent file in `.claude/checkpoints/`. If none exists, tell the user and stop, don't guess at prior state.
2. Load it and check it against the current repository state:
   - Do the modified files listed still exist and roughly match what's described?
   - Has the branch changed since the checkpoint was written?
   - Is there uncommitted work in the repo that the checkpoint doesn't account for?
3. If drift is detected, say so plainly before proceeding: state what changed and let the user decide whether to continue, re-run `/defrag` first, or investigate.
4. If the checkpoint still holds, summarize the objective, decisions, and next action back to the user in a few lines, then proceed directly to the next action. Don't make the user re-explain what they were doing.

## What this skill must never do

- Never edit files, run commands, or modify the repository as part of creating or loading a checkpoint. This skill only reads and writes checkpoint files.
- Never fabricate a decision, blocker, or file change that isn't actually present in the session or repository.
- Never silently resume from a stale checkpoint. Drift gets surfaced, not hidden.
