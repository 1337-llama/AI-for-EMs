# 17 · Request triage & daily briefing

Requests reach an EM from everywhere: Slack DMs, team channels, email, Jira mentions, PR pings, hallway asks. Things get lost not because they're hard but because they never land on a board. AI is good at sweeping these sources, reconciling them against where work should live, and telling you what actually needs you today.

## When to use it

- You start the day scrolling five tools to figure out what's on fire
- Asks in Slack never become tickets
- You're back from PTO with 400 unread messages

## Workflow

1. **List your intake sources** (channels, DMs, email folders, Jira filters).
2. **Define the boards** where work should live (Jira project, team backlog).
3. **Sweep and reconcile:** for each request, is there a ticket? Is it resolved in-thread already? Who owns it?
4. **Brief:** a short, prioritized list. Broken-now first.
5. **Act:** you decide what becomes a ticket, what gets delegated, what gets a "no".

This can be a prompt you run on pasted exports, or a command in your [manager operating system](../16-manager-operating-system/) with read-only connectors.

**Start with the AI already in your apps.** Slack AI can recap channels and threads you missed, Atlassian Rovo can list Jira issues that mention or are assigned to you, and Notion AI can summarize pages that changed. Those recaps make good raw input for the cross-tool brief below, which is the part no single app can do.

## Prompts

### Daily briefing

```text
Here are today's inputs: unread Slack messages from {{channels}}, my DMs, Jira
notifications, and PRs requesting my review. {{paste or connect}}

Brief me in under 15 lines, in this order:
1. Broken now (incidents, outages, security issues, blocked people)
2. Needs my decision or reply today
3. Can be delegated (suggest to whom by role)
4. FYI only
Read each thread to the end before flagging it; skip anything already resolved.
If nothing needs me, say "clear".
```

### Reconcile asks against the board

```text
Here are requests from #{{help-channel}} this week and our open Jira tickets.
For each request: is there a matching ticket (give key)? Is it resolved in-thread?
If neither, draft a ticket summary. Output a table: request link, status, ticket,
suggested action.
```

### Back from PTO

```text
I was out {{dates}}. Here's what happened in my channels, email, and Jira. Give me:
decisions made without me that I should know about, anything still waiting on me,
incidents, people-related items, and what I can safely ignore. Under 20 bullets.
```

### Delegate well

```text
Draft a short delegation message to {{role}} for this request: {{paste}}. Include the
outcome needed, why it matters, the deadline, what decisions they can make on their
own, and when to check in.
```

## Pitfalls

- Flagging things that were resolved later in the thread. Tell it to read to the end.
- Briefings that grow to 50 lines. Enforce a cap.
- Letting the bot respond on your behalf. Draft only; you send.
- Channels with sensitive content (HR, incidents, legal) flowing to unapproved tools.

## Checklist

- [ ] Intake sources and boards listed
- [ ] Briefing is short and ordered by urgency
- [ ] Untracked asks become tickets or explicit "no"s
- [ ] Sensitive channels excluded unless approved
