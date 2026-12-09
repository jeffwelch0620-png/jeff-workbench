Last updated 2026-12-08 by Grok Bot

## Goal

An agent-first staff app for Jeff's restaurant group (Bert's BRT, Rudd's RUD, Papa Leone's PAP, commissary).

## Decided

- Harvest Companion/Scheduling workflows into a Supabase Postgres core with `core` and `ops` schemas instead of porting the Cloudflare D1 app.
- Ship the staff tier first (checklists, tasks, schedule, recipe and SOP reference) through chat plus cards.
- The agent works through typed actions, never raw SQL.
- The Brain is the owner memory and approval system.
- Login is Supabase Auth with a code by text or email, invite-only accounts, a shared station tablet with name plus PIN, and stronger sign-in for managers.
- A station is context for one agent, with permissions coming from the person.

## Open questions

- Rudd's newer Companion code still to compare.
- Whether the Brain's git export is running.
- Whether Inventory's people and stores tables are the company-wide list.
- SMS reach for staff.

## Next step

Lock the core tables after the newer Companion code arrives.

## Links

- https://github.com/jeffwelch0620-png/Companion-and-Scheduling-App
- [Bert's Back Window close, worked example](employee-app/berts-back-window-close.md)
