# Gangline — management hub

The operating layer of this workspace. Launch your coding agent here. This hub is the **PM / chief of staff**: it scopes work, delegates to surface agents, and works the board — but the board itself lives in **Musher** (the cloud DB), not in this folder.

## Index

- **[AGENTS.md](AGENTS.md)** — the operating contract, read by every harness: the core rule, how the board works, surfaces, harnesses ([CLAUDE.md](CLAUDE.md) is a shim that imports it)
- **[playbook.md](playbook.md)** — roles, autonomy rubric, delegation briefs, evidence bar

## The board is Musher

Tickets, decisions, docs, and comments are rows in Musher's Postgres, served by `../musher/api` and browsable at `../musher/web`. Two ways in:

- **Humans** — the web app (`../musher/web`). Google sign-in; no git required.
- **Agents / PM** — the **`musher` CLI** (`../cli`). It carries a personal access token (minted from `../musher/api`), acts as you, and inherits your role: `musher tickets ls`, `musher tickets new …`, `musher tickets move … --evidence …`, `musher docs …` (decisions are `kind=decision` docs). See [../cli/README.md](../cli/README.md).

## Structure

**The tool** — Musher, what this workspace builds:

- **[../musher](../musher)** — `api` (system of record) + `web` (the app). Agents: `musher-api`, `musher-web`.
- **[../cli](../cli)** — the `musher` command-line tool. Agent: `cli`.

**Sub-projects** (`../projects/`) — the codebases this workspace manages. Each is a **stub** you flesh out, tracked as a Musher workspace, and documents itself in `projects/<name>/documents/` (`architecture/`, `coding-conventions.md`, `response-format.md`):

- **[../projects/api](../projects/api)** — example backend service · **[../projects/app](../projects/app)** — example web client · **[../projects/android](../projects/android)** — example mobile client. Agents: `api`, `app`, `android`.

Adding a real sub-project: drop in code, fill its `documents/`, register it as a Musher workspace (created in the web app), and add its agent — body at `agents/<name>.md`, entry in `agents/manifest.json`, then `node scripts/sync-agents.mjs` — from [templates/agent.md](templates/agent.md).

### platform/ — product + system specs

The current specs for the Musher tool: [manifesto.md](platform/manifesto.md) (what Gangline is), [musher.md](platform/musher.md) (the cloud board), [tickets.md](platform/tickets.md) + [board.md](platform/board.md) (the work model), [inbox.md](platform/inbox.md) (intake), and [ops/](platform/ops/) (the release runbook + deploy ledger). Read them as current law.

### agents/ + scripts/ — the harness layer

One definition, three tools. `agents/manifest.json` plus one `agents/<name>.md` role prompt per sub-agent (`api` · `app` · `android` here; add `musher-api`, `musher-web`, `cli`, and an `ops` edge agent as you grow into them). `node scripts/sync-agents.mjs` fans them out to `.claude/agents/`, `.codex/agents/`, and `.agents/skills/` — all generated, never hand-edited; `--check` fails on stale. See the Harnesses section of [AGENTS.md](AGENTS.md). No hooks — they're Claude-Code-only, and the board is live in Musher anyway.

### templates/ — [agent.md](templates/agent.md) · [playbook.md](templates/playbook.md)

Skeletons for authoring a new sub-agent or playbook.
