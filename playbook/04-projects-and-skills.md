# Phase 3b — Build Shared Projects (Weeks 3–6)

Goal: every workflow that won in discovery becomes a **shared Project** in
claude.ai, so using AI for that task means "open the Project, describe
today's case, done" — the org's context, format, and quality bar are already
baked in.

## Why Projects are the backbone

A Project in claude.ai bundles three things:

- **Instructions** — a standing prompt: role, process, output format, tone,
  rules. Written once by you, used by everyone.
- **Knowledge** — uploaded reference files: templates, price lists, style
  guides, past examples, policy docs. Claude consults them in every chat in
  the Project.
- **Shared access** — on a work plan, share the Project with the workspace or
  a team. Everyone gets the same setup; you maintain it in one place.

This is the "I implement all the tools for them and they start using it"
model from the strategy: the implementer builds Projects, the team consumes
them. All in the cloud — a Project built today is on everyone's phone tonight.

## Anatomy of good Project instructions

Use the [project templates](../templates/project-templates/) as starting
points. The structure that works:

```
ROLE — who Claude is in this Project, in one sentence.
CONTEXT — 3–6 bullets about the org: what it sells, to whom, in what tone.
PROCESS — the steps to follow for a typical request, numbered.
OUTPUT — exact format of the deliverable (headings, length, language).
RULES — hard constraints: what never to include, what to always flag,
        when to say "check with a human."
KNOWLEDGE — one line telling Claude what the uploaded files are for.
```

Keep instructions under ~500 words. Put long reference material in knowledge
files, not in the instructions.

## Build process per Project (about an hour each)

1. **Draft** instructions from the discovery worksheet (inputs → PROCESS,
   outputs → OUTPUT, quality bar → RULES).
2. **Load knowledge**: the 3–8 documents an experienced employee would keep
   open while doing this task. Real past examples of *good* output are the
   highest-value files — include 2–3.
3. **Test with the workflow owner** on a real case from last week, side by
   side. Compare against what they actually produced. Fix the gap by editing
   instructions, not by prompting harder.
4. **Iterate twice**, then share to the workspace and announce in the
   team channel with a 3-line "how to use" note.

## Naming convention

People find Projects by scanning a list, so name for the task, not the tech:
`Sales — Proposal Drafting`, `Ops — Meeting Notes → Actions`,
`Finance — Monthly Report`. Prefix with function, use plain verbs.

## Skills: reusable how-to for repeatable outputs

Where Projects hold *context*, Skills hold *procedure* — reusable
instructions Claude applies when a task matches (e.g., "our slide deck
format", "our tone for customer emails"). On work plans you can create and
share custom skills across the workspace. Start with Projects (simpler
mental model); introduce Skills when you notice the same procedure pasted
into several Projects — that's the signal to extract it into one shared
skill.

## Maintenance

- Each Project has a named owner (usually the workflow owner, not you).
- Refresh knowledge files when the source documents change — stale price
  lists are how trust dies.
- Once a month, skim each Project's usage in conversation with its owner:
  what's working, what people stopped using, what to retire.

## Done when

- [ ] Top 6–10 workflows each have a shared, tested Project
- [ ] Every person has at least one Project relevant to their own work
- [ ] Each Project has an owner and a one-line usage note in the team channel

Next: [Phase 4 — Adoption](05-adoption.md)
