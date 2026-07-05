# Android — Coding Conventions (stub)

> Starter guidance, not an exhaustive standard. Tighten these once the app exists.

## Project structure

- Follow MVVM: `ui/` (Compose) → `viewmodel/` → `repository/` → `network/`.
- Screens never call Retrofit directly — they go through a viewModel and repository.
- One package per feature area; shared widgets live in a common `ui/components` package.

## Naming

- Classes `PascalCase`; composables `PascalCase` (`SessionScreen`); functions/vars `camelCase`.
- ViewModels suffixed `ViewModel`; repositories suffixed `Repository`.
- Network models are Moshi-annotated data classes; keep them close to the API shape.

## Error handling

- Repositories return a sealed `Result` (`Success` / `Error`) — don't throw across layers.
- Map errors to UI state the screen can render (message, retry), not raw exceptions.
- Attach auth and handle 401s in an OkHttp interceptor, not per-call.

## Testing

- Unit-test viewModels with a fake repository; assert on emitted `StateFlow` values.
- Test repositories against a mocked Retrofit service.
- Use Compose UI tests for critical screens; cover loading/error/empty states.

## Git

- Small, focused commits; imperative subjects (`add session screen viewModel`).
- Branch per ticket; reference the Musher ticket id.
- Run `./gradlew test` and a debug build before pushing.
