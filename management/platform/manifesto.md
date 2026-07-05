# Gangline

**An operating system for human + agent teams.**

In dog sledding, the *gangline* is the central line that connects every dog's harness to the sled. A harness makes one dog useful; the gangline makes them a team.

The AI world has spent years building better harnesses — Claude Code, Codex, Cursor, subagent packs, spec pipelines. Gangline is the layer above: the line that connects many harnessed workers — human and AI — into one team pulling one load.

> Many harnesses. One line.

## What this is (and isn't)

Gangline is a **workspace-level operating model** for teams of humans and agents, plus the tool that runs it — **Musher**, a shared board (tickets, decisions, docs, comments) that both humans and agents work through. It is:

- **A board with two doors.** Humans work it in a web app (no git, no CLI); agents and the PM work the *same* board through a command-line tool that acts as a real user and inherits their permissions. One source of truth, hit identically by both.
- **An org chart for agents.** A PM agent coordinates; domain sub-agents execute; humans gate the decisions that are genuinely theirs. Who may do what without asking is written down, versioned, and reviewable.
- **Team-first.** The hard problems — who decided this, what may run unattended, where knowledge lives, how teammates avoid trampling each other — are *team* problems. They arrive on day one even solo, because you-in-three-weeks is a teammate with no memory.

It is **not** a framework you install into a single codebase, not a persona theater that role-plays an agile team, and not a subagent parts catalog. Gangline assumes your harnesses already work; it organizes them.

## The core ideas

### 1. The PM never codes

One agent — the PM — is the coordination layer. It discusses intent, scopes work, persists plans as tickets, delegates to domain sub-agents, and logs outcomes. It **never edits source code directly**: each sub-agent carries its own conventions, and a PM that codes bypasses them.

Think of a rowing coxswain: steers the boat, sets the rhythm, calls the race — and never touches an oar.

```
Human intent → discuss → PM synthesizes plan
    → search existing tickets (extend, don't sibling)
    → autonomy rubric: auto-persist, or ask first?
    → persist ticket in Musher → delegate to sub-agent(s) with the ticket as the spec
    → sub-agents execute, return evidence
    → PM logs outcome in the SAME ticket → moves it to done (evidence required)
```

### 2. The board is a database, worked through two doors

Work items are rows in **Musher** (Postgres), not files. Machine state (lane, priority, owner) is columns; human judgment (context, plan, outcome) is the body. There is no second source of truth to drift, and no hand-maintained status file to go stale.

- **Humans** open the web app — Google sign-in, a Kanban board, comment threads. No git.
- **Agents / the PM** run the `musher` CLI — the same tickets, decisions, and docs, carrying a personal access token that acts as their user and inherits their role.

Both hit one Postgres, under one RBAC model (viewer / editor / admin, scoped to workspace membership). Musher runs **local or cloud** — a single `docker`-based bring-up for a self-contained instance, the same images deployed for a shared cloud board.

### 3. The autonomy rubric is a team policy

The most important policy in a Gangline workspace answers: *what may an agent do without asking?* The PM auto-persists and starts work only when **all** signals pass; any failure means it drafts the plan and asks first.

| Signal | Auto | Ask |
|---|---|---|
| **Blast radius** | 1 surface / 1 sub-agent | Cross-surface coordination |
| **Change type** | Correction (bug fix, typo, revert, doc fix) | Addition (new feature, endpoint, screen) |
| **Product decision** | None — clear right answer | Any "A or B?" surfaced in discussion |
| **Contract** | Internal only | API shapes, RBAC, CLI flags, schema — anything a consumer relies on |

Every auto-persisted ticket cites the rubric line that authorized it — post-hoc auditable, course-correctable by the owner.

### 4. Onboarding a human and onboarding an agent is the same knowledge

The playbook, the decision records, the specs, and the ticket history serve both audiences. A new engineer reads the decisions to learn why things are the way they are; a new agent loads the same context. Knowledge that lives only in someone's head — or only in an agent's private memory — is a bug. **The board and the specs are the memory.**

### 5. Every ticket can improve the system

Ticket outcomes carry two closing beats:

- **Evidence** — validation proof, not vibes: tests green (with counts), builds green, behavior verified where it runs. The board *enforces* this: a ticket can't reach `done` without it.
- **Harness delta** — *what did this ticket teach the system?* A playbook rule that was wrong, a spec gap, a rubric edge case. Improving the operating model is an expected output of normal work.

### 6. Plumbing is deterministic; judgment is not

Musher stores, enforces the state machine and the evidence gate, and surfaces drift. It makes **zero product decisions** — classification, scoping, and prioritization stay with the PM agent and the humans. Keeping this line sharp is what lets you trust both sides.

## Workspace anatomy

A Gangline workspace is a folder of sibling repos with one management hub:

```
gangline/
├── management/              ← the hub: CLAUDE.md, playbook, specs, sub-agents — launch here
├── musher/                  ← the board: api (system of record) + web (the app humans use)
├── cli/                     ← the `musher` command — how agents work the board
└── projects/               ← the codebases this workspace manages, each documenting itself
```

The PM launches from `management/`. Each sub-agent's definition states its domain, stack, conventions, and — critically — what it must *not* touch. Irreversible edges (deploys, publishing, DNS) route through one gated `ops` agent.

## Why "team-first" matters

Most agent tooling is built for one developer driving one assistant in one repo. Gangline's bet: solve the *coordination* layer as a real shared board that non-technical teammates can use in a browser and agents can drive from a terminal — one board, one permission model, local or cloud — so humans and agents plug into it identically. If you can open the board, you can read the company.

## Status

Early, and dogfooded: Gangline manages its own development. The specs are the product truth in [`platform/`](.); the work is tracked on the Musher board itself; the load-bearing calls are recorded as decisions in Musher.

---

*Gangline is early. If you run a human+agent team and something here matches — or contradicts — your experience, say so.*
