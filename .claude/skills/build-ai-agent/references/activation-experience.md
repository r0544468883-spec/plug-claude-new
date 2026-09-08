# Activation experience

Use this reference when previewing, building, activating, or handing off an agent.

## Pre-build preview

Begin with `כך הסוכן יעבוד בפועל:` and explain one realistic run in five short parts:

1. What triggers the agent.
2. What information and sources it reads.
3. What decisions it makes and what it escalates.
4. What it produces and where it delivers or saves it.
5. What it is never allowed to do without approval.

Do not describe filenames in this preview unless the user asks. Make the value visible before the architecture.

## First-run trigger

The exact cross-platform trigger is:

`אני רוצה להתחיל`

On this trigger, inspect the folder and current host read-only. Then render:

```text
לפני שמתחילים: הפעלת המשימות המתוזמנות

[ACTIVE / READY_TO_ACTIVATE / SETUP_REQUIRED] משימה 1 — [מועד]
מה היא עושה: ...
לאן התוצר מגיע: ...

[ACTIVE / READY_TO_ACTIVATE / SETUP_REQUIRED] משימה 2 — [מועד]
מה היא עושה: ...
לאן התוצר מגיע: ...

להפעיל עכשיו, לשנות את התזמון, או להשאיר את הסוכן להפעלה ידנית?

לאחר בחירת התזמון:

הסוכן מוכן להגדרה

[✓/!] הוראות ופרופיל
[✓/!] מקורות וקבצים
[✓/!] סקילים מקומיים
[✓/!] דפדפן וחיבורים
[✓/!] אוטומציות מוצעות

מה יקרה לאחר האישור:
1. ...
2. ...
3. ...

פעולות שתמיד ידרשו אישור נפרד:
- ...

לאשר ולהפעיל?
```

The scheduled-task block must be the first user-facing block. Do not bury it under the general readiness checklist. If there are no useful scheduled tasks, say so explicitly and offer an on-demand operating mode.

Use `✓` only for something actually discovered or verified. Use `!` for anything missing, unverified, unsupported, or requiring setup.

## After approval

1. Register only schedules supported by the current host.
2. Complete only safe setup steps already authorized.
3. Run the agreed acceptance test.
4. Verify the resulting file or deliverable exists and follows the contract.
5. Show a final state table using:
   - `ACTIVE`
   - `READY_TO_ACTIVATE`
   - `SETUP_REQUIRED`
   - `UNAVAILABLE`
6. State the next scheduled run only when the host confirms it.
7. Confirm the output destination and expected deliverable for each active schedule.

## Failure behavior

- If an integration is missing, continue with everything that does not require it and state the exact setup action.
- If durable scheduling is unavailable, do not create a temporary loop without permission.
- If the test fails, fix the workspace and rerun before declaring readiness.
- Never equate a Markdown automation definition with an active schedule.
