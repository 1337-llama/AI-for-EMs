# 03 · Reporting to your director

Your director has many teams and little time. A good update lets them understand your team's state in under a minute, spot what needs them, and repeat it upward without rewriting. AI is excellent at turning a week of raw activity into that shape, as long as you supply the facts and the judgment.

## When to use it

- Weekly or biweekly status updates
- Escalating a risk or a slip
- Preparing for a skip-level or a quarterly business review
- Translating technical work into business impact

## The format: bottom line up front (BLUF)

```markdown
**Bottom line:** {{one sentence: on track / at risk / off track, and why}}

**Needs from you:** {{decision, unblock, or "none this week"}}

**Progress**
- {{outcome, not activity}} ({{link}})

**Risks**
- {{risk}} · impact: {{what slips}} · plan: {{mitigation}} · confidence: {{H/M/L}}

**Next week**
- {{2-3 bullets}}
```

Rules of thumb: outcomes over activity ("customers can now rotate API keys" beats "merged 14 PRs"), name the ask, and never let a risk show up for the first time as a slip.

## Workflow

1. **Gather raw inputs:** Jira "done this week" and "blocked" queries (see [Jira planning](../02-jira-planning/)), merged PRs, incident notes, your own notes.
2. **Draft** with the prompt below.
3. **Add judgment:** confidence levels, what you're worried about, what you need. The model can't know this.
4. **Critique as your director** (second prompt).
5. **Trim** to what fits on one screen.

## Prompts

### Raw activity → BLUF update

```text
You're helping me write my weekly update to my director, who has ~2 minutes,
cares most about delivery risk, security posture, and staffing, and forwards
good updates to their VP.

Raw inputs (tickets, PRs, notes):
{{paste}}

Quarter goals: {{paste}}

Write the update in this format: {{paste BLUF template}}.
Translate activity into outcomes tied to the quarter goals. Group small items.
Don't invent progress, dates, or confidence levels; leave {{?}} where you need my input.
Under 200 words.
```

### Critique as the director

```text
Read this as my director. What would you ask me after reading it? What's
missing? Is anything a surprise that should have been flagged earlier? Is the
ask clear? Answer in bullets; don't rewrite.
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
- Sensitive detail: vuln specifics or people issues in an update that gets forwarded.

## Checklist

- [ ] First line says on track / at risk / off track
- [ ] The ask is explicit (or "none")
- [ ] Every claim traces to a ticket, PR, or my own knowledge
- [ ] Risks have impact and a plan
- [ ] Nothing in it I'd regret being forwarded two levels up
