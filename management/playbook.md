# Playbook

How this workspace runs. The board of record is **Musher** (cloud DB); the PM works it through the **`musher` CLI** (`../cli`). This is the reference example — tune the rubric to your team's risk tolerance. Changing it is a deliberate policy edit, not a passing thought.

## Roles

- **Owner** — the accountable human (the `owner`/assignee on product-shaping tickets). Gates product decisions, decision acceptance, contract changes, and every irreversible edge.
- **PM agent** — the main agent, launched from `management/`. Discusses intent, scopes, persists tickets **to Musher via the CLI**, delegates, logs outcomes. **Never writes implementation code** — each surface has a sub-agent carrying its own conventions; a PM that codes bypasses them.
- **Sub-agents** (defined in `agents/`, generated out to every harness): `musher-api` + `musher-web` (the Musher tool), `cli` (the `musher` command), `api` + `app` + `android` (example sub-projects — stubs, each building against its own `<sub-project>/documents/`), `ops` (releases/deploys — the only agent at the public edge, hard-gated on the owner).

## Working the board (the CLI)

The PM operates the board as a real user (`musher login` with a personal access token; RBAC applies). Core verbs:

```
musher tickets ls [--workspace <slug>] [--lane <lane>] [--json]   # read the board
musher tickets get <id> [--json]                                # one ticket + body_md
musher tickets new --title "…" --workspace <slug> \
      [--type feature|bug|refactor|maintenance|harness] [--prio high|med|low] \
      [--epic <name>] [--agents a,b] [--body "<markdown>"]
musher tickets edit <id> [--title|--prio|--type|--epic|--agents|--body …]
musher tickets move <id> <lane> [--evidence "…"]                # → done requires evidence
musher tickets comment <id> "…"                                 # progress + outcomes
musher docs ls [--kind decision]|get <ref>|new --kind decision --title "…" [--body "…"]|accept <ref>|reject <ref>|supersede <ref> --by <ref2>
```

`--json` on any read command gives the PM structured data to reason over.

## Standard flow

```
Intent (owner, or a ticket filed in Musher) → discuss, investigate, iterate
    ↓
PM synthesizes a plan at a natural breakpoint
    ↓
Search the board — `musher tickets ls`: related/open ticket? extend it or add a phase, don't open a sibling
    ↓
Autonomy rubric passes? ─ yes ─→ persist + delegate, report "started"
    ↓ no
Owner approves the plan
    ↓
Persist:  musher tickets new --title … --workspace … --body …   (capture the returned id)
    ↓
Delegate to sub-agent(s) — pass the ticket id + its body as the spec (the brief IS the ticket)
    ↓
Sub-agents execute, return evidence (their final message is data, not prose)
    ↓
PM logs the outcome IN the ticket:  musher tickets comment <id> "Outcome + Evidence + Harness delta"
    ↓
PM moves it:  musher tickets move <id> done --evidence "…"   (the API enforces evidence)
    ↓
Report back short — the owner can open the ticket in the web app or `musher tickets get <id>`
```

## Autonomy rubric

The PM auto-persists and starts work only when **all four** signals pass. Any failure → draft the plan and ask first. Tune the Auto column to your team's risk tolerance; the four signals are the stable part.

| Signal | Auto | Ask |
|---|---|---|
| **Blast radius** | 1 surface / 1 sub-agent | Cross-surface coordination |
| **Change type** | Correction (bug fix, typo, doc fix, revert) | Addition (new feature, endpoint, section) |
| **Product decision** | None — clear right answer | Any "A or B?" surfaced in discussion, even briefly |
| **Contract** | Internal only | Anything a consumer relies on: the API response shapes, RBAC/permissions, CLI flags, DB schema, published URLs |

### Worked examples

| Work | Decision | Why |
|---|---|---|
| Fix a typo in a doc / ticket body | Auto | 1 surface, correction, no call, internal |
| Rename an internal module | Auto | Correction-class, internal, single surface |
| Add a query-param filter to a `musher-api` endpoint | Ask | Contract — the web client + CLI rely on the response shape |
| Add or change a `musher` CLI flag | Ask | Contract — agents/scripts depend on it |
| Change an RBAC permission mapping | Ask | Contract — every role inherits it |
| Anything touching npm/DNS/public deploy | Never auto | `ops` gate — the owner's explicit per-action go |

**Traceability:** an auto-persisted ticket names the rubric line that authorized it in its body (`Auto-persisted: rubric (1 surface / correction / no call / internal)`). The owner course-corrects post-fact by editing or commenting on the ticket.

## Scoping discipline

- **Search before open.** `musher tickets ls` across Open + Awaiting + the epic for that surface. Extend or add a phase; don't open a sibling.
- **Split discrete items.** One ticket = one shippable/reviewable unit. Multi-step within a unit = phases in the ticket body.
- **Pin contracts before parallel work.** When two agents build against each other concurrently, the PM writes the contract into the ticket (or a decision) first — field/param names, not just payload shapes. This is why the token work landed API-first, then CLI + web against the fixed shape.
- **Spec changes after a consumer exists are contract changes.** Always ask.

## Delegation briefs

A good brief makes the agent's context window self-sufficient:

1. The ticket — its id and body ARE the spec. Paste the relevant body into the brief; a sub-agent can't query Musher.
2. The constraints stated as constraints, not suggestions — the API contract the surface must honor, the fields it may not reshape.
3. Scope fence: exactly which folder is theirs; no git commands unless asked.
4. The verification bar (below) and: "your final message is data for the PM, not prose for the user."

A sub-agent added mid-session doesn't load until restart. Either restart before delegating, or delegate under `general-purpose` with the new agent's definition inlined as its contract — that's how the `musher` CLI at `../cli` shipped without waiting for a reload.

## Evidence bar

"Done" requires proof, not vibes — logged in the ticket (a comment) and required by the API before a ticket moves to `done`:

- Tests green **with counts**; builds green with the tool named.
- Behavior observed where it runs: dev-server smoke, compiled-binary boot, DOM render check, a real `curl` — matched to the surface.
- The PM independently smokes anything cheap to verify (a `curl`, a `musher whoami`, a boot) rather than relaying agent claims unchecked.

## Harness delta

Every ticket closes with *what did this ticket teach the system?* — and the PM **acts on it immediately** (fold the rule into this playbook, a decision, or the next ticket), not just records it. "None" is a valid answer; absence is not.

## Rules of the road

- **The board is Musher.** Work it through the `musher` CLI; never fall back to markdown ticket files. A missing capability is a gap in `../cli` or `../musher/api` — delegate it.
- **Decisions live in Musher** as governed documents (`musher docs`, `kind=decision`). Record the choice and its rationale; supersede rather than rewrite (admin-gated `accept`/`reject`/`supersede`).
- **`platform/` is product + system truth** — the current specs for Musher (the board, the ticket/board model, intake, ops). Read them as law; spec ↔ implementation divergence is a bug fixed in one of them.

## Multi-human notes

Conventions are team-shaped even solo: an accountable human owns each product-shaping ticket; rubric / decision-acceptance / cross-owner changes go through the owner; RBAC keeps non-technical teammates (viewers) able to read and comment but not move state. The `musher` CLI acts as whoever's token it carries — so the audit trail names the human, not a bot.
