---
name: helix-email-campaigns
description: >
  Send bulk email campaigns and newsletters from HELIX — manage subscriber
  lists, build a template, send to a segment with your own sending domain, and
  handle unsubscribes/bounces cleanly. Use whenever the user works on email
  marketing, newsletters, "send a campaign", subscriber lists, drip/broadcast
  email, double opt-in, unsubscribe handling, bounce/complaint processing, or
  "רשימת תפוצה", "דיוור", "ניוזלטר", "קמפיין מייל" — without naming a library.
  Clean-room replacement for listmonk (AGPL); compose from permissive parts,
  never copy listmonk code. Primary home: HELIX OPS.
metadata:
  type: reference
license: MIT (this skill) — composes MJML (MIT) + nodemailer (MIT) or AWS SES SDK (Apache-2.0) + Supabase
---

# HELIX email-campaigns — lists, templates, sending, deliverability

## Clean-room note
This is a **clean-room** capability skill. It describes what a bulk-email tool
must do and how to build it from **permissive** building blocks. Do NOT read or
copy from listmonk (AGPL-3.0). Everything here is composed from MIT/Apache parts
and original code, so the result is yours with no copyleft obligation.

## The capability (what listmonk does, rebuilt clean)
1. **Subscribers + lists** — a `subscribers` table (email, name, attribs JSONB,
   status) and `lists` + `list_subscribers` join. Status: `enabled` /
   `unconfirmed` / `unsubscribed` / `bounced`. Email is unique, lowercased.
2. **Double opt-in** — on signup insert `unconfirmed` + send a confirm link with
   a signed token; flip to `enabled` only after click. Never mass-send to
   `unconfirmed`. This is what keeps you off blocklists.
3. **Templates** — author with **MJML** (MIT) → responsive HTML. Merge fields
   via `{{ name }}` style tokens resolved from `attribs`. Always include a
   plain-text alternative (multipart) — HTML-only tanks deliverability.
4. **Campaigns** — a `campaigns` row (subject, template, target list/segment,
   status, schedule). Sending walks the target in batches, records per-recipient
   `sent/failed`, and is **idempotent** (a `campaign_recipients` row per address
   so a retry never double-sends).
5. **Sending** — BYO sender: **AWS SES** (Apache SDK) or SMTP via **nodemailer**
   (MIT). Respect the provider rate limit; send in throttled batches from a
   queue/worker, not in a request handler.
6. **Unsubscribe** — every email carries a one-click unsubscribe link (signed
   token) AND `List-Unsubscribe` + `List-Unsubscribe-Post` headers. Clicking
   flips status to `unsubscribed` and is honored on ALL future sends. This is
   legally required and non-negotiable.
7. **Bounces + complaints** — wire the provider webhook (SES SNS / SMTP return
   path). Hard bounce or spam complaint → set status `bounced`/`unsubscribed`,
   stop sending. Keep a `suppression_list` that every send checks first.

## Deliverability rules baked in (the part that actually matters)
- **SPF + DKIM + DMARC** on the sending domain, or you land in spam. Verify the
  domain in SES/provider before the first send.
- **Warm up** a new domain — ramp volume gradually; don't blast 50k on day one.
- **Suppression-first** — every send checks the suppression list BEFORE queuing.
- **No purchased lists** — opt-in only; one spam-trap hit poisons the domain.
- **One unsubscribe = forever** — honored across all lists unless the user
  re-subscribes explicitly.

## HELIX rules baked in
- **RLS multi-tenant** — subscribers/lists/campaigns scoped by `tenant_id`;
  policies `TO authenticated USING (tenant_id = auth tenant)`, never `USING(true)`.
- **Sending runs server-side** — worker/edge with the provider key as a secret;
  never expose SES/SMTP creds to the client.
- **Hebrew/RTL** — MJML body `dir="rtl"`, right-aligned; subject lines render
  RTL in most clients. Sanitize any AI-written body through [[helix-clean-text]]
  before send (strip invisible/watermark chars).
- **Reuse** — merge-field resolution and template storage-keys follow the
  sanitizer from [[helix-docx]].

## Product mapping
- **HELIX OPS** — primary: broadcasts, nurture, engagement emails.
- **CRM / CHIEF** — send a sequence from a deal or segment.
- **STAGE** — waitlist / community announcements.

## Guardrails
- Double opt-in in; suppression-first out. No exceptions.
- One-click unsubscribe + `List-Unsubscribe` header on every message.
- SPF/DKIM/DMARC verified before first send; throttle to the provider limit.
- Idempotent per-recipient rows — a retry never double-sends.
- Never copy listmonk (AGPL) source — this is composed clean-room.
