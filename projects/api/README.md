# API — backend service (stub)

> **Stub.** This is an example sub-project slot in the Gangline workspace — there's
> no implementation yet. Replace it with your real backend service. It's tracked in
> Musher as the `api` workspace, and its own docs live in `documents/`.

## Intended stack

Node.js + Express + TypeScript + PostgreSQL — a REST API with JWT auth.

## Planned structure

A real version of this service would look roughly like:

```
api/
├── src/
│   ├── routes/         # Express routers, one per resource
│   ├── services/       # business logic, no HTTP concerns
│   ├── models/         # PostgreSQL data access / query layer
│   ├── middleware/     # auth (JWT), validation, error handler
│   ├── config/         # env loading, db pool, constants
│   └── index.ts        # app bootstrap
├── tests/              # unit + integration tests
└── migrations/         # SQL / schema migrations
```

## Documents

- [`documents/architecture/01-overview.md`](documents/architecture/01-overview.md) — what the service is and how requests flow through it
- [`documents/coding-conventions.md`](documents/coding-conventions.md) — structure, naming, error handling, testing, git
- [`documents/response-format.md`](documents/response-format.md) — how the `api` sub-agent reports finished work
