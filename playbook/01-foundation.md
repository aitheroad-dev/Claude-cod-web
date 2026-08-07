# Phase 1 — Foundation (Weeks 1–2)

Goal: every person in the organization has a managed Claude account they can
use from any browser or phone, under a workspace you control, with a clear
one-page policy on how to use it.

## 1. Choose the plan

For an organization, use a **work plan (Team or Enterprise)** on claude.ai —
not individual consumer accounts. The work plans matter for three reasons:

- **Data governance.** Work plans come with commercial data terms: your
  organization's conversations are not used to train models. This is the
  single fact that unblocks people from using AI on real work data.
- **Central administration.** One admin console for inviting/removing people,
  managing billing, and controlling which integrations are available.
- **Shared assets.** Projects and their knowledge can be shared across the
  workspace, which is how the whole playbook's "set up once, everyone
  benefits" model works.

For ~20 people, the Team plan is the right starting point. Check current
pricing and plan features at [claude.com](https://claude.com/pricing) — plans
and limits change; don't hard-code them into your rollout docs.

## 2. Set up the workspace

1. Create the workspace with a company admin account (use a role account or
   the owner's email, not a personal address).
2. Invite everyone with their **work email addresses**. Seat count = headcount;
   don't try to share accounts — chat history, Projects, and usage limits are
   per person, and shared logins break the audit story.
3. Appoint 1–2 admins besides yourself so the workspace doesn't depend on one
   person.
4. If the org uses Google Workspace or Microsoft 365, enable SSO/domain
   capture if available on your plan, so joining is "log in with your work
   account" and offboarding is automatic.

## 3. Access from everywhere

This rollout is deliberately cloud-only:

- **Browser:** claude.ai works in any modern browser. No installation, no
  device requirements, usable from any machine including home computers.
- **Mobile:** have everyone install the Claude iOS/Android app in the first
  week and log in with the same work account. Half of real adoption happens
  on phones — voice-dictating a draft on a commute, checking a Project on
  site.
- **Desktop app: optional.** It exists, but do not make it part of the
  rollout. The browser covers everything in this playbook, and "go to
  claude.ai" is an instruction that never fails.

## 4. Write the AI use policy — before the launch email

Adapt [templates/ai-use-policy.md](../templates/ai-use-policy.md). It is one
page and answers the only three questions people actually have:

1. What data am I allowed to put in? (and what is off-limits)
2. What must a human review before it goes out the door?
3. Who do I ask when I'm not sure?

Send the policy with the invite email, not after. A clear "yes you may, here
are the two rules" prevents both failure modes: people pasting sensitive data
carelessly, and people too nervous to use the tool at all.

## 5. Launch communication

One short email/Slack message from the org's leader (not from you — sponsorship
matters):

> We've rolled out Claude for the whole team. It's for real work — drafting,
> summarizing, analysis, research. Your account is your work login at
> claude.ai; it works from any browser and your phone. Here's our one-page
> policy. In the next few weeks, [implementer] will sit with each team to set
> up shared workspaces for our most common tasks.

## Done when

- [ ] Everyone can log in at claude.ai and on mobile
- [ ] Workspace has ≥2 admins
- [ ] AI use policy adapted, approved by the org's leader, and sent to all
- [ ] Launch message sent by leadership

Next: [Phase 2 — Connect your tools](02-connect-your-tools.md)
