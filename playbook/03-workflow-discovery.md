# Phase 3a — Workflow Discovery (Weeks 2–4)

Goal: find the 8–12 workflows across the organization where AI saves real
time, and rank them so you build the highest-value shared Projects first.

The failure mode you're preventing: people open a blank chat, don't know what
to ask, and quietly stop using the tool. Discovery replaces the blank box
with "open the Project for this task."

## The method: 30-minute interviews, one per function

Sit with each function (or each person, in a 20-person org it's often the
same thing): operations, sales, finance, HR, support, leadership. Use the
[workflow discovery worksheet](../templates/workflow-discovery-worksheet.md).

Ask three questions:

1. **"Walk me through your week. What do you do repeatedly?"** — list every
   recurring task, no filtering yet.
2. **"Which of these do you dread, or push to the end of the day?"** — dread
   is a strong signal of AI-suitable work (drafting, formatting,
   summarizing, cross-referencing).
3. **"For your top three: what goes in, what comes out, and how do you know
   it's good?"** — inputs, outputs, and the quality bar. This becomes the
   Project design in Phase 3b.

## Scoring: pick winners with a simple rubric

Score each candidate workflow 1–3 on four axes and multiply:

| Axis | 1 | 2 | 3 |
|------|---|---|---|
| **Frequency** | Monthly | Weekly | Daily |
| **Time per occurrence** | <15 min | 15–60 min | >1 hour |
| **Language-heavy?** | Mostly judgment/numbers | Mixed | Mostly reading/writing/summarizing |
| **Tolerance for review** | Output must be perfect unreviewed | Light review OK | Human always reviews anyway |

Anything scoring ≥ 24 is a build-now candidate. Typical winners at small
orgs:

- Meeting notes → action items and follow-up emails
- Proposal / quote drafting from a client call or brief
- Customer email triage and reply drafting
- Weekly/monthly report writing from raw numbers
- Contract and invoice review (first-pass, human confirms)
- Job descriptions, screening-question drafts, candidate summaries
- Turning internal knowledge ("how do we do X?") into answers for new hires

Deliberately postpone: anything requiring perfect unreviewed accuracy
(payroll, legal filings), anything where the data can't reach Claude yet, and
anything one person does once a quarter.

## Output of this phase

A ranked list of 8–12 workflows, each with: owner, inputs, outputs, quality
bar, and which connected tools it touches. Aim for at least one early win
**per person** — adoption is individual, and one personally-relevant workflow
beats five abstract ones.

Next: [Phase 3b — Build the Projects](04-projects-and-skills.md)
