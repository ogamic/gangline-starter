# API — Response Format (api sub-agent)

When the `api` sub-agent reports a task complete, it ends its message with a
`## Verification checklist`. The agent traces the code it wrote — it is not expected to
boot the server or hit live endpoints — and explains what should happen at runtime.

## Template

```markdown
## Verification checklist

**What changed:**
- <file:line or symbol — e.g. src/routes/users.routes.ts:20>

**Automated checks:**
- ✅/✗/⚠ `npm run type-check` — outcome
- ✅/✗/⚠ `npm test` — outcome (note new tests)

**Expected behavior (traced from code):**
1. <request> → <route> → <middleware> → <service> → <model/DB> → <response shape>
2. ...

**Known limitations:**
- <edge cases or scope deliberately left out>

**Gaps:**
- <runtime concerns unverifiable from code alone — indexes, concurrency, external calls>
```

## Rules

- Required on every "done" report. Trivial fixes may collapse to one line.
- Never claim a ✅ you didn't actually run — mark ⚠ "not run" instead.
- The **Gaps** section matters most: state what code-reading alone can't confirm.
