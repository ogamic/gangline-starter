# Release Runbook

The **source of truth the `ops` agent reads before any release.** It encodes *how* this
workspace ships — the surfaces, the gate, the standard flow, and how each surface is
verified and rolled back. Nothing outward-facing happens except through this document.

This file ships **generic** — a skeleton to make your own. Fill in the `<…>` placeholders
and mark anything you haven't verified with **`CONFIRM:`** so it's visibly provisional
(remove the marker once you've checked it on the real target). Keep it honest: an unverified
step written as fact is worse than one flagged as unknown.

> **Safety contract — the gate sits at the moment of no return.** Preparation, dry-runs,
> and preview/staging deploys are the `ops` agent's to do freely. The irreversible or
> outward-facing act — publish, production deploy, repo-public, DNS — requires Kevin's
> explicit "go" for *that specific action*, recorded in the ticket. "The ticket exists"
> is not a go; "something similar was approved before" is not a go. See §2.

---

## 1. Release surfaces

One row per thing this workspace can ship. Fill in the real surfaces; delete the examples.
"Gated?" is **yes** for anything irreversible or public-facing (all production deploys, any
publish, any one-way door). A staging/preview target is **auto** (the agent may do it
without a gate) *only if* a failure there is fully reversible and invisible to users.

| Surface | What "ship" means | Target | Gated? | Health check | Rollback |
|---|---|---|---|---|---|
| `<package>` | `<publish to registry>` | `<registry + name>` | yes | `<install from registry, run smoke cmd>` | `<see §6 — publish is near-irreversible>` |
| `<service>` (staging) | `<deploy>` | `<host/preview URL>` | auto | `<GET /health → 200>` | `<redeploy previous build>` |
| `<service>` (prod) | `<deploy>` | `<host/prod URL>` | yes | `<GET /health → 200 + smoke>` | `<promote previous build / redeploy prev SHA>` |
| `<repo public>` | `<flip visibility once>` | `<git host>` | yes | `<repo loads anon; clone works>` | **none — one-way door (§4)** |

- Record, next to each surface, **where its config lives** (the file the `ops` agent may edit —
  version/changelog/deploy config) and **what it must NOT touch** (feature code, secrets).
- If a surface has **no staging/preview**, say so explicitly here — then a deploy to it *is*
  a production change and is always gated, with no rehearsal possible (note it at the gate).

---

## 2. The gate

Mirrors the `ops` agent's core contract. The gate is a specific, recorded human "go":

- **What needs one:** every surface marked "yes" in §1 — production deploys, any publish
  (any tag), repo-public, pushing to a remote that's outward-facing, DNS/domain changes,
  store/marketplace submissions.
- **What does *not*:** pre-flight inspection, dry-runs (`<pack>` / `--dry-run` / build),
  staging & preview deploys, and all verification. Do these freely.
- **Form of a valid go:** Kevin says go for *this* action (this surface, this version/SHA),
  and it's written into the ticket being executed. Preparation may run ahead of the go;
  the point of no return may not.

**Pre-publish / pre-public checklist** (run *before* requesting the gate, report findings in
the gate request):
- [ ] No secrets or keys in the working tree **or git history** (`<scan cmd>`).
- [ ] Placeholder URLs / names / org handles swapped for real ones.
- [ ] LICENSE present and correct.
- [ ] Version bumped (semver) with a matching changelog entry.
- [ ] Rollback path written down (§6) *before* the action, not after.

---

## 3. Standard release flow

1. **Pre-flight** (read-only, no gate):
   - Inspect the current target state — what's live now, what version/SHA.
   - **Record the rollback anchor:** the exact previous version / build id / SHA to return to.
   - Confirm the change to ship is already merged to the tracked branch (you deploy *merged*
     code, not a working tree).
2. **Dry-run / staging** (no gate, if the surface has one):
   - Package surfaces: `<pack / publish --dry-run>` and inspect the artifact (files, size).
   - Service surfaces: deploy to staging/preview, run §5 verification, **stop if it fails.**
3. **GATE** (§2) → present: the surface, the exact version/SHA that will ship, the rollback
   command, and — if there's no staging for this surface — that no rehearsal was possible.
   **Wait for explicit "go."**
4. **Ship** (after "go"): perform the one action. One surface at a time.
5. **Verify** (§5) immediately. Any check fails → roll back (§6) at once, then report.
6. **Ledger:** append a `PASS` / `ROLLED BACK` entry to
   [deploy-ledger.md](deploy-ledger.md) — what shipped, where, how verified, how to roll back.

---

## 4. One-way doors

Some actions have **no rollback** — treat them with extra care and never batch them with
anything else:

- **Making a repo public / publishing a package for the first time** — the content is now
  public and may be cached, cloned, or indexed even if you later delete it. The pre-publish
  checklist (§2) is the *only* safety net; there is no undo. Ship these alone, verify, and
  log that it was a one-way action.
- **DNS / domain changes** — propagation is slow and cached; a mistake is visible and not
  instantly reversible. Record the prior records before changing them.

For one-way doors the "rollback" column in §1 is honestly **none** — say so, and lean harder
on pre-flight.

---

## 5. Verification (after every ship)

Prove the thing actually shipped and works — never report "shipped" from the fact that the
command exited 0.

- **Version changed:** the live target reports the new version / build id / SHA, not the old.
- **Health:** the surface's health check from §1 passes (endpoint 200, package installs and
  its smoke command runs, site serves real content — not just any response).
- **No regressions:** spot-check the one or two things most likely to break from *this* change.
- **Logs clean:** no fatal errors / restart loop (for services).

Any check fails → §6, then report with the evidence.

---

## 6. Rollback

The anchor is the previous version / build id / SHA recorded in §3.1. Per surface type:

- **Hosted service:** redeploy / promote the previous build (or deploy the previous SHA).
  Fast and clean — this is why you record the anchor before shipping.
- **Published package:** you usually **cannot** truly un-publish (registries block or
  time-limit it). Real remedy: **publish a patch** that reverts the change, and/or
  **deprecate** the bad version so installs move off it. Plan forward-fix, not undo.
- **One-way door (§4):** none. Prevention (the §2 checklist) is the only control.

After any rollback: re-run §5, then log it in the ledger with the reason.

---

## 7. Hard "never" list

- Never ship a gated surface (§1) without an explicit, recorded human "go."
- Never make a repo public / publish for the first time without the §2 checklist passing.
- Never batch a one-way door (§4) with other changes.
- Never skip a staging rehearsal that exists, to save time.
- Never report "shipped" without §5 verification passing.
- Never edit feature code from the `ops` agent — a release that needs a code change goes
  back to the PM for the owning agent.
