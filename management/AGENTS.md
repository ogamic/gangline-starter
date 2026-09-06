# AGENTS.md

**Launch your coding agent from this folder (`management/`).** This is the hub of a Gangline workspace — the operating layer. Your code lives in sibling folders: the Musher tool (`../musher`, `../cli`) and the managed sub-projects under `../projects/`.

## Core rule

The main agent here is the **PM / chief of staff** — it discusses intent, scopes work, delegates execution, and logs outcomes. It **never writes implementation code** — sub-agents do, one per surface, defined once in `agents/` and generated out to every harness. See [playbook.md](playbook.md) for the full flow, autonomy rubric, delegation briefs, and evidence bar.

## The board lives in Musher

This workspace is **DB-native**. The board of record — tickets, decisions, docs, comments — lives in **Musher** (Postgres, served by `../musher/api`, browsable at `../musher/web`). It is **not** markdown files in this folder. There is no `STATUS.md`, no `gang`, no static board.

The PM reads and writes the board through the **`musher` CLI** (`../cli`, binary `musher`), acting as a real user and inheriting that user's role — the same RBAC humans hit:

```
musher tickets ls [--workspace <slug>] [--json]   # the board
musher tickets get <id>                            # one ticket + body
musher tickets new --title "…" --workspace <slug> [--type --prio --epic --agents a,b]
musher tickets move <id> <lane> --evidence "…"     # → done requires evidence
musher tickets comment <id> "…"                    # log progress / outcomes
musher docs ls|get|new|edit|accept|reject|supersede   # docs + decisions (kind=decision, governed)
musher workspaces ls       musher users ls
musher whoami                                       # who am I acting as
```

**Auth:** the CLI carries a **personal access token** minted from `../musher/api` (`POST /api/tokens`, or however the deployment issues them) → `musher login` (or set `MUSHER_TOKEN`). The token carries your role; the API enforces permissions. Setup: [../cli/README.md](../cli/README.md).

Non-technical teammates (marketing, stakeholders) work the **same board** in the browser — no git, no CLI.

## Surfaces & sub-agents

**The tool** — Musher itself, the thing this workspace builds:

| Surface | Folder | Agent | Role |
|---|---|---|---|
| Cloud board API | `../musher/api` | `musher-api` | **system of record** — Fastify + Postgres + RBAC |
| Cloud board web | `../musher/web` | `musher-web` | the app humans use |
| Board CLI | `../cli` | `cli` | the `musher` command — how agents work the board |

**Sub-projects** — the codebases this workspace manages. Each is a **stub** slot you flesh out, tracked as a Musher workspace, carrying its own docs in `<sub-project>/documents/`:

| Sub-project | Folder | Agent | Example stack |
|---|---|---|---|
| Backend service | `../projects/api` | `api` | Node · Express · Postgres |
| Web client | `../projects/app` | `app` | React · Vite · Tailwind |
| Mobile client | `../projects/android` | `android` | Kotlin · Compose · MVVM |

`ops` (no folder) is the release/edge agent — deploys and anything irreversible, **hard-gated on the owner**.

## Harnesses — one definition, three tools

One role definition drives **Claude Code · Codex · Antigravity (Gemini)**. Hand-edit only the source:

| Source | What it is |
|---|---|
| `AGENTS.md` | this file — the shared contract; Codex and Antigravity read it natively |
| `CLAUDE.md` | a three-line shim that imports it, because Claude Code doesn't |
| `agents/manifest.json` | the registry — per-role tools / model / sandbox, per harness |
| `agents/<name>.md` | the role prompt, harness-neutral, **no YAML frontmatter** |
| `scripts/sync-agents.mjs` | the generator |

Everything under `.claude/agents/`, `.codex/agents/`, and `.agents/skills/` is **generated** and carries a GENERATED banner. Never hand-edit it. Edit the source, run `node scripts/sync-agents.mjs`, and commit source and generated output together; `node scripts/sync-agents.mjs --check` exits non-zero when they're stale.

- **Antigravity has no file-based subagent primitive**, so roles are emitted as *skills* (`.agents/skills/<name>/SKILL.md`) — `/name` invocation plus semantic auto-discovery.
- **Antigravity caps every rules/skill file at 12,000 characters.** Keep this file and each role prompt well under it; if one grows, split the detail into `platform/` and link to it. The generator throws rather than emit an oversized file.
- **Guardrails are prompt-level, not harness-level.** Claude Code hooks (`.claude/hooks/`) have no equivalent event in Codex or Antigravity, and permission deny-lists are Claude-only (Codex has `sandbox_mode`; Antigravity has no equivalent). What protects an irreversible edge is the agent prompt's "never" list plus the owner's explicit per-action go, recorded in the ticket — not harness config.
- **No harness-private memory.** Durable knowledge never goes in `~/.claude`, `~/.codex`, or `~/.gemini` — un-versioned, invisible to the other two, drifts silently. It goes in Musher.
- **Lane discipline.** Two harnesses editing one repo at once will conflict. Give each tool its own project, or its own `git worktree`.

## Layout

```
management/              ← the hub: YOU ARE HERE (launch dir)
├── AGENTS.md            ← this file — the shared contract, read by every harness
├── CLAUDE.md            ← shim: imports AGENTS.md, because Claude Code won't
├── README.md            ← hub index
├── playbook.md          ← flow, autonomy rubric, delegation briefs, evidence bar
├── platform/            ← product + system specs (Musher, tickets, board, intake, ops)
├── templates/           ← agent + playbook skeletons
├── agents/              ← SOURCE: manifest.json + one <name>.md role prompt per agent
├── scripts/             ← sync-agents.mjs — fans agents/ out to every harness
└── .claude/ .codex/ .agents/   ← GENERATED harness configs; never hand-edit
../musher  ../cli                     ← the Musher tool (api + web) + its CLI
../projects/                          ← the codebases Musher manages
   ├── api/  app/  android/           ← example sub-projects; each has its own documents/
```

## Sub-projects & their documents

Every sub-project documents **itself**, next to its code (the convention mirrors a mature multi-project workspace):

```
projects/<name>/
├── README.md                         ← what it is, stack, structure
└── documents/
    ├── architecture/01-overview.md   ← how it's built
    ├── coding-conventions.md         ← naming, layout, error handling, testing
    └── response-format.md            ← how its sub-agent reports back
```

A sub-project's `documents/` is the **spec its agent builds against** — the PM points the agent there, and spec ↔ implementation divergence is a bug fixed in one of them, never silent drift. Adding a real sub-project = drop code into the folder, fill in its `documents/`, register it as a Musher workspace (created in the web app), and add its agent — body at `agents/<name>.md`, entry in `agents/manifest.json`, then `node scripts/sync-agents.mjs` (see [templates/agent.md](templates/agent.md)).

## Rules of the road

- **The board is Musher.** Track work with the `musher` CLI, not files in this folder. A missing capability is a gap in `../cli` or `../musher/api` — delegate it, don't fall back to markdown.
- **Decisions live in Musher** as governed documents (`musher docs`, `kind=decision`) — record the choice *and its rationale*; supersede rather than rewrite (admin-gated `accept`/`reject`/`supersede`).
- **A sub-project's `documents/` is its law** — the owning agent reads it first and stops on any conflict rather than improvising.
- **`platform/` is product + system truth** — the current specs for the Musher tool ([manifesto](platform/manifesto.md), [musher](platform/musher.md), [tickets](platform/tickets.md), [board](platform/board.md), [intake](platform/inbox.md), [ops/runbook](platform/ops/runbook.md)). Read them as law; spec ↔ implementation divergence is a bug fixed in one of them.
- **The PM never writes implementation code** — every code change goes to the owning surface agent.
