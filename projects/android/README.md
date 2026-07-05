# Android — mobile client (stub)

> **Stub.** This is an example sub-project slot in the Gangline workspace — there's
> no implementation yet. Replace it with your real Android app. It's tracked in
> Musher as the `android` workspace, and its own docs live in `documents/`.

## Intended stack

Kotlin · Jetpack Compose (Material3) · MVVM · Hilt · Retrofit/OkHttp · Moshi ·
Coroutines/Flow — a native Android client talking to the `api` service.

## Planned structure

A real version would map its package tree roughly like this, under
`app/src/main/java/com/gangline/app/`:

| Package | Contents |
|---|---|
| `App.kt` | `@HiltAndroidApp` Application class |
| `di/` | Hilt modules (Network, Repository) |
| `network/` | Retrofit services, interceptors, `Result` wrapper, Moshi models |
| `repository/` | Repositories mediating network + local cache |
| `ui/` | Compose screens, `MainActivity`, navigation |
| `ui/theme/` | Material3 theme, colors, typography tokens |
| `viewmodel/` | Screen `ViewModel`s exposing state as `StateFlow` |
| `utils/` | Extensions and helpers |

## Documents

- [`documents/architecture/01-overview.md`](documents/architecture/01-overview.md) — the MVVM shape and how a screen reaches the API
- [`documents/coding-conventions.md`](documents/coding-conventions.md) — structure, naming, error handling, testing, git
- [`documents/response-format.md`](documents/response-format.md) — how the `android` sub-agent reports finished work
