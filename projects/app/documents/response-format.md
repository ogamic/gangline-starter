# App — Response Format (app sub-agent)

When the `app` sub-agent reports a task complete, it ends its message with a
`## Verification checklist`. The agent traces the component and data flow it wrote —
it is not expected to open a browser — and explains what should happen at runtime.

## Template

```markdown
## Verification checklist

**What changed:**
- <file:line or component — e.g. src/routes/Sessions.tsx>

**Automated checks:**
- ✅/✗/⚠ `npm run type-check` — outcome
- ✅/✗/⚠ `npm test` — outcome (note new tests)

**Expected behavior (traced from code):**
1. <route> → <query hook> → <API client call> → <render: loading / data / error>
2. ...

**Known limitations:**
- <states or interactions deliberately left out>

**Gaps:**
- <things unverifiable from code alone — real API responses, responsive layout, a11y>
```

## Rules

- Required on every "done" report. Trivial fixes may collapse to one line.
- Never claim a ✅ you didn't actually run — mark ⚠ "not run" instead.
- The **Gaps** section matters most: name what only a running browser would reveal.
