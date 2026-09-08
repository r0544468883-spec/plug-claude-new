---
name: helix-project-management
description: >
  Build issue tracking and project boards inside HELIX — issues, states, a
  kanban board with drag-and-drop, cycles/sprints, and sub-tasks. Use whenever
  the user works on a task tracker, kanban board, sprint/cycle planning, issue
  states/workflow, backlog, drag-to-reorder cards, or "ניהול משימות", "לוח
  קנבן", "ספרינט", "מעקב באגים" — without naming a library. Clean-room
  replacement for plane (AGPL); compose from permissive parts, never copy plane
  code. Good for an internal ops board or a STAGE project feature.
metadata:
  type: reference
license: MIT (this skill) — composes @dnd-kit (MIT) + Supabase + TanStack Query (MIT)
---

# HELIX project-management — issues, boards, cycles

## Clean-room note
This is a **clean-room** capability skill. It describes what an issue tracker
must do and builds it from **permissive** parts. Do NOT read or copy from plane
(AGPL-3.0). Everything here is MIT building blocks plus original code.

## The capability (what plane does, rebuilt clean)
1. **Issues** — an `issues` table: title, description, `state_id`, `assignee_id`,
   priority, `cycle_id`, `parent_id` (sub-tasks), `sort_order`, labels JSONB.
2. **States/workflow** — a per-project `states` table (name, group:
   `backlog/unstarted/started/completed/cancelled`, color, order). Issues move
   between states; "completed" group drives progress %.
3. **Board (kanban)** — columns = states, cards = issues. Drag-and-drop with
   **@dnd-kit** (MIT). On drop, update `state_id` + `sort_order`. Use a
   **fractional/rank sort key** (LexoRank-style string, or a numeric gap
   strategy) so reordering one card is a single-row update — never renumber the
   whole column.
4. **Cycles/sprints** — a `cycles` table (name, start, end); issues reference a
   cycle. Burndown = count of completed vs total over the date range.
5. **Sub-tasks** — `parent_id` self-reference; parent shows child rollup.
6. **Views** — board, list, and a simple filter (assignee/label/priority/cycle).
   Persist the user's last view per project.

## Practical rules baked in
- **Rank keys, not integers** — reordering must not rewrite every row. Store a
  string/rational rank; rebalance lazily only when gaps run out.
- **Optimistic UI** — with **TanStack Query** (MIT): move the card immediately,
  reconcile on the server response, roll back on error. A board that lags on
  every drag feels broken.
- **Realtime** — subscribe to the issues table (Supabase Realtime) so a teammate's
  move appears live; dedupe against your own optimistic update.
- **Activity log** — append-only `issue_activity` (who changed what, when) for
  the issue timeline.

## HELIX rules baked in
- **RLS multi-tenant** — projects/issues scoped by `tenant_id` + membership;
  policies `TO authenticated`, never `USING(true)` for writes.
- **Hebrew/RTL** — board columns and card text right-aligned; drag math is
  direction-agnostic but check column order in RTL.
- **AI-written issue bodies** — sanitize through [[helix-clean-text]] before save.

## Product mapping
- **Internal ops** — a HELIX team board without paying for Jira/Linear.
- **STAGE** — a lightweight project/roadmap surface for startups.
- **CHIEF/CRM** — turn a deal's action items into tracked issues.

## Guardrails
- Fractional rank keys — reorder is one row, never a column renumber.
- Optimistic + realtime, with rollback on failure.
- Append-only activity log for the timeline.
- Multi-tenant RLS, never `USING(true)` for writes.
- Never copy plane (AGPL) source — this is composed clean-room.
