# Worked example: Bert's Back Window close, in the agentic system

Source: Companion repo `main` @ 7e2d75f. Duty list from `confirmedDutyCatalog` entry `back-window-berts` in `app/shared/starter-tasks.ts`. Items 3 and 4 (cooler temp, dressing-cup count) and the 33-41F range are ADDED EXAMPLES, not repo content.

## 1) How it works today in Companion
- `standard` record = approved checklist: title, zone, position, `criteria[]` (strings), `verification` = manager | senior-then-manager. Approved via `standard.save` / `standard.approve` in `app/shared/domain.ts`.
- `close` record = assignment for one published shift; `answers` = array of confirmed criteria indexes.
- `close.assign`: manager with `tasks.manage`; shift active; standard approved and linked to the shift's station; closer has clearance, not Dishwasher; due within shift; one close per shift+zone; independent manager with `close.confirm` and `location.manage` or active leadership; third verifier if senior-then-manager.
- Phases: open -> (correction) -> verification (if verifier) -> manager-confirmation -> closed (or cancelled), via `close.transition`:

| Step | Who | From | To |
|---|---|---|---|
| ready | performer | open/correction | verification or manager-confirmation |
| verify | verifier, not performer | verification | manager-confirmation |
| confirm | manager, not performer | manager-confirmation | closed |
| fix | verifier or manager | any open phase | correction |

- `managerAttention` (close-attention.ts) requires `close.acknowledge` before confirm. `shift.release` waits for all closes closed. Chat can explain but not act.

## 2) Postgres setup
```sql
CREATE TABLE ops.task_templates (
  id uuid PRIMARY KEY, store_id text NOT NULL, type text NOT NULL, title text NOT NULL,
  area text NOT NULL, station_id uuid, position text NOT NULL, version int NOT NULL,
  status text NOT NULL, verification text NOT NULL, source_key text, source_note text);

CREATE TABLE ops.template_items (
  id uuid PRIMARY KEY, template_id uuid NOT NULL REFERENCES ops.task_templates(id),
  sort int NOT NULL, label text NOT NULL,
  expected_return text NOT NULL,   -- checkbox | temp | count | photo | note
  required boolean NOT NULL, constraints jsonb, origin text NOT NULL);

CREATE TABLE ops.assignments (
  id uuid PRIMARY KEY, store_id text NOT NULL, template_id uuid NOT NULL,
  template_version int NOT NULL, shift_id uuid NOT NULL, assignee_id uuid NOT NULL,
  manager_id uuid NOT NULL, verifier_id uuid, due timestamptz NOT NULL,
  phase text NOT NULL, attention jsonb, revision int NOT NULL,
  UNIQUE (shift_id, template_id));

CREATE TABLE ops.completions (
  id uuid PRIMARY KEY, assignment_id uuid NOT NULL REFERENCES ops.assignments(id),
  actor_id uuid NOT NULL, step text, status text NOT NULL, note text,
  revision int NOT NULL, recorded_at timestamptz NOT NULL);

CREATE TABLE ops.completion_values (
  id uuid PRIMARY KEY, completion_id uuid NOT NULL REFERENCES ops.completions(id),
  template_item_id uuid NOT NULL, value_checkbox boolean, value_numeric numeric,
  value_text text, recorded_at timestamptz NOT NULL);
```
Seed:
```sql
INSERT INTO ops.task_templates (id, store_id, type, title, area, position, version, status, verification, source_key, source_note)
VALUES ('t_bw_close','BRT','checklist','Back Window close','FOH','Back Window',1,'approved','manager','back-window-berts','From confirmedDutyCatalog 2026-10-07; approve before assigning.');

INSERT INTO ops.template_items (id, template_id, sort, label, expected_return, required, constraints, origin) VALUES
 ('i_pizza_box','t_bw_close',1,'Turn off the pizza box; organize and clean the table, shelves and cooler.','checkbox',true,null,'catalog'),
 ('i_sweep','t_bw_close',2,'Sweep underneath the table and steps, clean the window inside and out, and clean the employee restroom.','checkbox',true,null,'catalog'),
 ('i_cooler_temp','t_bw_close',3,'Back Window cooler temperature (EXAMPLE item).','temp',true,'{"unit":"F","min":33,"max":41}','example-added'),
 ('i_cups','t_bw_close',4,'Remaining dressing-cup count for next open (EXAMPLE item).','count',true,'{"unit":"each","min":0}','example-added');
```

## 3) Agent actions (server-side checks; agent never writes SQL)
- `get_my_tasks()` - membership/store/role; this shift's assignments and alerts; approved templates only.
- `start_checklist(assignment_id, expected_revision)` - caller is performer; phase open/correction; shift published, not released; template still approved at version; optimistic revision.
- `complete_item(assignment_id, item_id, expected_revision, checkbox)` - same checks; item belongs to the approved version.
- `log_temp(assignment_id, item_id, expected_revision, value, unit)` - type temp, unit matches; always stored; out of range sets `attention`, audits, queues a manager alert (NEW); doesn't block submit. `log_count` is the same pattern.
- `submit_for_verification(assignment_id, expected_revision, note)` - ports `ready`; all required items valued; next phase verification or manager-confirmation; notify; receipt + audit.
- `verify_close(assignment_id, expected_revision, step, note)` - step verify | confirm | fix | acknowledge, porting the rules above; confirm blocked until attention acknowledged.
Failed checks return typed errors and write nothing.

## 4) Sample chat
Maya (Back Window, Bert's) signs in. Feed: "Back Window close, due end of shift, 4 items."
- Maya: What's on my close tonight? -> card with 4 items.
- Taps items 1 and 2 -> checked.
- Maya: Cooler is at 48. -> "Recorded 48F. That's above 33-41F. Jordan has been alerted. You can finish and submit; he has to acknowledge before confirming."
- Maya: 16 dressing cups left. Submit the close. -> "Submitted. Waiting on Jordan."
Jordan signs in. Alert: "Back Window close submitted, cooler 48F out of range."
- Jordan: Show me Maya's close. -> card, 48F highlighted.
- Jordan: Acknowledged, I'll have the cooler checked. Confirm the close. -> acknowledge + confirm -> closed.

## 5) What changed
- Kept: approved-only standards, shift-tied assignments, independent manager/verifier, same phases and who can act, clearance rules, revision/receipt/audit, acknowledge-before-confirm, release waits on closes.
- Changed: no screens; chat + cards; typed actions replace `applyCommand` writing JSON into `records.data`; real tables.
- New: typed item returns (temp/count/photo) and `completion_values`; automatic manager alert on out-of-range temps; catalog text must be approved and published before it's live.
