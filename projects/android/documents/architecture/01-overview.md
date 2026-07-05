# Android — Architecture Overview (stub)

> Status: stub — fill in when the sub-project is built.

## Purpose

The native Android client for the Gangline example workspace: a Jetpack Compose app
built on MVVM that renders screens and reads/writes data through the `api` service
via Retrofit.

## High-level components

A real version would be organized into these layers:

- **UI (Compose)** — Material3 screens that observe state and emit user intents.
- **ViewModels** — hold screen state as `StateFlow`, call repositories, survive rotation.
- **Repositories** — mediate between remote (Retrofit) and any local cache; return a `Result`.
- **Network** — Retrofit services, OkHttp interceptors (auth header), Moshi models.
- **DI (Hilt)** — provides the Retrofit instance, repositories, and viewModels.

## Data flow

```
screen → viewModel → repository → Retrofit service → API → back up as StateFlow → recompose
```

The viewModel exposes a single UI state; the screen collects it and recomposes on change.
Errors are carried in the `Result` wrapper, not thrown across layers.

## TODO

- List the actual screens and their navigation graph.
- Document the auth flow and where the JWT is stored/attached.
- Describe the caching/offline strategy, if any.
- Add per-screen state notes once viewModels exist.
