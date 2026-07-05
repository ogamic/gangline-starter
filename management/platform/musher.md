# Spec: Musher — the cloud board

Musher is the **board of record** for a Gangline workspace: tickets, decisions, documents, and comments as rows in **Postgres**, not markdown files. It is DB-native (ADR 0003, the cloud pivot) and supersedes the retired git-native `mush` plumbing.

Three parts, all siblings of this hub:

- **`../musher/api`** — the system of record. Fastify + TypeScript + PostgreSQL + Drizzle. Auth (Google OAuth / dev-login → JWT; personal access tokens `msh_…`), RBAC, the state machine, drift detection. Agent: `musher-api`.
- **`../musher/web`** — the app humans use. React 19 + Vite + TanStack Router + shadcn/ui. Board / Docs / Team views, live from the API (decisions render inside Docs as `kind=decision`). Agent: `musher-web`.
- **`../cli`** — the `musher` command. How agents and the PM work the board. Agent: `cli`.

## Two doors, one board

- **Humans** → the web app. Google sign-in or the dev role picker; no git, no CLI.
- **Agents / PM** → the `musher` CLI. Carries a personal access token, acts as its user, and **inherits that user's role** — the same RBAC humans hit.

Both hit the same Postgres. There is no second source of truth to drift.

## RBAC

Roles are `viewer` / `editor` / `admin`, enforced in the API per route and **scoped to workspace membership** — a user's role applies only in workspaces they belong to (a non-member is denied, reads included).

- `viewer` — read everything + comment
- `editor` — + write tickets / documents (decisions are documents with `kind=decision`)
- `admin` — + manage roles, accept/reject/supersede decisions (governed-document transitions), delete

## Runs local or cloud (ADR 0006)

Musher is self-hostable. The **dev loop** runs the API + web natively with Postgres in Docker (`../musher/start.sh`). A **self-contained mode** brings the whole stack up in Docker for users who just want to run it, with dev-login auth and no accounts. The same images deploy to production (env-flipped). Local and cloud use the **same CLI** — only the endpoint/token differ.

## What it is not

- **Not markdown ticket files.** A missing capability is a gap in `../cli` or `../musher/api` — delegate it; never fall back to on-disk tickets.
- **Not git-frontmatter plumbing.** The `mush status/sweep/board` model, `gang.yaml`, and `STATUS.md` are retired. Musher's board is queried live from the DB.
