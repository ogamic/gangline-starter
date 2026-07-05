# Spec: The board

The board is the workspace's view of its tickets — served live from Musher's Postgres, not a generated file or a git lens.

## Where it comes from

- **Web** — the Board view in `../musher/web` fetches tickets from the API (`GET /api/tickets`, optionally `?workspace=<slug>`) and groups them into lanes client-side. Kanban and List modes share one lane ordering.
- **CLI** — `musher tickets ls [--workspace <slug>] [--lane <lane>] [--json]` returns the same rows; `--json` is what agents reason over.

The API is the contract: the client keeps only static display config (lane labels, colors, priority) and never reshapes data.

## Lanes

Columns, in order, map 1:1 to ticket `state` (see [tickets.md](tickets.md)):

| Column | State |
|---|---|
| **To Do** | `draft` |
| **In Progress** | `open` |
| **Await** | `await` (shows `waiting_on`) |
| **Blocked** | `blocked` (shows `waiting_on`) |
| **Done** | `done` |

Within a lane: priority high→low, then most-recently-updated. A ticket card shows number, title, priority, owner, agents, and `waiting_on` where relevant. Moving a card calls `POST /api/tickets/:id/transition`, which enforces the state machine and the evidence gate.

## Attribution

Each ticket carries its **owner** (the human who created it) and its **agents** (the sub-agents assigned). Both render on the ticket view. Per-action agent identity is not modeled — actions record the human behind the token; giving each agent its own identity is an open decision.

## Not this

There is no `mush board` HTML export, no `GET /api/board?repo=` GitHub lens, and no `STATUS.md`. Those belonged to the retired git-native model.
