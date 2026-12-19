# 03 · Reporting to your director

Your director has many teams and little time. A good update lets them understand your team's state in under a minute, spot what needs them, and repeat it upward without rewriting. AI is excellent at turning a week of raw activity into that shape, as long as you supply the facts and the judgment.

## When to use it

- Weekly or biweekly status updates
- Escalating a risk or a slip
- Preparing for a skip-level or a quarterly business review
- Translating technical work into business impact

## What directors actually ask for

In practice, most directors ask for the same six things in a weekly report:

1. **Engineering signals:** delivery data from Jira and GitHub (what shipped, cycle time, PR flow, carryover)
2. **Wins and losses:** what went well and what didn't, honestly
3. **Risks:** what might go wrong, with impact and a plan
4. **Blockers:** what's stopped right now
5. **Help needed:** the specific ask, or "none"
6. **People to praise:** who did excellent work, specifically, so your director can recognize them too

Build your template around those six, put the bottom line first, and the update almost writes itself.

## The format: bottom line up front (BLUF)

```markdown
**Bottom line:** {{one sentence: on track / at risk / off track, and why}}

**Help needed:** {{decision, unblock, headcount, or "none this week"}}

**Engineering signals** ({{date range}}, from Jira + GitHub)
- Shipped: {{N}} stories / {{N}} PRs merged · key outcomes: {{1-2}}
- Cycle time: {{median}} ({{trend vs last period}}) · PR time to first review: {{median}}
- Carryover: {{N}} items rolled into next sprint ({{why, if notable}})

**Wins**
- {{outcome, not activity}} ({{link}})

**Losses**
- {{what didn't go well}} · what we learned / are changing: {{one line}}

**Risks**
- {{risk}} · impact: {{what slips}} · plan: {{mitigation}} · confidence: {{H/M/L}}

**Blockers**
- {{blocker}} · owner: {{who can unblock}} · since: {{date}}

**Shout-outs**
- {{person}}: {{what they did}} → {{why it mattered}}

**Next week**
- {{2-3 bullets}}
```

Rules of thumb: outcomes over activity ("customers can now rotate API keys" beats "merged 14 PRs"), signals as context rather than the headline, losses stated plainly, name the ask, and never let a risk show up for the first time as a slip.

A filled-in, sanitized example:

```markdown
**Bottom line:** At risk. SSO migration is 1 sprint behind because the identity
provider's staging tenant was down for 4 days; launch moves from Mar 6 to Mar 20
unless we drop SCIM provisioning from v1.

**Help needed:** Decision by Thursday: slip 2 weeks, or ship without SCIM and follow up in April.

**Engineering signals** (Feb 17-28, Jira + GitHub)
- Shipped: 14 stories / 41 PRs merged · audit log export is live for all customers
- Cycle time: 3.1 days median (up from 2.4; the staging outage) · first review: 5h median
- Carryover: 4 stories, all SSO, all blocked on staging

**Wins**
- Audit log export shipped a week early; 3 enterprise customers asked for it in renewals

**Losses**
- We found the staging dependency late. Adding an external-dependency check to kickoff.

**Risks**
- SCIM scope may grow once customers test it · impact: April follow-up · plan: beta with 2 customers first · confidence: M

**Blockers**
- IdP staging tenant flaky · owner: vendor support (ticket open) · since: Feb 20

**Shout-outs**
- Engineer A rebuilt the audit export query and cut it from 40s to 2s, which is why it shipped early.
- Engineer B covered two on-call weeks during the outage and wrote the runbook we used.

**Next week**
- SSO: finish SAML flows · Audit: usage dashboard · Hiring: 2 onsites
```

## Pulling the engineering signals

Don't hand-count. Pull the data and let a tool that runs code do the math (see [Metrics & data analysis](../32-metrics-and-data-analysis/) for definitions and pitfalls):

- **Jira:** the "recently done", "stuck", and "carryover" JQL in [Jira planning](../02-jira-planning/), exported to CSV. On Jira Cloud, Atlassian Rovo can also summarize a sprint or board directly.
- **GitHub:** merged PRs and review times for your repos, for example `gh pr list --state merged --search "merged:>={{date}}" --json number,title,createdAt,mergedAt,reviews` per repo, or the GitHub REST API.
- **Slack and notes:** wins, incidents, and kudos your team posted (Slack AI can summarize a channel for a date range).

Keep signals at the team level. Individual PR counts in a director update invite exactly the comparisons you don't want.

## Workflow

1. **Gather raw inputs:** Jira done, blocked, and carryover queries, merged PRs and review times from GitHub, incident notes, Slack highlights, your own notes.
2. **Compute signals** with the signals prompt below.
3. **Draft** with the update prompt.
4. **Add judgment:** confidence levels, what you're worried about, what you need, and who deserves praise. The model can't know this.
5. **Critique as your director** (critique prompt).
6. **Trim** to what fits on one screen, and run it through your [voice skill](../39-writing-in-your-own-voice/) so it sounds like you.

## Prompts

### Engineering signals from Jira and GitHub exports

```text
Here are two exports for {{date range}}:
1. Jira issues (CSV: key, summary, type, status, created, resolved, sprint, epic)
2. GitHub merged PRs (JSON: number, title, createdAt, mergedAt, reviews)
{{paste or attach}}

Use code, not mental math. Compute at the team level:
- Stories and PRs completed, grouped by epic
- Median cycle time (created → resolved) and median PR time to first review,
  compared with {{previous period numbers, if I gave them}}
- Items carried over from the last sprint, and items blocked more than 5 days
Show the code, flag data quality issues, and don't break anything down by person.
Output a 3-line summary I can paste under "Engineering signals".
```

### Raw activity → BLUF update

```text
You're helping me write my weekly update to my director, who has ~2 minutes,
cares about delivery, risk, and people, and forwards good updates to their VP.

Engineering signals: {{paste output of the signals prompt}}
Raw inputs (tickets, PRs, incidents, Slack highlights, my notes): {{paste}}
Quarter goals: {{paste}}

Write the update in this format: {{paste BLUF template}}.
Sections: bottom line, help needed, engineering signals, wins, losses, risks,
blockers, shout-outs, next week.
Translate activity into outcomes tied to the quarter goals. Group small items.
State losses plainly; don't spin them. For shout-outs, suggest people only from
evidence in the inputs and say what they did and why it mattered.
Don't invent progress, dates, or confidence levels; leave {{?}} where you need my input.
Under 250 words. Follow my voice skill if you have it.
```

### Critique as the director

```text
Read this as my director. What would you ask me after reading it? What's
missing? Is anything a surprise that should have been flagged earlier? Is the
ask clear? Are the losses honest, and is anyone who did great work missing from
the shout-outs? Answer in bullets; don't rewrite.
```

### Escalating a slip

```text
I need to tell my director that {{project}} will slip from {{date}} to {{date}}.
Facts: {{cause, what we tried, options}}.
Draft a short message that: states the slip in the first line, explains cause
without blame, gives 2-3 options with tradeoffs, recommends one, and says what
I need from them. Calm, factual, no over-apologizing.
```

### Technical → business translation

```text
Explain the impact of this work to a non-technical exec in 2-3 sentences, focusing
on risk reduced, customer impact, or cost. Avoid jargon. Work: {{paste PR or ticket}}
```

### Skip-level / QBR prep

```text
I have a {{skip-level / QBR}} with {{role}}. Based on these last {{N}} weekly updates
{{paste}}, list: the 3 achievements worth highlighting, the 2 hardest questions I'm
likely to get and a crisp answer to each, and 1 thing I should proactively raise.
```

## Automating it

Once the format is stable, a small script or bot can pull Jira and GitHub data every Friday and produce a **draft** in your DMs (see [Slack bots](../11-slack-bots/) and [Local dashboards](../10-local-dashboards/)). Keep the final edit and send manual.

## Pitfalls

- Activity soup: long lists of tickets nobody reads.
- Sanded-down risk: AI tends to make everything sound fine. Check that bad news survived.
- Fake precision: invented percentages and confidence levels.
- Metrics as the headline: cycle time going up is a question, not a story. Lead with outcomes and use signals as context.
- Wins only: an update with no losses reads as hiding something. Directors trust EMs who report misses early.
- Same names every week in shout-outs: check that glue work and quieter people get recognized too (see [Recognition & kudos](../36-recognition-and-kudos/)).
- Sensitive detail: vuln specifics or people issues in an update that gets forwarded.

## Checklist

- [ ] First line says on track / at risk / off track
- [ ] The ask is explicit (or "none")
- [ ] Signals came from real Jira and GitHub data, computed in code, team-level only
- [ ] Wins, losses, risks, and blockers are all there (even if one says "none")
- [ ] At least one specific shout-out, backed by evidence
- [ ] Every claim traces to a ticket, PR, or my own knowledge
- [ ] Risks have impact and a plan
- [ ] Nothing in it I'd regret being forwarded two levels up
