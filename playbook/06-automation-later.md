# Phase 4b — Automation & Custom Tools (Month 3+)

Goal: graduate the workflows that proved themselves from "person opens a
Project" to "it happens on its own" — and only those. By month 3 you have
real usage data telling you what's worth automating, instead of guessing on
day one.

## The graduation ladder

Each proven workflow can climb one rung at a time:

1. **Shared Project** (Phase 3) — human opens it, human drives. Most
   workflows should stay here permanently; that's success, not failure.
2. **Scheduled / recurring tasks** — the same work kicked off on a schedule
   where the platform supports it (e.g., a Monday-morning recurring prompt
   that drafts the weekly report from connected data for a human to review).
   Still zero code.
3. **Agentic workflows via the API / Agent SDK** — custom automation built by
   a developer: e.g., every new support ticket gets summarized and
   prioritized into Slack; every signed deal triggers a drafted onboarding
   email. This is the first rung that requires building and maintaining
   software.
4. **A custom internal app** — only when a workflow is high-volume, stable,
   and needs its own interface for non-Claude users (customers, partners).
   Rare at 20-person scale.

## When to climb — and when not to

Climb a rung only when **all three** are true:

- The workflow ran manually for ≥1 month with consistent, accepted output
- Volume or schedule makes the manual kickoff itself the bottleneck
- Someone owns watching the automated output (automation without an owner
  is how quality incidents happen)

Do **not** climb because it's technically interesting. Rungs 3–4 introduce
code, credentials, and maintenance — real costs a small org feels. The
honest math: a Project that saves 2 hours/week and takes zero maintenance
beats an automation that saves 3 and needs a developer on call.

## Guardrails for anything automated

- Automated output is **drafted, not sent**: a human approves anything
  outward-facing (customer emails, filings, payments) per the AI use policy.
- Log what ran and what it produced, somewhere a human actually looks.
- Every automation has a kill switch and a named owner.
- Credentials for rungs 3–4 are scoped minimally and held by the admin, not
  embedded in shared docs.

## Where the implementer's own tooling fits

You (the implementer) may use developer tools — Claude Code, the API, the
Agent SDK — to *build* rungs 2–4. That's fine and expected. The principle
of this playbook is unchanged: what the **team** touches stays the cloud
Claude app, the browser, and their phones. Complexity lives with you;
simplicity ships to them.

## Done when (per automated workflow)

- [ ] Ran manually ≥1 month with accepted output before automating
- [ ] Owner named; output reviewed on a defined cadence
- [ ] Kill switch documented in the shared library
