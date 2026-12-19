# 02 · Jira planning

Turning a vague ask into a clean plan is one of the highest-leverage uses of AI for an EM. This guide covers epics, tickets, acceptance criteria, status hygiene, and querying Jira. It covers both **Jira Cloud** and **Jira Data Center** (self-hosted), which differ in a few places that trip up AI-generated queries and scripts. The same ideas apply to Linear, Azure Boards, or GitHub Projects.

## When to use it

- Breaking a project or one-pager into epics and stories
- Writing acceptance criteria that engineers can test against
- Cleaning up a stale backlog
- Finding what's stuck, unowned, or unestimated
- Writing JQL you don't remember the syntax for

**Don't** let AI decide priorities or estimates for your team. It doesn't know your codebase or your people. Use it to propose; the team decides in refinement.

## Workflow: from ask to backlog

1. **Collect the source:** the request, the one-pager, Slack thread, or meeting notes.
2. **Clarify scope:** ask the model for questions first (see [Foundations](../00-foundations/)).
3. **Propose structure:** epics → stories → tasks, with dependencies.
4. **Write tickets** in your team's template.
5. **Review with the team** in refinement. Engineers adjust, split, and estimate.
6. **Create in Jira:** by hand, CSV import, or an API script/agent with your approval.

## Prompts

### Break work into epics and stories

```text
Here is a project description: {{paste one-pager or request}}

Our team: {{N}} engineers, {{skills}}. Sprint length: {{2 weeks}}.
Break this into epics, and each epic into user stories small enough to finish in
2-3 days. For each story give: title, one-sentence description, acceptance criteria
(Given/When/Then), dependencies, and open questions. Flag anything that looks like
hidden scope (migrations, permissions, docs, observability, security review).
Output as a markdown table per epic.
```

### Write a ticket from a messy note

```text
Turn this note into a Jira story using our template:

Template:
- Summary (imperative, < 80 chars)
- Context (why this matters, 2-3 sentences)
- Scope (in / out)
- Acceptance criteria (testable bullets)
- Security / privacy considerations
- Links

Note: {{paste}}
Don't invent requirements. Put anything you're unsure of under "Open questions".
```

### Security-flavored acceptance criteria

```text
For this story, add acceptance criteria covering: authn/authz, input validation,
logging (without sensitive data), secrets handling, and how we'd detect misuse.
Only include what applies. Story: {{paste}}
```

### Backlog grooming

```text
Here is an export of our backlog (CSV columns: key, summary, status, assignee,
created, updated, labels, epic). {{paste}}

Group these into: likely duplicates, stale (no update in 90+ days), missing an epic,
missing acceptance criteria, and too large (summary suggests multiple pieces of work).
For each group, list keys and a one-line reason. Don't recommend closing anything;
I'll decide.
```

### JQL helper

```text
Write a JQL query for: {{e.g. "stories in project SEC updated in the last 14 days that
are In Progress with no assignee, or Blocked for more than 5 days"}}.
Explain each clause in one line.
```

Some useful JQL to start from:

```sql
-- Stuck work
project = {{KEY}} AND status = "In Progress" AND updated <= -7d ORDER BY updated ASC
-- Unowned in the current sprint
project = {{KEY}} AND sprint in openSprints() AND assignee IS EMPTY
-- Recently done, for status reports
project = {{KEY}} AND statusCategory = Done AND resolved >= -7d ORDER BY resolved DESC
-- Carryover: unfinished work in the sprint that just closed
project = {{KEY}} AND sprint in closedSprints() AND sprint in openSprints() AND statusCategory != Done
-- Labeled work not in an epic (Jira Cloud)
project = {{KEY}} AND labels = {{label}} AND parent IS EMPTY AND issuetype != Epic AND issuetype not in subTaskIssueTypes()
-- Labeled work not in an epic (Jira Data Center)
project = {{KEY}} AND labels = {{label}} AND "Epic Link" IS EMPTY
```

When you ask AI for JQL or a script, **tell it which Jira you're on.** Models mix the two up constantly.

## Jira Cloud vs Jira Data Center

| | Jira Cloud | Jira Data Center (self-hosted) |
|---|---|---|
| Epics in JQL | `parent = {{EPIC-KEY}}` (Epic Link was replaced by Parent) | `"Epic Link" = {{EPIC-KEY}}` |
| Project types | Team-managed and company-managed; fields and workflows differ between them | Company-managed style only |
| REST API | `/rest/api/3/` (rich text in Atlassian Document Format); search moved to `/rest/api/3/search/jql` with token-based paging | `/rest/api/2/` (plain text or wiki markup in descriptions); `/rest/api/2/search` with `startAt` paging |
| Auth for scripts | Your email + an API token (Basic auth), or OAuth apps | Personal access token (Bearer header), created in your profile |
| Built-in AI | Atlassian Rovo (summaries, natural-language search, agents), if your admin enabled it | No Rovo. Use an external AI tool with exports or a script |
| Connectors for AI tools | Atlassian's remote MCP server and vendor connectors usually target Cloud | Often needs a self-hosted MCP server or your own script, and network access to your instance |

Tips:

- **Put your setup in your context pack:** "Jira Data Center 9.x, company-managed projects, custom field `Team` = customfield_12345." It saves a round of broken queries.
- **Team-managed projects (Cloud)** may not have the fields AI expects, like story points or a shared sprint. Check fields before bulk work.
- **Custom field IDs differ per instance.** Ask the AI to read field metadata first (`/rest/api/{{2 or 3}}/field`) instead of guessing IDs.
- **Data Center is on a sunset path.** Atlassian has announced the end of Data Center sales and support on a multi-year timeline. If a migration to Cloud is coming, prefer scripts and queries that are easy to port, and check [Atlassian's current dates](https://www.atlassian.com/migration) before planning around them.

### Rovo prompts (Jira Cloud)

If your company has Rovo enabled, you can do some of this inside Jira without exporting anything:

```text
Summarize this sprint for my director: what was completed, what's carrying over,
and what's blocked, grouped by epic. Link each issue. Don't estimate dates.
```

```text
Find issues in {{project}} that look like duplicates of {{KEY}} and list why each matches.
```

Rovo sees what you can see in Atlassian, so the [Security & privacy](../01-security-and-privacy/) rules about forwarding summaries still apply.

## Bulk changes with an agent or script

Agentic tools with a Jira connector (Claude, Codex, or Gemini with an Atlassian MCP server, Rovo agents on Cloud, or a small script on the Jira REST API) can create tickets, move statuses, and fix fields in bulk. Rules:

- **Dry run first:** have it print the exact changes (key, field, old → new) before it does anything.
- **Small batches:** 10-20 at a time, then check.
- **Read-only token** for analysis; a separate, scoped token for writes.
- **Audit trail:** add a label like `bulk-edit-2026-12` so you can find and revert.

## Pitfalls

- Over-splitting: AI loves producing 40 tiny tickets. Merge back to what the team actually tracks.
- Invented requirements dressed up as acceptance criteria.
- Generic stories ("As a user, I want security") that nobody can test.
- Estimates from the model. Don't use them.
- Status churn: an agent that moves tickets without the owner knowing erodes trust fast.

## Checklist

- [ ] Every ticket traces to a real requirement or question
- [ ] Acceptance criteria are testable
- [ ] Security, observability, and docs work is explicit, not hidden
- [ ] Team reviewed and estimated in refinement
- [ ] Bulk changes were dry-run and labeled
- [ ] Queries and scripts match my Jira (Cloud or Data Center)
