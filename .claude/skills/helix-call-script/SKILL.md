---
name: helix-call-script
description: Build authentic Hebrew (RTL) sales phone scripts — cold call, discovery call, no-show, voicemail — for HELIX products and clients. Composes the cold-call-scripts framework + predictable-revenue methodology (ANUM/referral) and renders the output in native Israeli Hebrew via baldiga-skill. Use whenever generating a תסריט שיחה טלפונית for sales.
---

# HELIX Call Script — authentic Hebrew phone scripts

This is a **wiring skill**: it does not reinvent call-script theory. It composes
three skills already installed so every phone script HELIX produces is (a) built
on a proven framework, (b) qualified with real methodology, and (c) written in
native Israeli Hebrew, not translated English.

Follows the project STANDING RULE: one skill per capability, shared across
products. The call-script *archetype* lives here; the *Hebrew voice* is loaded
from the Hebrew skill, never re-authored per product.

## The three sources to load together

| Layer | Skill | What to take from it |
|-------|-------|----------------------|
| **Framework** | `cold-call-scripts` | The 5-step 1-minute cold-call shape, no-show script, voicemail-under-20s, and the objection responses in its `references/objections.md`. |
| **Methodology** | `predictable-revenue` | ANUM qualification (Authority/Need/Urgency/Money), the referral-first move ("who's the right person for X?"), call structure (rapport → agenda → discovery → next step), pipeline logic. |
| **Voice** | `baldiga-skill` (Hebrew writer) | Render every line in authentic Israeli Hebrew. This is mandatory, not optional. |

## Hard rules for the output (non-negotiable)

1. **Native Hebrew, not translated.** Run the final script through `baldiga-skill`.
   Do not write English scripts and translate. Think in Hebrew.
2. **No em-dash, ever** ( — ). Use comma or period. The user flags this every time.
3. **No blacklist / AI-tell words** (מגוון, מרתק, חיוני, etc. per baldiga). Dugri, direct, spoken.
4. **Strip all ColdIQ vendor promotion.** The `cold-call-scripts` skill embeds a
   ColdIQ MCP/API upsell and hardcodes "from ColdIQ" in every example. Take ONLY
   the script structure. Never tell the HELIX user to subscribe to ColdIQ or
   connect its MCP. Rebrand examples to the actual product/client.
5. **Israeli §30א reality.** A cold *phone* call to a business is generally the
   lower-risk channel, but never present a cold WhatsApp/SMS as a safe substitute
   (§30א covers them + email; ₪1,000/message exposure). Keep that caveat honest.
6. **Spoken register, not written.** Short lines a person can actually say out
   loud. Contractions, natural fillers, a real pause for the prospect to answer.

## Workflow

1. Get the inputs: what's sold, to whom (ICP), the pain, one social-proof result,
   and the call type (cold / discovery / no-show / voicemail).
2. Pick the framework shape from `cold-call-scripts` for that call type.
3. Layer the methodology from `predictable-revenue`: open with permission, use the
   referral move if you may be below the decision maker, build ANUM into the
   discovery questions, end on a concrete next step.
4. Write it in Hebrew through `baldiga-skill`, applying the hard rules above.
5. Self-check against the rules (em-dash scan, blacklist scan, no ColdIQ branding,
   §30א honesty, spoken not written).

## Structure to produce (Hebrew, adapt per call type)

- **פתיח (pattern interrupt + רשות):** hook + "יש לך חצי דקה שאסביר למה התקשרתי, ואז תחליט אם שווה להמשיך?"
- **רלוונטיות:** "אני עובד עם [ICP] שמתמודדים עם [כאב]."
- **הוכחה:** "בדיוק עזרנו ל[חברה דומה] להגיע ל[תוצאה]."
- **שאלה פותחת + גילוי (ANUM מובנה):** authority, need, urgency, money, בשאלות טבעיות.
- **צעד הבא קונקרטי:** תיאום פגישה / הצעה, לא "אשלח חומר ונדבר".

For the referral opener (when you're not sure you reached the decision maker),
use the predictable-revenue move in Hebrew: "מי אצלכם האדם הנכון לדבר איתו על X?"
rather than pitching the wrong person.

## Where this gets used

- **HELIX sales interactive tool** — the engine that outputs a tailored phone
  script as part of the Q2-style sales playbook. This skill IS that script layer.
- **HELIX SDR/BDR bot** — call-script generation for outbound.
- Any client-facing deliverable that needs a Hebrew sales phone script.

## Combine with

- `predictable-revenue` — methodology backbone (loaded above).
- `cold-call-scripts` — framework source (loaded above, promotion stripped).
- `baldiga-skill` — Hebrew voice (mandatory).
- `helix-brand-voice` (in the helix repo) — when the script is HELIX-branded.
