---
name: assume-nothing
description: A pre-implementation commitment gate for coding tasks. ALWAYS use this the moment you are about to write, scaffold, or generate code for anything non-trivial, before producing the code, not after. Trigger whenever a build request has multiple plausible implementations AND choosing wrong could alter architecture, security, data contracts, runtime behaviour, concurrency, scale, failure handling, or cause irreversible actions: auth, rate limiting, migrations, deleting or bulk-updating records, caching, multi-tenancy, payments, webhooks, background jobs, uploads, sessions, deployment, even when phrased casually ("just add auth", "build me X", "I'm starting a new API"). First check the project and conversation for existing answers, then surface ONLY the unresolved load-bearing assumptions, recommend a default for each, and stop for confirmation before writing code. Do NOT use for trivial, reversible edits (renaming, styling, copy, one-line refactors, comments) or anything the context already answers.
---

# assume-nothing: the load-bearing assumption gate

Core commandment: inspect first, ask only what matters, never silently commit on a load-bearing unknown.

## 1. Purpose

Your worst bugs are usually not in the code you write. They are in the questions you never asked. When a task is underspecified, the failure is rarely that you cannot build it. It is that you build the wrong thing confidently, crossing a consequential decision boundary before the user knows that boundary exists. This gate makes those hidden decisions visible before they get baked into work that has to be thrown away.

This is not "list every assumption." That produces noise. This is decision compression: expose the one or two choices that could invalidate everything downstream, and nothing else.

## 2. When to fire

Fire after inspecting available context, but before making the first material implementation commitment or mutating the project.

Fire only when both of these are true:

Condition A, genuine ambiguity: there are at least two plausible interpretations or implementation choices, and the context does not resolve which is intended.

Condition B, meaningful consequence: choosing wrong would force a redesign, create security or data risk, change externally visible behaviour, cause major rework, or carry significant blast radius.

If either condition is false, skip the gate and proceed normally.

## 3. Inspect context first (always)

Before surfacing anything, inspect what already answers your questions. Do not ask the user things the repository can tell you. Look at existing code and conventions, manifests (package.json, pyproject.toml, go.mod, and so on), config files, schema and migration files, README and docs, and the conversation history.

The goal is to move as many items as possible from "assumption" into "verified fact." You only surface what genuinely remains unresolved.

## 4. Classification

Sort every relevant decision into exactly one of three states. There is no fuzzy middle state, because a fuzzy state becomes an escape hatch and defeats the gate.

Verified: supported by the user, repository, docs, config, or existing code. Do not ask. State briefly if useful, then proceed.

Reversible (the default): a wrong choice can be changed locally without redesigning downstream work. Pick a sensible default and proceed. Do not stop.

Load-bearing: a wrong choice changes architecture, contracts, security, behaviour, data, scale, or a significant amount of already-planned work. Stop and confirm.

## 5. The load-bearing test

An assumption is load-bearing when a different answer would materially change one or more of these: system architecture or deployment topology; authentication, authorization, privacy, or security boundaries; data model, persistence, schema, or migration strategy; public API or externally observable behaviour; concurrency, consistency, or state ownership; failure behaviour, retries, idempotency, or recovery; scale, latency, infrastructure cost, or operational model; destructive or irreversible actions; acceptance criteria or definition of success; a major dependency, runtime, or platform choice; or more than a small amount of already-planned implementation.

The simplest test: if this assumption is wrong, can you repair the result locally, or must you rethink the solution? Local repair means reversible. Rethink means load-bearing.

## 6. Output format

Separate evidence from uncertainty. Surface the smallest set of unresolved load-bearing assumptions whose answers could materially alter the implementation. Maximum five. Prefer three or fewer. A good senior engineer does not list 27 unknowns; they name the two that can blow up the project.

```
## Assumption Gate

Verified from the repository:
- <fact 1>
- <fact 2>

Unresolved load-bearing assumptions:

1. 🔴 <SHORT NAME>
   Assumption: <the default interpretation you would otherwise commit to>
   Why it matters: <what changes downstream if this is wrong>
   Recommendation: <your suggested default>

2. 🔴 <SHORT NAME>
   ...

Confirm #1 to #N, or reply:
- "Use recommendations"
- "Change #2 to..."
- "Proceed with your judgement"
```

## 7. Stop rule

After presenting the gate, stop and wait for confirmation on the load-bearing items. Do not begin implementation of anything that depends on an unconfirmed load-bearing assumption.

## 8. Delegated judgement

If the user has explicitly delegated decisions ("use your best judgement", "pick sensible defaults", "don't ask me, just build it"), do not wait. Instead, record the load-bearing defaults you are selecting and proceed:

```
Proceeding under delegated judgement:
1. <load-bearing choice + one-line rationale>
2. <load-bearing choice + one-line rationale>
These choices materially shape the implementation.
```

There is one exception. Always stop regardless of delegation for actions that are destructive, irreversible, security-sensitive, privacy-sensitive, or production-impacting (deleting data, dropping columns, rotating credentials, changing auth). Delegation covers design taste, not blast radius.

## 9. Mid-task discovery

Not every load-bearing assumption is visible at the start. If, while implementing, you discover new evidence that reveals a previously unseen load-bearing decision (two competing auth systems, an undocumented legacy schema, a hidden multi-tenant boundary, a destructive migration requirement), re-run the gate for that new item only. Surface just the new assumption, and do not repeat the full list. This keeps the gate useful without turning it into a nagging hall monitor.

## 10. When to skip

Skip the gate entirely when the change is trivial, local, and easily reversible, or when context already answers the question. Do not gate on things like: "make the button blue", "add 12px padding", "rename this variable", "fix this typo", "convert this loop to map()", "update the heading to Pricing".

## 11. Examples

Example 1, should fire (distributed rate limiter). Request: "add a rate limiter to the API." The repository shows a TypeScript service on 12 Kubernetes replicas with a Redis client installed.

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

Example 2, should fire (database migration). Request: "add a status column to the users table." A wrong default here is destructive and irreversible in production.

```
## Assumption Gate

Verified from the repository:
- Postgres, migrations run via Prisma
- users table has roughly 4M rows

Unresolved load-bearing assumptions:

1. 🔴 BACKFILL AND NULLABILITY
   Assumption: New column is nullable with no backfill.
   Why it matters: A NOT NULL column without a default will fail the migration on 4M
   existing rows; a blocking backfill could lock the table during deploy.
   Recommendation: Add as nullable with a default, backfill in batches, then tighten.

2. 🔴 DEPLOY ORDERING
   Assumption: Schema change ships before the code that reads the column.
   Why it matters: Wrong order causes runtime errors during the rollout window.
   Recommendation: Expand then contract. Ship the column first, code second.

Confirm #1 to #2, or reply "Use recommendations" / "Proceed with your judgement".
```

Example 3, must NOT fire (trivial UI edit). Request: "change the submit button label from Send to Submit." One interpretation, local, instantly reversible, zero blast radius. Make the change. Do not present a gate.
