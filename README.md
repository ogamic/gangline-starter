# Gangline

**An operating system for teams of humans and coding agents.**

In dog sledding, the *gangline* is the central line that connects every dog's harness to the sled. A harness makes one dog useful; the gangline makes them a team. The AI world has spent years building better harnesses — Claude Code, Codex, Cursor, subagent packs. Gangline is the layer above: the line that connects many harnessed workers — human and AI — into one team pulling one load.

> Many harnesses. One line.

## What this is

Gangline is a **workspace-level operating model** for human + agent teams, plus the tool that runs it — **Musher**, a shared board (tickets, decisions, docs, comments) that both humans and agents work through.

- **A board with two doors.** Humans work it in a web app (no git, no CLI); agents and the PM work the *same* board through a command-line tool that acts as a real user and inherits their permissions. One source of truth, hit identically by both.
- **An org chart for agents.** A PM agent coordinates; domain sub-agents execute; humans gate the decisions that are genuinely theirs. Who may do what without asking is written down, versioned, and reviewable.
- **DB-native.** The board is rows in Postgres, not files. There is no `STATUS.md` to go stale and no second source of truth to drift.

It is **not** a framework you install into a single codebase, not a persona theater that role-plays an agile team, and not a subagent parts catalog. Gangline assumes your harnesses already work; it organizes them.

## This repo is the starter

This is a **template** — the operating layer plus worked example sub-projects. Use it to stand up your own workspace:

```bash
# 1. Use this template (or clone) → your own workspace repo
git clone <your-workspace> my-workspace && cd my-workspace/management
#    open your coding agent HERE, in management/ — Claude Code, Codex, or Antigravity
```

`management/` is the hub — the PM agent's home. Start with **[management/README.md](management/README.md)** (the hub index) and **[management/playbook.md](management/playbook.md)** (the operating model: flow, autonomy rubric, evidence bar).

Then bring up a **board** — Musher runs separately (its own repo), self-hosted with Postgres in Docker:

```bash
# 2. In the Musher repo: start Postgres + API + web, then open the app and sign in
docker compose up        # then http://localhost:5173
```

The PM and agents work that same board from the terminal with the **`musher` CLI** (its own package — `@ogamic/musher-cli`). It carries a personal access token, acts as you, and inherits your role:

```bash
# 3. Install the CLI, point it at your board, and drive
musher login
musher tickets ls                              # read the board
musher tickets new --title "…" --workspace <slug>
musher tickets move <id> done --evidence "…"   # done requires evidence
musher docs ls [--kind decision]               # docs + decisions (kind=decision)
```

Workspaces themselves are created in the web app.

## How it works

- **The hub is `management/`** — launch your agent there. It holds the operating layer; your code lives in sibling repos.
- **A PM agent runs the hub** and never writes code — it scopes work into tickets and delegates to **sub-agents**, one per surface (defined once in `management/agents/`).
- **Harness-neutral.** Roles are written once and generated out to Claude Code, Codex, and Antigravity by `management/scripts/sync-agents.mjs`; `management/AGENTS.md` is the shared contract every harness reads.
- **The board is Musher** (Postgres): tickets, decisions, and docs are rows. Machine state (lane, priority, owner) is columns; human judgment (context, plan, outcome) is the body.
- **Decisions are governed documents** (`kind=decision`) — append-only in spirit; you supersede rather than rewrite.
- **What the product does** lives in `management/platform/` — the single source of truth for the Musher tool.

## What's in this template

```
management/   ← the hub: launch your agent here (AGENTS.md, playbook.md, platform specs, sub-agents)
projects/     ← worked example stubs (api / app / android), each documenting itself
```

`projects/api`, `projects/app`, and `projects/android` are **worked example stubs** of managed sub-projects — keep them to learn the pattern, or replace them with your own (each as its own repo). Musher (the board) and the `musher` CLI are obtained separately — self-host the one, install the other.

## Adding a real sub-project

Drop its code into `projects/<name>/`, fill in its `documents/` (architecture, conventions, response-format), register it as a Musher workspace (created in the web app), and add its agent: body at `agents/<name>.md`, entry in `agents/manifest.json`, then `node scripts/sync-agents.mjs` (see `templates/agent.md`). The sub-project's `documents/` is the spec its agent builds against.

## License

MIT — see [LICENSE](LICENSE).
