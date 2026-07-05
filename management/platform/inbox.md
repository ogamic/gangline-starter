# Spec: Intake

How intent becomes tracked work. The failure mode this exists to kill: an idea arriving in chat, surviving only in chat history, and dying there.

## The path

1. **Intent** — the owner (or a teammate) brings a request to the PM, or files it directly in the web app.
2. **PM scopes it** — discusses, searches the board for a related ticket (`musher tickets ls`), and either extends that ticket or drafts a new one.
3. **Disposition** — the autonomy rubric (see [../playbook.md](../playbook.md)) decides:
   - rubric passes → the PM persists the ticket and starts work, citing the rubric line in the body;
   - rubric fails → the PM persists it in the **`draft`** lane (To Do) for the owner to approve.
4. **It's on the board** — capture is done; the ticket carries its own context from there.

## The draft lane is the inbox

There is no `inbox/` folder and no auto-ingest cron. Unapproved intake lives as `draft` (To Do) tickets in Musher — visible to everyone in the web app, searchable by the PM, and impossible to lose in chat scrollback. A non-technical teammate captures an idea by filing a draft in the web app; the PM triages it into scoped work.

## Division of labor

- **The board (deterministic):** stores the ticket, enforces state, keeps the audit trail.
- **The PM (judgment):** classification, dedup, scoping, drafting. Turning a sentence into a scoped work item is exactly the judgment the plumbing must not fake — the API never invents a ticket from raw text.
