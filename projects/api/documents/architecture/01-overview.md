# API — Architecture Overview (stub)

> Status: stub — fill in when the sub-project is built.

## Purpose

The backend service for the Gangline example workspace: it exposes a REST API over
HTTP, authenticates callers with JWT, and persists domain data in PostgreSQL.

## High-level components

A real version would be organized into these layers:

- **HTTP layer** — Express app, routers per resource, request logging.
- **Middleware** — JWT auth guard, request validation (Zod), centralized error handler.
- **Services** — business logic, transaction boundaries; no knowledge of HTTP.
- **Models / data access** — parameterized queries against PostgreSQL, mapping rows to domain types.
- **Config** — environment loading, connection pool, feature flags.

## Data flow

```
request → route → middleware (auth + validate) → service → model → PostgreSQL → response
```

Errors thrown anywhere downstream bubble to the central error middleware, which shapes
them into a consistent `{ code, message }` JSON body.

## TODO

- Define the actual resource list and their endpoints.
- Document the auth model (token issuance, refresh, claims).
- Describe the migration workflow and seed data.
- Add per-resource sequence notes once services exist.
