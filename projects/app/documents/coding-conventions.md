# App — Coding Conventions (stub)

> Starter guidance, not an exhaustive standard. Tighten these once the client exists.

## Project structure

- Pages live in `routes/`, reusable UI in `components/`, non-UI logic in `lib/`.
- Components are presentational-first; data fetching lives in hooks, not JSX.
- Keep client-only state in `stores/`; keep server data in the query cache.

## Naming

- Component files and components `PascalCase` (`SessionCard.tsx`).
- Hooks start with `use` (`useSessions`); other helpers `camelCase`.
- Prefer named exports; one primary component per file.

## Error handling

- Every data hook exposes `loading` / `error` / `data`; screens render all three.
- Surface API errors as user-facing messages, not raw thrown errors.
- Use URL state for shareable/filterable view state instead of ad-hoc local state.

## Testing

- Test components with Testing Library — assert on rendered output and interactions.
- Mock the API client at the boundary; don't hit a live backend in unit tests.
- Cover empty, loading, and error states, not just the happy path.

## Git

- Small, focused commits; imperative subjects (`add session list route`).
- Branch per ticket; reference the Musher ticket id.
- Run typecheck and lint before pushing.
