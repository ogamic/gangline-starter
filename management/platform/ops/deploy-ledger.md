# Deploy Ledger

Append-only record of every release. Newest at top. The `ops` agent writes one entry per
ship (and per rollback). Answers "what's live right now?" and gives an audit trail.

**Entry format:**

```
## YYYY-MM-DD HH:MM — <surface> — <PASS | ROLLED BACK>
- **What:** <version/PR/change shipped, one line>
- **From → To:** <prev version/build/SHA> → <new version/build/SHA>
- **Staging verified:** <yes/no + what was checked, or N/A if no staging for this surface>
- **Approved by:** <who gave the recorded "go", and where (ticket)>
- **Verification:** <health passed, version changed, no regressions, logs clean — the evidence>
- **Rollback (if any):** <reason + exact command/steps run>
- **Notes:** <one-way door? surprises? blast radius beyond the intended change?>
```

---

<!-- New entries go directly below this line, newest first. -->
