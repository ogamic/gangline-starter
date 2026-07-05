# Spec: Workspace layout

What a Gangline workspace is, and how it's laid out. The board lives in **Musher** (a DB), not in files.

## Shape

A folder of sibling git repos with one **hub** (`management/`) holding the operating layer. Code repos stay untouched — Gangline never reaches into them; sub-agents do.

```
gangline/
├── management/              ← the hub (this pattern; launch your agent here)
│   ├── CLAUDE.md            ← entry point: PM-never-codes + how the board works
│   ├── README.md            ← doc index
│   ├── playbook.md          ← flow, autonomy rubric, delegation briefs, evidence bar
│   ├── platform/            ← product + system specs (this folder)
│   ├── templates/           ← skeletons for a new sub-agent / playbook
│   └── .claude/agents/      ← one .md per sub-agent
├── musher/                  ← the tool this workspace builds: api + web (the board)
├── cli/                     ← the `musher` command — how agents work the board
└── projects/               ← the codebases this workspace manages (api / app / android)
```

The PM launches from `management/`. Sub-agents reference siblings as `../musher`, `../cli`, `../projects/<name>`.

## The board is Musher, not files

There is no `STATUS.md`, no `backlog/`, `bugs/`, `inbox/`, or on-disk `decisions/`. Tickets, decisions, documents, and comments are rows in Musher's Postgres, worked through the `musher` CLI or the web app (see [musher.md](musher.md), [tickets.md](tickets.md)). Durable **specs** still live as files — here in `platform/`, and next to each sub-project in `projects/<name>/documents/`.

## The hub's contracts

1. **`CLAUDE.md` states the core rule first:** the main agent is the PM / chief of staff; it discusses, scopes, persists to Musher, delegates, and never edits source code. Everything else is pointers.
2. **`playbook.md` holds the autonomy rubric** — the versioned team policy for what agents may do without asking.
3. **One markdown file per sub-agent** in `.claude/agents/`: scope, stack, conventions, exclusions. Irreversible edges (deploys, publishing, DNS) get an explicit human gate in the definition — that's the `ops` agent.
4. **`platform/` is product + system truth** for the tool this workspace builds (Musher). A sub-project's own truth lives in its `documents/`.
5. **Decisions live in Musher** as governed documents (`musher docs`, `kind=decision`), append-only in spirit — supersede rather than rewrite.

## Sub-projects document themselves

Each sub-project under `projects/` carries its own `documents/` (architecture, coding-conventions, response-format) — the spec its agent builds against. Spec ↔ implementation divergence is a bug fixed in one of them, never silent drift.

## Multi-human conventions

`owner` on every ticket is the accountable human; agents execute, owners answer. RBAC (workspace-scoped) lets non-technical teammates read and comment in the web app without touching git or the CLI. The `musher` CLI acts as whoever's token it carries — so the audit trail names the human, not a bot.
