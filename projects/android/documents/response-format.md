# Android — Response Format (android sub-agent)

When the `android` sub-agent reports a task complete, it ends its message with a
`## Verification checklist`. The agent traces the MVVM path it wrote — it is not
expected to run the app on a device or emulator — and explains what should happen at
runtime.

## Template

```markdown
## Verification checklist

**What changed:**
- <file or symbol — e.g. viewmodel/SessionViewModel.kt>

**Automated checks:**
- ✅/✗/⚠ `./gradlew assembleDebug` — outcome
- ✅/✗/⚠ `./gradlew test` — outcome (note new tests)

**Expected behavior (traced from code):**
1. <screen> → <viewModel> → <repository> → <Retrofit service> → <API>
2. <state emitted> → <screen recomposes> → <what the user sees>

**Known limitations:**
- <states, configs, or flavors deliberately left out>

**Gaps:**
- <things unverifiable from code alone — real device behavior, threading, lifecycle>
```

## Rules

- Required on every "done" report. Trivial fixes may collapse to one line.
- Never claim a ✅ you didn't actually run — mark ⚠ "not run" instead.
- The **Gaps** section matters most: name what only a running device would reveal.
