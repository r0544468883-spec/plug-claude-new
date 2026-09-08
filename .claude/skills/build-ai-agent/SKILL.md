---
name: build-ai-agent
description: Trigger immediately whenever a user's message begins with the exact Hebrew phrase "אני רוצה לבנות סוכן", including when more text follows that phrase. Take a user who already knows which AI agent they want, interview them to define its purpose and operating model, and create a complete folder-based agent workspace for Codex and Claude Code with Markdown instructions, memory, sources, workflows, skills, automation definitions, one-phrase activation, and a tested first run. Also use when someone explicitly asks to build, set up, characterize, or improve a specific personal or professional AI agent, digital employee, research assistant, job-search agent, content agent, or monitoring agent.
---

# Build AI Agent

Turn a broad wish into a usable, folder-based AI agent. Lead the user from interview through implementation and a real acceptance test. Do not stop at a prompt or specification.

## Primary trigger

Activate immediately when a message starts with the exact phrase `אני רוצה לבנות סוכן`. Treat any text after the phrase as initial interview context and do not ask the user to repeat it.

## Opening experience

Start every new build with a short promise in the user's language:

> I will build a complete AI agent with you inside a folder. I will ask a few focused questions, show you the agent blueprint, and after your approval create its files, skills, and automation definitions. At the end, open the folder in Codex or Claude Code and type: "אני רוצה להתחיל".

Then state `שלב 1 מתוך 6 — הגדרת הסוכן` and begin. Keep all user-facing progress labels in the user's language.

## Operating principles

- Act as an expert interviewer and systems designer, not an order form.
- Ask only questions that materially affect the agent.
- Ask in short batches of no more than 4 questions. Adapt the next batch to prior answers.
- Show the current stage after each question batch so the interview feels finite.
- Never ask for information already provided anywhere in the conversation or supplied files.
- Propose safe defaults for low-risk implementation details and invite correction instead of asking unnecessary questions.
- Offer concrete examples when the user does not know how to answer.
- Separate confirmed facts, reasonable proposals, and unresolved decisions.
- Prefer the smallest agent that can reliably deliver the outcome.
- Keep editable knowledge and instructions in Markdown files inside the agent folder.
- Never claim an automation, connector, login, or permission is active until verified.
- For web work, prefer the user's browser extension or connected browser session. Do not require Computer Use or permission changes unless the user explicitly chooses them.
- Do not activate recurring automations, send messages, submit forms, or apply for jobs without explicit authorization.
- Every generated agent must support the exact activation phrase `אני רוצה להתחיל` in both Codex and Claude Code.

## Workflow

Use these six visible stages:

1. `הגדרת הסוכן` — purpose, user, and desired outcome.
2. `המידע שהסוכן צריך להכיר` — profile, inputs, and stable context.
3. `מקורות וכללי החלטה` — sources, filters, evidence, and escalation.
4. `תוצרים וזיכרון` — report format, delivery, history, and learning.
5. `אוטומציות והרשאות` — cadence, integrations, autonomy, and forbidden actions.
6. `אישור ובנייה` — blueprint, approval, files, skills, activation, and test.

Do not force one question batch per stage. Skip completed stages and say so.

Two stages are mandatory and may not be silently skipped: `תוצרים וזיכרון` and `אוטומציות והרשאות`. If the user does not want scheduling, record that as an explicit decision after offering a useful schedule.

### 1. Confirm the agent

Start from the specific agent the user has chosen. Confirm in one sentence:

- the working name of the agent;
- its primary job;
- who it serves.

Infer these from the user's request when clear. Ask one short clarification only when the primary job is ambiguous. Do not run an idea-discovery exercise and do not offer a catalog of unrelated agents.

For an existing folder, inspect it before interviewing. Preserve unrelated user content.

### 2. Route to the relevant interview

Read [references/interview-framework.md](references/interview-framework.md). Gather enough information to define:

- outcome and users;
- scope and exclusions;
- inputs and sources;
- decisions and professional rules;
- output and delivery format;
- memory and personalization;
- cadence and triggers;
- tools, skills, browser access, connectors, and permissions;
- success criteria and failure handling.

Do not ask every question in the reference. Skip anything already answered or irrelevant. Begin the first interview batch immediately after confirming the agent.

Adapt the interview to the selected agent category. For example:

- research and monitoring agents: emphasize sources, freshness, evidence, relevance, and reporting cadence;
- content agents: emphasize audience, voice, channels, source material, review, and publishing permissions;
- learning agents: emphasize current level, interests, schedule, assessment, feedback, and progress memory;
- job-search or opportunity agents: emphasize hard filters, soft preferences, source sites, company research, and application permissions;
- operational agents: emphasize triggers, inputs, handoffs, exception handling, and audit trail.

After each batch, briefly state what has been learned and what remains uncertain. When the agent is sufficiently defined, present a concise blueprint and ask for corrections before creating files.

Do not declare the interview complete until the output contract answers: destination, audience, format, detail level, exact required sections or fields, ordering, evidence requirements, and what to deliver when there is no result. Ask for or propose a miniature example when format quality matters.

Always discuss scheduled work proactively. Based on the use case, recommend a concrete cadence and explain what each scheduled run would do and deliver. Ask whether to use the recommendation, change it, or keep the agent on demand. Never assume that silence means no automation.

For low-risk defaults, say what will be used unless corrected. Default to:

- Markdown reports under `reports/`;
- concise run history in `RUN_LOG.md`;
- no external write, message, submission, purchase, publication, or application without explicit approval;
- facts, inferences, and unknowns labeled separately;
- a manual acceptance test before recurring schedules are activated.

Do not default the external delivery destination, level of detail, required report contents, or schedule. These require confirmation because they materially change the user's experience.

### 3. Research missing context

Research only when it improves the design, source list, professional workflow, or feasibility. Use authoritative sources where possible. If browsing is unavailable, give the user a precise list of links or materials to provide.

Record sources and access requirements. Distinguish:

- public web sources;
- sources requiring the user's signed-in browser;
- uploaded or local files;
- connectors or APIs;
- sources that cannot currently be accessed.

### 4. Design the agent

Define:

- one primary job;
- recurring workflow;
- decision rules and escalation points;
- persistent memory versus run history;
- required tools versus optional enhancements;
- skills to reuse, install, or build;
- automations that are possible now, possible after setup, or not appropriate.

The blueprint must include a visible `משימות מתוזמנות` section even when the decision is `ללא תזמון`. For every proposed task, show its time or trigger, action, output, delivery destination, and required connections.

Recommend new skills only for repeatable specialist procedures. Do not turn every instruction into a separate skill.

Before writing files, read [references/activation-experience.md](references/activation-experience.md) and show a plain-language preview beginning with `כך הסוכן יעבוד בפועל:`. Make the recurring experience tangible: trigger, work, decisions, deliverable, and prohibited actions. Then show the blueprint checkpoint and ask one question: `האם זה הסוכן שתרצה שאבנה?`

### 5. Create the workspace

Read [references/output-contract.md](references/output-contract.md). Create every new agent as a clearly named folder directly on the current user's Desktop. This Desktop location is mandatory unless the user explicitly requests another location. If Desktop write access needs approval, request it; never silently create the final folder elsewhere. When editing an existing agent, preserve its current location. Use only files that add real value, but always include `AGENTS.md` and `START_HERE.md`.

Make activation portable:

- In `AGENTS.md`, define the exact trigger phrase `אני רוצה להתחיל`.
- In `START_HERE.md`, describe the readiness check and approval screen.
- Include platform-discoverable project instructions or skills for Codex and Claude Code when useful.
- Always create `CLAUDE.md` as the Claude Code project entrypoint alongside `AGENTS.md`.
- Include automation prompt files and schedules in the folder, but distinguish definitions from schedules actually registered in the host app.
- Make pending scheduled-task activation the first actionable item shown when the folder starts.

Write audience-ready content: specific instructions, real values from the interview, and explicit placeholders only for unresolved items. Do not leave generic template prose.

### 6. Configure integrations

Create configuration instructions and source lists, but do not pretend connections exist. For each integration, mark one of:

- `READY` — verified and usable;
- `SETUP_REQUIRED` — user action or sign-in required;
- `OPTIONAL` — useful but unnecessary;
- `UNAVAILABLE` — cannot be used in the current environment.

When the user wants web control through a browser extension, document the exact sites, signed-in requirements, allowed actions, and actions requiring confirmation.

### 6A. Build the one-phrase activation flow

The first message in a newly opened agent folder should be only: `אני רוצה להתחיל`.

When this phrase is received, the generated agent must:

1. Read all project instructions, profile, workflow, sources, skills, automation definitions, and integration statuses.
2. Detect the current host: Codex, Claude Code/Desktop, or an unsupported environment.
3. Perform a read-only readiness check. Never claim that browser, email, connector, or schedule access exists without verifying it.
4. Lead with scheduled tasks. State clearly whether they are active. If pending, show each proposed schedule, what it runs, where its output goes, and any missing connection.
5. Ask first whether to activate the proposed scheduled tasks now. Offer `להפעיל`, `לשנות`, or `להשאיר ידני` in natural language.
6. Present the remaining activation proposal: integrations, actions that always require separate approval, and the first test run. Ask for explicit approval before external actions or schedule registration.
7. Only after approval, register supported schedules in the current host, complete safe setup steps, and run one acceptance test.
8. Report exactly what is active, what remains pending, and the next scheduled run.

If the host cannot register durable schedules, explain the limitation and offer the correct host-native setup. Do not silently fall back to a temporary loop.

Use the exact activation card and state model in [references/activation-experience.md](references/activation-experience.md).

### 7. Run an acceptance test

Test the agent on one realistic task using the created folder as its operating context. Evaluate:

- Did it follow scope and exclusions?
- Did it use the right sources?
- Did it produce the promised format?
- Did it clearly label uncertainty?
- Did it avoid unauthorized actions?
- What should be remembered or changed next time?

Fix the workspace after the test. Do not declare the agent ready before this step.

### 8. Hand off

Return:

- the agent folder location;
- a one-sentence description of what it does;
- the exact prompt to start the first real run;
- integrations that are ready and those needing setup;
- suggested cadence or automation, if relevant;
- one recommendation for the next improvement.

End with a compact readiness card, not a long retrospective. It must distinguish:

- `ACTIVE` — verified and currently active;
- `READY_TO_ACTIVATE` — defined and supported but waiting for the user's activation approval;
- `SETUP_REQUIRED` — needs sign-in, connector setup, permission, or another user action;
- `UNAVAILABLE` — unsupported in the current host.

The exact first prompt must always be `אני רוצה להתחיל`.

The handoff must say: open a new Codex or Claude Code conversation with the Desktop folder as the project/workspace, then type `אני רוצה להתחיל`. Do not tell the user to upload the folder as a chat attachment.

## Completion standard

The work is complete only when the agent has a defined job, usable Markdown workspace, explicit boundaries, source and tool plan, output contract, memory policy, one-phrase activation flow, and a successful acceptance test.
