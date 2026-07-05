# Gangline Starter

A template for running a **PM-orchestrated, board-native workspace** with coding agents.

A main agent acts as **PM / chief of staff** — it scopes work, delegates execution to
per-surface sub-agents, and logs outcomes. The board of record (tickets, docs, decisions)
lives in **Musher** (a self-hosted Postgres-backed app), driven by the `musher` CLI, so
the PM works the board as a real user and inherits that user's role (RBAC). Non-technical
teammates use the same board in the browser.

## What's here

```
management/                the hub / operating layer
├── CLAUDE.md              PM instructions (launch Claude Code from here)
├── playbook.md            flow, autonomy rubric, delegation briefs, evidence bar
├── platform/             product + system specs for the Musher board
├── templates/            agent + playbook skeletons
└── .claude/agents/       example per-surface sub-agents (api, app, android)
projects/                  example managed sub-projects — each self-documents
├── api/  app/  android/   README + documents/ (architecture, conventions, response-format)
```

## Use it

1. **Use this template** to create your own workspace repo.
2. Stand up a board: self-host **Musher** and install the **`musher` CLI**, then `musher login`.
3. Replace the example sub-projects under `projects/` with your own (each as its own repo),
   fill in their `documents/`, register each as a Musher workspace, and add a
   `.claude/agents/<name>.md` (see `templates/agent.md`).
4. Point your coding agent at `management/` and let the PM drive.

The `projects/` entries here are **examples** that demonstrate the convention — swap them
for real work.
