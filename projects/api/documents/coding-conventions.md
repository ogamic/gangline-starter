# API — Coding Conventions (stub)

> Starter guidance, not an exhaustive standard. Tighten these once the service exists.

## Project structure

- Keep HTTP concerns in `routes/`, business logic in `services/`, data access in `models/`.
- A route handler stays thin: validate input, call a service, shape the response.
- No SQL in routes or services — all queries live behind the model layer.

## Naming

- Files `kebab-case.ts`; exported types/classes `PascalCase`; functions/vars `camelCase`.
- Route files named for their resource (`users.routes.ts`, `sessions.routes.ts`).
- Service functions read as verbs: `createUser`, `findSessionById`.

## Error handling

- Throw typed errors upward; never `res.status().json()` from a service.
- A single error middleware maps errors to `{ code, message }` with the right HTTP status.
- Validate request bodies/params with Zod at the edge; reject early with 400.

## Testing

- Unit-test services and pure helpers in isolation (mock the model layer).
- Integration-test routes against a disposable PostgreSQL database.
- Name tests for behavior: `creates a user when email is unique`.

## Git

- Small, focused commits; imperative subject lines (`add session refresh endpoint`).
- Branch per ticket; reference the Musher ticket id in the branch or message.
- Never commit secrets — env vars only, `.env` stays untracked.
