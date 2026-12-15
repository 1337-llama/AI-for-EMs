# 02 · Jira planning

Turning a vague ask into a clean plan is one of the highest-leverage uses of AI for an EM. This guide covers epics, tickets, acceptance criteria, status hygiene, and querying Jira. The same ideas apply to Linear, Azure Boards, or GitHub Projects.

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
-- Security-labeled work not in an epic
project = {{KEY}} AND labels = security AND "Epic Link" IS EMPTY
```

(Field names like `"Epic Link"` vary by Jira version and config. Newer Jira Cloud uses `parent`.)

## Bulk changes with an agent or script

Agentic tools with a Jira connector (or a small script on the Jira REST API) can create tickets, move statuses, and fix fields in bulk. Rules:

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
