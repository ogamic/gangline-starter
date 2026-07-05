# App — Architecture Overview (stub)

> Status: stub — fill in when the sub-project is built.

## Purpose

The web client for the Gangline example workspace: a React SPA served by Vite that
renders the UI and reads/writes data through the `api` service over REST.

## High-level components

A real version would be organized into these layers:

- **Router** — client-side routes mapping URLs to page components.
- **Pages / screens** — compose components and trigger data fetching.
- **Data hooks** — query/mutation hooks (e.g. React Query) wrapping the API client.
- **API client** — a thin `fetch` wrapper that attaches the JWT and parses responses.
- **Stores** — client-only state (UI, session) kept out of server-cache.
- **UI components** — presentational, styled with Tailwind utility classes.

## Data flow

```
route → query hook → API client → render (loading / data / error states)
```

Mutations run through the same client, then invalidate the relevant query so the UI
re-fetches and re-renders.

## TODO

- List the actual routes and their screens.
- Document the API client, auth token handling, and error surfaces.
- Describe state ownership: server-cache vs. client store.
- Add a component/style system note once the UI exists.
