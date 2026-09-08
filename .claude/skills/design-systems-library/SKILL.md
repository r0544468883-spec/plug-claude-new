---
name: design-systems-library
description: A bundled library of 35 ready-to-use DESIGN.md systems (real brand token sets — colors, type scale, spacing, component rules) organized into 10 aesthetic families, plus remix recipes and an anti-slop kit. Use when starting a new UI/landing page/redesign and the user names or hints at a vibe (Linear, Vercel, Apple-glass, terminal, editorial, cinematic, playful, data-dense, brutalist, warm) or asks for a design direction. Pull the closest DESIGN.md, adapt its tokens, and build on-system. Adapted from rohitg00/awesome-claude-design.
---

# Design Systems Library (DESIGN.md collection)

35 self-contained `DESIGN.md` files. Each carries a full token system (color roles, type scale, spacing rhythm, component rules) **and the rationale** so you can stay on-system when you hit a case the file never covered. Do not paste a whole file blindly — read the brief, pick the closest family, then adapt.

## How to use
1. Read the user's brief / reference brands / vibe words.
2. Pick the closest system below and open `design-md/<family>/<name>.md`.
3. Lift its tokens (CSS custom properties are ready to drop in) and component rules.
4. Adapt to the actual brand color / product. Keep the *why* notes in mind.
5. For a fresh blend, use a `remix/` file or the recipe in `recipes/`.

## Systems by aesthetic family (`design-md/`)

- **editorial** — calm-neutral SaaS, surgical accent: `linear.md`, `vercel.md`
- **glass** — translucent depth, frosted materials: `apple.md`, `arc.md`
- **warm** — warm neutrals, approachable-premium: `claude.md`, `mercury.md`
- **cinematic** — dark, filmic, high-drama product/marketing: `bmw.md`, `ferrari.md`, `lamborghini.md`, `renault.md`, `nvidia.md`, `runway.md`, `cohere.md`, `minimax.md`, `tavus.md`
- **data-dense** — dashboards, dev-tools, high info density: `clickhouse.md`, `datadog.md`, `mongodb.md`, `posthog.md`
- **terminal** — monospace, terminal-first, hacker-chic: `ollama.md`, `opencode.md`, `warp.md`
- **playful** — friendly, rounded, colorful: `canva.md`, `figma.md`, `toss.md`
- **indie** — small-team craft feel: `granola.md`
- **brutalist** — raw, high-contrast editorial: `the-verge.md`
- **remix** — pre-blended two-brand systems: `granola-x-criterion.md`, `linear-x-claude.md`, `mercury-x-linear.md`, `notion-x-duolingo.md`, `ollama-x-elevenlabs.md`, `stripe-x-a24.md`, `vercel-x-pitchfork.md`, `warp-x-sentry.md`

## Recipes & prompts
- `recipes/figma-to-design-md.md` — turn a Figma export into a DESIGN.md
- `recipes/repo-to-design-system.md` — derive a system from an existing codebase
- `recipes/token-budget-claude-design.md` — keep token usage lean
- `prompts/brand-to-design-md.md` — generate a DESIGN.md from a brand brief
- `prompts/3-designer-debate.md` — multi-perspective critique to escape generic output

## Anti-slop
These systems exist to avoid templated AI output. Always adapt tokens to the real brand instead of shipping a file verbatim; pair with the `design-taste-frontend` (taste) skill for brief inference and pre-flight checks.

_Source: [rohitg00/awesome-claude-design](https://github.com/rohitg00/awesome-claude-design) (MIT, see UPSTREAM-LICENSE)._
