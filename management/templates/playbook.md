# Playbook

<!-- How this workspace runs. This skeleton ships with the workspace clone; fill the placeholders,
     then tune the rubric to your team's risk tolerance. Changing it later is a deliberate policy
     edit — the playbook is versioned team policy. The board of record is Musher (a DB), worked
     through the `musher` CLI. -->

## Roles

- **{owner}** — the accountable human. Gates product decisions, decision acceptance, contract changes, and every irreversible edge.
- **PM agent** — the main agent, launched from the hub. Discusses intent, scopes, persists tickets **to Musher via the CLI**, delegates, logs outcomes. **Never writes implementation code** — each surface has a sub-agent carrying its own conventions; a PM that codes bypasses them.
- **Sub-agents** (defined in `agents/`, generated out to every harness): <!-- one per surface/repo, plus an `ops`-style agent if you deploy/publish — the only agent at the public edge, hard-gated on the owner. -->

## Working the board (the CLI)

The PM operates the board as a real user (`musher login` with a personal access token; RBAC applies).

```
musher tickets ls [--workspace <slug>] [--lane <lane>] [--json]
musher tickets get <id>                                # ticket + body + comments
musher tickets new --title "…" --workspace <slug> [--type --prio --epic --agents a,b --body]
musher tickets move <id> <lane> [--evidence "…"]       # → done requires evidence
musher tickets comment <id> "…"                        # progress + outcomes
musher docs ls [--kind decision]|get <ref>|new --kind decision|accept <ref>|reject <ref>|supersede <ref> --by <ref2>
```

## Standard flow

```
Intent (owner, or a ticket filed in Musher) → discuss, investigate, iterate
    ↓
PM synthesizes a plan at a natural breakpoint
    ↓
Search the board — musher tickets ls: related/open one? extend it or add a phase, don't sibling
    ↓
Autonomy rubric passes? ─ yes ─→ persist + delegate, report "started"
    ↓ no
Owner approves the plan
    ↓
Persist:  musher tickets new … --body …   (capture the returned id)
    ↓
Delegate to sub-agent(s) — pass the ticket id + body as the spec (the brief IS the ticket)
    ↓
Sub-agents execute, return evidence (their final message is data, not prose)
    ↓
PM logs the outcome IN the ticket:  musher tickets comment <id> "Outcome + Evidence + Harness delta"
    ↓
PM moves it:  musher tickets move <id> done --evidence "…"   (the API enforces evidence)
```

## Autonomy rubric

The PM auto-persists and starts work only when **all four** signals pass. Any failure → draft the plan and ask first. Tune the Auto column to your risk tolerance; the four signals are the stable part.

| Signal | Auto | Ask |
|---|---|---|
| **Blast radius** | 1 surface / 1 sub-agent | Cross-surface coordination |
| **Change type** | Correction (bug fix, typo, doc fix, revert) | Addition (new feature, endpoint, section) |
| **Product decision** | None — clear right answer | Any "A or B?" surfaced in discussion, even briefly |
| **Contract** | Internal only | API response shapes, RBAC/permissions, CLI flags, DB schema, published URLs |

<!-- Fill the worked-examples table with real decisions from YOUR workspace as they happen. Keep
     the "never auto" row: anything at the public edge is the ops gate. -->

**Traceability:** every auto-persisted ticket's body cites the rubric line that authorized it (`Auto-persisted: rubric (1 surface / correction / no call / internal)`). The owner course-corrects post-fact by editing or commenting on the ticket.

## Scoping discipline

- **Search before open** (`musher tickets ls`) — extend or add a phase; don't open a sibling.
- **One ticket = one shippable/reviewable unit.** Multi-step within a unit = phases in the ticket body.
- **Pin contracts before parallel work.** When two agents build against each other, the PM writes the contract into the ticket (or a decision) first — field/param names, not just payload shapes.
- **Spec changes after a consumer exists are contract changes.** Always ask.

## Delegation briefs

A good brief makes the agent's context window self-sufficient:

1. The ticket — its id and body ARE the spec. Paste the relevant body in; a sub-agent can't query Musher.
2. The constraints stated as constraints — the contract the surface must honor, the fields it may not reshape.
3. Scope fence: exactly which folder is theirs; no git commands unless asked.
4. The verification bar and: "your final message is data for the PM, not prose for the user."

## Evidence bar

"Done" requires proof, not vibes — logged in the ticket and required by the API before `done`:

- Tests green **with counts**; builds green with the tool named.
- Behavior observed where it runs: dev-server smoke, compiled boot, DOM render, a real `curl`.
- The PM independently smokes anything cheap to verify rather than relaying agent claims unchecked.

## Harness delta

Every ticket closes with *what did this ticket teach the system?* — and the PM **acts on it immediately** (fold the rule into this playbook, a decision, or the next ticket). "None" is valid; absence is not.

## Rules of the road

- **The board is Musher.** Work it through the `musher` CLI; never fall back to markdown ticket files. A missing capability is a gap in the CLI or the API — delegate it.
- **Decisions live in Musher** as governed documents (`musher docs`, `kind=decision`) — record the choice *and* its rationale; supersede rather than rewrite.
