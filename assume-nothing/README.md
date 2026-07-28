# assume-nothing

A pre-implementation commitment gate for coding agents. Stops your AI coding assistant from confidently building the wrong thing by surfacing the load-bearing assumptions it would otherwise silently make — before it writes code.

## Install

**Claude Code**

```bash
mkdir -p ~/.claude/skills/assume-nothing && curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/assume-nothing/SKILL.md -o ~/.claude/skills/assume-nothing/SKILL.md
```

**Codex**

```bash
curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/assume-nothing/SKILL.md >> AGENTS.md
```

**Cursor**

```bash
mkdir -p .cursor/rules && curl -sL https://raw.githubusercontent.com/mSolstice/Fixel-skills/main/assume-nothing/SKILL.md -o .cursor/rules/assume-nothing.mdc
```

## How it works

Before committing to an implementation on a non-trivial task, the gate inspects the repo and conversation for existing answers, classifies every relevant decision as verified, reversible, or load-bearing, and stops to confirm only the load-bearing ones — three or fewer, by default. Reversible choices get a sensible default and no interruption.

## Before / after

**Request:** "add a rate limiter to the API." Repo: TypeScript service, Redis client installed, 12 Kubernetes replicas.

**Without `assume-nothing`:** the agent picks a plausible design — say, an in-memory per-process counter — and starts writing code immediately. It looks reasonable in review. In production, the limit is effectively 12x too loose because each replica counts independently, and nobody notices until an abuse incident.

**With `assume-nothing`:**

```
## Assumption Gate

Verified from the repository:
- TypeScript service
- Redis client already installed
- Service runs across 12 Kubernetes replicas

Unresolved load-bearing assumptions:

1. 🔴 LIMITING IDENTITY
   Assumption: The limit applies per authenticated account.
   Why it matters: Per-account, per-IP, and per-API-key limits require different
   keys, fallback behaviour, and abuse controls.
   Recommendation: Per-account with an IP fallback for anonymous traffic.

2. 🔴 CONSISTENCY SCOPE
   Assumption: The counter must be shared across all 12 replicas.
   Why it matters: A per-process counter would allow roughly 12x the intended traffic.
   Recommendation: Use an atomic Redis-backed counter.

3. 🔴 REDIS OUTAGE POLICY
   Assumption: Requests should fail open if Redis is unavailable.
   Why it matters: Fail-open protects availability but weakens abuse protection;
   fail-closed protects the limit but can take the API down.
   Recommendation: Fail-open for ordinary endpoints; fail-closed for auth and high-risk ops.

Confirm #1 to #3, or reply:
- "Use recommendations"
- "Change #2 to..."
- "Proceed with your judgement"
```

The cross-replica consistency gap gets caught before a line of code is written, not after an incident.

Full docs: [fixel-skills.vercel.app](https://fixel-skills.vercel.app/index.html)

## License

MIT — see [LICENSE](../LICENSE).
