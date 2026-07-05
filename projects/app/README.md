# App — web client (stub)

> **Stub.** This is an example sub-project slot in the Gangline workspace — there's
> no implementation yet. Replace it with your real web client. It's tracked in
> Musher as the `app` workspace, and its own docs live in `documents/`.

## Intended stack

React + Vite + TypeScript + Tailwind — a single-page application (SPA) that talks to
the `api` service.

## Planned structure

A real version of this client would look roughly like:

```
app/
├── src/
│   ├── routes/         # route components / pages
│   ├── components/     # reusable UI, presentational-first
│   ├── lib/            # api client, hooks, formatters
│   ├── stores/         # client state (e.g. zustand)
│   ├── main.tsx        # app entry, router mount
│   └── index.css       # Tailwind entry
├── public/             # static assets
└── index.html          # Vite HTML entry
```

## Documents

- [`documents/architecture/01-overview.md`](documents/architecture/01-overview.md) — the SPA's shape and how a screen fetches and renders data
- [`documents/coding-conventions.md`](documents/coding-conventions.md) — structure, naming, error handling, testing, git
- [`documents/response-format.md`](documents/response-format.md) — how the `app` sub-agent reports finished work
