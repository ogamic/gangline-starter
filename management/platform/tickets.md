# Spec: Tickets

The work-item model. Tickets are **rows in Musher's Postgres**, not files — created and worked through the `musher` CLI (`../cli`) or the web app. This spec is the contract; `../musher/api` enforces it.

## Fields

| Field | Type | Required | Rules |
|---|---|---|---|
| `id` (uuid) | uuid | auto | Primary key; not human-facing |
| `number` | int | auto | The display id (`#1024`), unique, allocated by the API |
| `title` | string | yes | One line |
| `type` | enum | yes | `feature` \| `bug` \| `refactor` \| `maintenance` \| `harness` |
| `state` | enum | yes | Lane; see the state machine. Default `draft` |
| `priority` | enum | yes | `high` \| `med` \| `low` |
| `owner` | string | auto | The accountable **human** — stamped with the creator's name at creation |
| `agents` | list | no | Executing sub-agents, by agent-definition name |
| `epic` | string | no | Groups tickets on the board |
| `waiting_on` | string | conditional | Names the person/event when `await` or `blocked` |
| `body_md` | markdown | no | The spec/context — the brief the agent builds against |

Comments are separate rows (author + timestamp + body), fetched via `tickets comments <id>` — `tickets get` also shows them inline.

## State machine

Stored values and their board labels:

| Value | Board label | Meaning |
|---|---|---|
| `draft` | **To Do** | Queued / being scoped; nobody's started |
| `open` | **In Progress** | An agent is actively on it |
| `await` | **Await** | At a checkpoint; needs a named human action (`waiting_on`) |
| `blocked` | **Blocked** | Cannot proceed; external dependency (`waiting_on`) |
| `done` | **Done** | Complete, with evidence |

Board column order: **To Do → In Progress → Await → Blocked → Done**.

Allowed transitions (enforced server-side — you cannot skip lanes):

```
draft  → open
open   → await | blocked | done | draft
await  → open | blocked | done
blocked→ open | await | done
done   → open            (reopen)
```

**The evidence gate:** moving to `done` requires non-empty evidence — the API rejects it otherwise. This is the "done requires proof, not vibes" rule made structural.

## Working the board (CLI)

```
musher tickets ls [--workspace <slug>] [--lane <lane>] [--json]
musher tickets get <id>                       # ticket + body + comments
musher tickets new --title "…" --workspace <slug> [--type --prio --epic --agents a,b --body]
musher tickets move <id> <lane> [--evidence "…"]   # → done requires evidence
musher tickets comment <id> "…"               # progress + outcomes
musher tickets edit <id> [--title|--prio|--type|--epic|--agents|--body …]
```

## Discipline

- **Search before open** (`musher tickets ls`) — extend a related ticket or add a phase in its body; don't open a sibling.
- **One ticket = one shippable unit.** Multi-step work = phases in the body.
- **Close with the outcome + evidence in a comment**, then move to `done`.
