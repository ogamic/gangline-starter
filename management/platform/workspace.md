# Spec: Workspace layout

What a Gangline workspace is, and how it's laid out. The board lives in **Musher** (a DB), not in files.

## Shape

A folder of sibling git repos with one **hub** (`management/`) holding the operating layer. Code repos stay untouched — Gangline never reaches into them; sub-agents do.

```
gangline/
├── management/              ← the hub (this pattern; launch your agent here)
│   ├── AGENTS.md            ← entry point: PM-never-codes + how the board works
│   ├── CLAUDE.md            ← shim: imports AGENTS.md for Claude Code
│   ├── README.md            ← doc index
│   ├── playbook.md          ← flow, autonomy rubric, delegation briefs, evidence bar
│   ├── platform/            ← product + system specs (this folder)
│   ├── templates/           ← skeletons for a new sub-agent / playbook
│   ├── agents/              ← SOURCE: manifest.json + one .md role prompt per sub-agent
│   ├── scripts/             ← sync-agents.mjs — fans agents/ out to every harness
│   └── .claude/ .codex/ .agents/   ← GENERATED harness configs; never hand-edit
├── musher/                  ← the tool this workspace builds: api + web (the board)
├── cli/                     ← the `musher` command — how agents work the board
└── projects/               ← the codebases this workspace manages (api / app / android)
```

The PM launches from `management/`. Sub-agents reference siblings as `../musher`, `../cli`, `../projects/<name>`.

## The board is Musher, not files

There is no `STATUS.md`, no `backlog/`, `bugs/`, `inbox/`, or on-disk `decisions/`. Tickets, decisions, documents, and comments are rows in Musher's Postgres, worked through the `musher` CLI or the web app (see [musher.md](musher.md), [tickets.md](tickets.md)). Durable **specs** still live as files — here in `platform/`, and next to each sub-project in `projects/<name>/documents/`.

## The hub's contracts

1. **`AGENTS.md` states the core rule first:** the main agent is the PM / chief of staff; it discusses, scopes, persists to Musher, delegates, and never edits source code. Everything else is pointers.
2. **`playbook.md` holds the autonomy rubric** — the versioned team policy for what agents may do without asking.
3. **One markdown file per sub-agent** in `agents/`: scope, stack, conventions, exclusions — plus its routing `description` and per-harness settings in `agents/manifest.json`. Irreversible edges (deploys, publishing, DNS) get an explicit human gate in the definition — that's the `ops` agent. The `.claude/`, `.codex/`, and `.agents/` copies are generated.
4. **`platform/` is product + system truth** for the tool this workspace builds (Musher). A sub-project's own truth lives in its `documents/`.
5. **Decisions live in Musher** as governed documents (`musher docs`, `kind=decision`), append-only in spirit — supersede rather than rewrite.

## One definition, three harnesses

The hub is harness-neutral. A role is written once in `agents/<name>.md`, registered in
`agents/manifest.json`, and `node scripts/sync-agents.mjs` emits the Claude Code, Codex,
and Antigravity configs; `--check` fails when they're stale. Why it's built this way:

- **A generator, not three hand-kept configs.** The alternative — maintaining
  `.claude/agents/*.md`, `.codex/agents/*.toml`, and Antigravity's skills by hand — drifts
  the moment one is edited and the others aren't, and drift in a role prompt is silent:
  the same request gets a different agent depending on which tool you happened to open.
  One source plus a `--check` that fails on stale makes divergence impossible to commit.
  The same reasoning splits `CLAUDE.md` into `AGENTS.md` + a three-line shim — Codex and
  Antigravity read `AGENTS.md` natively; only Claude Code needs the import.
- **Roles become *skills* under Antigravity.** Antigravity has no file-based subagent
  primitive — its agent list is server-side, not in the repo — so a role is emitted as
  `.agents/skills/<name>/SKILL.md`, which gives both `/name` invocation and semantic
  auto-discovery. That's the closest faithful mapping, not a workaround to remove later.
- **12,000 characters is a hard cap** on any Antigravity rules/skill file. `AGENTS.md` and
  every role prompt stay under it, and the generator throws rather than emit a file
  Antigravity would silently truncate. Detail that outgrows the cap belongs in `platform/`
  or a sub-project's `documents/`, linked from the prompt.
- **Hooks and permission deny-lists deliberately do not port.** Claude Code hooks have no
  equivalent event in Codex or Antigravity, and deny-lists are Claude-only (Codex offers
  `sandbox_mode`; Antigravity offers nothing). Faking them per-harness would create the
  illusion of an enforced guardrail on tools that don't enforce it. So the guardrail is
  **prompt-level and human-level**: the agent's "never" list, and the owner's explicit
  per-action go recorded in the ticket. Harness config is a convenience, never the fence.
- **Lane discipline.** Two harnesses editing one repo at once will conflict. Give each tool
  its own project, or its own `git worktree`.
- **No harness-private memory.** Nothing durable goes in `~/.claude`, `~/.codex`, or
  `~/.gemini` — un-versioned, invisible to the other two, and a shadow copy of the board.
  Durable knowledge lives in Musher, per the rule above.

## Sub-projects document themselves

Each sub-project under `projects/` carries its own `documents/` (architecture, coding-conventions, response-format) — the spec its agent builds against. Spec ↔ implementation divergence is a bug fixed in one of them, never silent drift.

## Multi-human conventions

`owner` on every ticket is the accountable human; agents execute, owners answer. RBAC (workspace-scoped) lets non-technical teammates read and comment in the web app without touching git or the CLI. The `musher` CLI acts as whoever's token it carries — so the audit trail names the human, not a bot.
