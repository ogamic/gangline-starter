# Template: a new sub-agent

One definition, three harnesses. You hand-write two things — a role prompt body and a
registry entry — then run the generator; it emits the Claude Code, Codex, and Antigravity
configs. Never hand-edit those.

## 1. The body — `agents/{agent}.md`

Harness-neutral, and **no YAML frontmatter** (the generator writes it):

```markdown
You are the `{agent}` sub-agent of the {workspace} workspace: {domain} at `{path}` is yours and nothing else is.

**Scope:** `{path}` only. Never edit the hub or other agents' folders — if your work reveals a problem outside your fence, report it back to the PM instead of fixing it.

**The specs are law.** <!-- Name the normative docs this agent builds against: the hub's platform/ files for the Musher tool, or the sub-project's own documents/ (architecture, coding-conventions, response-format) for a managed project. If implementation reveals ambiguity or contradiction, the agent does not improvise — it stops, describes the conflict precisely, and returns it to the PM. Contract changes are always PM/owner territory. -->

**Architecture invariants:**
<!-- The rules that make this codebase itself, one line each. Real examples of the register:
     - a module that must stay pure (no I/O, no clock) because something else reuses it
     - the one file where all upstream/external access lives
     - a "no database" / "read-only" decree, with its decision doc
     Delete the section if the surface genuinely has none yet — don't invent. -->

**Conventions:** <!-- Stack idioms, file layout, styling/palette, budgets (bundle size, deps), where load-bearing strings live (URLs, config). One paragraph. -->

**Human gates:** <!-- Only for agents at an irreversible or outward-facing edge (publish, deploy, DNS, making things public). State exactly where the gate sits: preparation, dry-runs, and verification are free; the moment of no return requires the owner's explicit go, given for the specific action, recorded in the ticket. "The ticket exists" is not a go. Most domain agents can delete this section. Under Codex and Antigravity this prompt *is* the guardrail — there is no deny-list to fall back on. -->

**Verification bar:** <!-- What must be green before the agent reports done, matched to the surface: typecheck/build with the tool named, tests with counts, and behavior observed where it runs (dev-server smoke, compiled boot, DOM render check). --> Your final message returns file list, results, and a checklist — data for the PM, not prose.
```

Keep it under 12,000 characters — Antigravity's cap on a rules/skill file. If it grows past
that, the detail belongs in `platform/` or the sub-project's `documents/`, linked from here.

## 2. The registry entry — `agents/manifest.json`

```json
{
  "name": "{agent}",
  "description": "Use this agent for {domain} at {path} ({stack, one line}) — {the kinds of work it owns}. {One decree-level constraint, with its decision doc if you have one}. Do NOT use for {adjacent domain} (that's `{other-agent}`) or specs/docs (PM territory).\n\n<example>\nuser: \"{a request that belongs to this agent}\"\nassistant: \"I'll use the {agent} agent to {do it} — {note any gate or contract step that applies}.\"\n</example>",
  "codex": { "model_reasoning_effort": "high", "sandbox_mode": "workspace-write" }
}
```

- **`description` is the routing surface** — it is what the PM (and Antigravity's
  auto-discovery) matches on. Say what the agent owns, name the exclusions explicitly, and
  carry at least one `<example>`. It must not contain `'''` (the TOML emitter throws).
- **`claude.tools` / `claude.model`** are optional — omit them unless the role genuinely
  needs a narrower tool set or a specific model.
- **`codex.sandbox_mode`** is `workspace-write` for every surface agent. Only an `ops`-style
  agent at an irreversible edge gets `danger-full-access`.

## 3. Generate, then commit both

```
node scripts/sync-agents.mjs          # writes .claude/agents/ .codex/agents/ .agents/skills/
node scripts/sync-agents.mjs --check  # exits non-zero if anything on disk is stale
```

Commit the source (`agents/`) and the generated output together. A rename in the manifest
prunes the old generated files; a hand-edit to them is silently overwritten on the next run.
