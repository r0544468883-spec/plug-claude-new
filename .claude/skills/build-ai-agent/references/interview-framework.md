# Adaptive interview framework

Use this as a question bank, not a questionnaire. Ask at most four questions per batch.

## Interview behavior

- Show `שלב X מתוך 6` after every batch.
- Skip questions answered in conversation, files, or prior answers.
- Ask one decisive question instead of several speculative questions.
- Offer a recommended default for implementation choices that do not change the agent's purpose or risk.
- Never default a permission for external action; ask explicitly.

## A. Outcome

- What should be easier, faster, or better because this agent exists?
- Who will use its output?
- What concrete result should it deliver?
- What must it never do?

## B. Current workflow

- How is this work done today?
- What triggers the work?
- Which steps require judgment?
- Where does the current process fail or waste time?

## C. Inputs and sources

- Which sites, accounts, documents, folders, people, or datasets matter?
- Which sources are trusted or forbidden?
- Does access require a signed-in browser, connector, API, or local file?
- How fresh must the information be?

## D. Decision rules

- What qualifies as relevant, good, urgent, or successful?
- What are the hard filters and softer preferences?
- When should the agent ask instead of decide?
- What evidence must accompany a recommendation?

## E. Output

This section is mandatory. Continue in additional batches when needed; do not compress it into one vague question.

- Who reads or acts on the result?
- Where should it arrive: project inbox, folder, email, chat, document, spreadsheet, or another destination? Is there a primary and secondary destination?
- What format should it use, and what should appear first?
- How detailed should it be? Offer a concrete comparison such as brief summary, practical report, or full research report.
- Which exact sections, fields, data points, recommendations, links, citations, or attachments must always appear?
- Is there anything specific that must never be omitted or included?
- What should the agent send or save when nothing new or relevant is found?
- Would a miniature sample output help confirm the structure before building?

## F. Memory

- What stable information should the agent remember?
- What may change and needs periodic confirmation?
- What is sensitive and should not be stored?
- What should be learned from feedback and prior runs?

## G. Cadence and autonomy

- Proactively recommend a schedule that fits the use case before asking for a decision.
- Should the work run on demand, on the proposed schedule, or on an event trigger?
- For each scheduled run, what exact work should happen and where should the result arrive?
- Which timezone, days, times, quiet hours, and missed-run behavior apply?
- What can happen without approval?
- What always requires confirmation?
- What should happen when nothing relevant is found?

## H. Success test

- What realistic first task will prove the agent works?
- What would make that test fail?
- What would make the result surprisingly good?

## Blueprint checkpoint

Begin with `כך הסוכן יעבוד בפועל:` and describe one realistic run in plain language. Then summarize:

1. Agent name and primary job
2. User and outcome
3. Inputs and sources
4. Workflow
5. Decision rules
6. Output
7. Memory
8. Tools and access
9. Cadence and permissions
10. Acceptance test

Under `Cadence and permissions`, always show the proposed scheduled tasks or the user's explicit decision to remain on demand.

Close with exactly one approval question: `האם זה הסוכן שתרצה שאבנה?`
