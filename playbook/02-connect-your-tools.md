# Phase 2 — Connect Your Tools (Weeks 1–2)

Goal: Claude can see the organization's real working context — documents,
email, calendar, chat — so answers are grounded in the org's actual data
instead of what someone pastes in. This is what turns "a chatbot" into "a
colleague who has read our files."

Because everything runs through the cloud app, integrations are **connectors**
configured in claude.ai — no software on anyone's machine.

## How connectors work (the 30-second version)

Connectors link Claude to other cloud services (built on the open MCP
standard). Some are built into claude.ai and connect with an OAuth click;
others can be added by URL if a vendor provides one. Each user authorizes
access with their own login, so Claude sees exactly what that person is
allowed to see in the underlying tool — permissions are inherited, not
bypassed. Admins on work plans can control which connectors are available to
the workspace.

## What to connect first

Connect the org's **system of record for documents** and **calendar/email**
first — they serve every function at once. Then add per-function tools as you
capture workflows in Phase 3.

| Priority | Tool | Typical connector | Why first |
|----------|------|-------------------|-----------|
| 1 | Google Drive / SharePoint-OneDrive | Built-in | Nearly every workflow starts or ends in a document |
| 1 | Gmail / Outlook + Calendar | Built-in | Email drafting and "prep me for this meeting" are instant wins for everyone |
| 2 | Slack / Microsoft Teams | Built-in / vendor | Search discussions, draft announcements |
| 3 | CRM (HubSpot, Salesforce, …) | Vendor connector | Sales & support workflows in Phase 3 |
| 3 | Ticketing (Zendesk, Intercom, Jira, …) | Vendor connector | Support & ops workflows in Phase 3 |
| 3 | Accounting (as available) | Vendor connector | Finance workflows — verify data-scope carefully |

Check the connector directory inside claude.ai for what's currently available;
the catalog grows constantly. If a critical tool has no connector, don't
build one yet — in Phase 3, that workflow simply starts with "export/paste the
data," which is fine at 20-person scale.

## Admin setup, step by step

1. In workspace settings, review the connector catalog and **enable the
   priority-1 connectors** for the workspace.
2. Connect your own account to each one and test with real questions:
   "Find our latest pricing document and summarize what changed from the
   previous version."
3. Decide any exclusions: if there's a folder that must stay out of reach
   (e.g. HR records, M&A), keep it permission-restricted in the source system
   — Claude inherits the source permissions, so source-side hygiene is
   your control.
4. Write one paragraph into the AI use policy: which connectors are approved
   and that new connector requests go to the admin.
5. In the launch week, have each person connect their own Drive/email in a
   5-minute guided moment (do it live in a team meeting — it's one OAuth
   click each, and doing it together gets 100% completion instead of 40%).

## Research and web access

Enable web search for the workspace. Together with connectors this covers the
two halves of most knowledge work: what the world knows (web) and what the
org knows (Drive/email). Claude's research capabilities can combine both in
one answer.

## Done when

- [ ] Drive/SharePoint, email, and calendar connectors enabled and tested
- [ ] Every user has authorized their own priority-1 connectors
- [ ] Sensitive-folder permissions reviewed in the source systems
- [ ] Policy updated with the approved-connectors paragraph

Next: [Phase 3 — Workflow discovery](03-workflow-discovery.md)
