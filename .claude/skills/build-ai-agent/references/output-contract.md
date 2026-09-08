# Agent workspace output contract

## Required location

Create the final agent folder directly on the current user's Desktop, using a short descriptive folder name. Do not treat a workspace copy, temporary folder, download, or archive as the final deliverable. If Desktop access requires permission, request it. Use another location only when the user explicitly asks.

Create only useful files. `AGENTS.md` and `START_HERE.md` are mandatory; the other files are conditional.

## Recommended structure

```text
agent-name/
├── AGENTS.md
├── CLAUDE.md
├── START_HERE.md
├── AUTOMATIONS.md
├── USER_PROFILE.md
├── GOALS.md
├── WORKFLOW.md
├── SOURCES.md
├── OUTPUT_FORMAT.md
├── MEMORY.md
├── INTEGRATIONS.md
├── RUN_LOG.md
└── skills/
```

## File responsibilities

### AGENTS.md

The operating constitution. Include identity, primary job, user, scope, exclusions, operating principles, permission boundaries, source precedence, workflow summary, output promise, uncertainty rules, and completion criteria. Link to the other files.

It must define `אני רוצה להתחיל` as the exact first-run trigger. On that trigger, require a read-only readiness check, a concise activation proposal, the question `לאשר ולהפעיל?`, and no activation before explicit approval.

The first-run instructions must surface pending scheduled tasks before any other setup topic and ask the user whether to activate, change, or keep them manual.

### CLAUDE.md

Create a Claude Code project entrypoint with the same identity, boundaries, and activation behavior as `AGENTS.md`. It may point to the shared Markdown files to prevent duplication, but it must be sufficient for a newly opened Claude Code session to discover the agent and respond correctly to `אני רוצה להתחיל`.

### START_HERE.md

Give one instruction first: open the folder in Codex or Claude Code and type `אני רוצה להתחיל`. Document what the agent will inspect, what it will propose, what needs approval, and how the user verifies that schedules and integrations are truly active.

### AUTOMATIONS.md

Define every proposed schedule, timezone, prompt file, required integrations, expected output, failure behavior, and permission boundaries. State clearly that definitions in the folder are not active until registered and verified in the host application.

### Activation state

Store setup state in `INTEGRATIONS.md` or another useful existing file. Use only: `ACTIVE`, `READY_TO_ACTIVATE`, `SETUP_REQUIRED`, and `UNAVAILABLE`. Never infer `ACTIVE` from the existence of a configuration file.

### USER_PROFILE.md

Stable user context, preferences, constraints, expertise, tone, and sensitive information policy. Include a `Last confirmed` field for facts that may change.

### GOALS.md

Primary outcome, priorities, success metrics, non-goals, and current focus.

### WORKFLOW.md

Numbered repeatable procedure with inputs, decision points, escalation conditions, quality checks, and definition of done.

### SOURCES.md

Source name, URL or location, purpose, trust level, access method, freshness expectation, and fallback. Never include credentials.

### OUTPUT_FORMAT.md

Exact deliverable structure, ordering, required evidence, length, language, and examples when helpful.

It must also specify the audience, primary and secondary delivery destinations, detail level, mandatory sections or fields, required links or citations, attachments when applicable, what must never be omitted, and the empty-result output. Do not create a generic output template when these decisions have not been confirmed.

### MEMORY.md

What to remember, what not to store, how to record feedback, how to resolve conflicts, and when to reconfirm stale facts.

### INTEGRATIONS.md

Browser extension, connectors, APIs, skills, and automations. For each, record status (`READY`, `SETUP_REQUIRED`, `OPTIONAL`, `UNAVAILABLE`), purpose, permissions, confirmation requirements, and setup steps.

List every scheduled task separately with its schedule, timezone, prompt, output destination, required connections, activation state, and last verification.

### RUN_LOG.md

Keep concise entries: date, task, sources used, result, user feedback, and memory updates. Do not store secrets or unnecessary personal data.

### skills/

Create or recommend specialized skills only when a repeatable sub-process benefits from its own instructions or scripts.

## Quality rules

- Use real interview values, not generic examples.
- State unresolved items as `OPEN:` with a precise next action.
- Keep instructions testable and unambiguous.
- Separate facts from recommendations.
- Do not embed passwords, tokens, cookies, or private credentials.
- Ensure a new Codex session can operate the agent using only this folder and available integrations.
- Ensure the same first-run phrase works in Codex and Claude Code while using the native scheduling mechanism of the current host.
- Ensure the activation proposal can be understood by a non-technical user without opening any Markdown file.
- Ensure the handoff tells the user to open the Desktop folder as a new Codex or Claude Code project/workspace, not upload it as a chat attachment.
- Ensure scheduled-task activation is the first setup decision presented after `אני רוצה להתחיל`.
