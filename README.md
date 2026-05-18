# Architecture-First Prompt

A meta-prompt that runs an architectural interview before you write any code — then outputs a **Design Brief** for visual prototyping and a **Build Blueprint** for your coding agent.

## The Problem

Vibe-coded apps are fast to demo, brutal to ship.

You build a hackathon project in a day. It looks done. Then you sit down to plan the path to production and realize you'll be unwinding decisions for months:

- The auth model doesn't match the permissions logic
- The schema can't carry bilingual fields without breaking half the components
- The AI pipeline is happy-path-only — no retries, no rate limiting, no cost ceiling

Real users would shatter it inside a day. That's the vibe coding tax.

## The Solution

Spend 30–60 minutes on structured architectural questions *before* opening a code editor.

This prompt interviews you across 12 areas — core scope, auth, data model, critical flows, edge cases, integrations, tech stack, AI infrastructure, security, performance, ops, and brand — then produces two artifacts:

1. **Design Brief** — Short, taste-forward prompt optimized for visual prototyping AIs (Claude, v0, Lovable, Bolt). Leads with emotion and aesthetics, not features.

2. **Build Blueprint** — Exhaustive, prohibition-heavy prompt for coding agents (Claude Code, Cursor, Replit Agent). Covers every flow, every error state, every security baseline.

The Blueprint lives in your repo as a file the coding agent *reads*. When the AI drifts, a one-line recovery prompt pulls it back.

## How to Use

1. Copy the contents of [`architecture-first-prompt.md`](./architecture-first-prompt.md)
2. Paste into Claude, ChatGPT, or your preferred LLM
3. Answer the interview questions (3–5 per batch, ~30–60 min total)
4. Receive your Design Brief and Build Blueprint
5. Save the Blueprint as `BLUEPRINT.md` in your repo

## Recovery Lines

When your coding agent starts drifting mid-build:

> "Reread the Hard Prohibitions section and tell me which rules you just violated, then fix them before continuing."

> "Summarize the current state of the codebase against the V1 Scope section. List which flows are complete, partial, or not started."

> "I've updated DECISIONS.md. Re-read it and tell me which existing code is now non-compliant before making changes."

## What the Interview Covers

- **Core Idea & Scope** — One-sentence description, success criteria, explicit non-goals
- **Users & Auth** — Permissions, multi-tenancy, account lifecycle
- **Data Model** — Entities, relationships, sensitive data, retention
- **Critical Flows** — The 3–5 actions that must work flawlessly, with error handling
- **Edge Cases** — Network failures, duplicate submissions, concurrent edits
- **Integrations** — Third-party APIs, secrets handling, resilience
- **Tech Stack** — Framework, database, hosting, hard constraints
- **AI Infrastructure** — Prompt isolation, token economics, safety (if applicable)
- **Security Baseline** — Non-negotiable requirements
- **Performance** — Right-sized, not over-engineered
- **Quality & Ops** — Tests, error tracking, accessibility
- **Brand & Visual Identity** — Emotional positioning, reference aesthetics

## License

MIT License — use it however you want.
