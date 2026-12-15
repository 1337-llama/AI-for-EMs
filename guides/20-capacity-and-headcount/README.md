# 20 · Capacity planning & headcount cases

Two questions every EM gets: "how much can your team take on?" and "why do you need more people?" Both need data and a clear argument. AI helps you analyze historical data and write the case, but it can't estimate your team's work for you.

## Capacity planning

### Workflow

1. **Pull history:** last 2-3 quarters of completed tickets, PR merge data, on-call/incident load, PTO.
2. **Measure the split:** roadmap vs KTLO vs interrupts vs on-call.
3. **Compute realistic throughput** from history, not hope.
4. **Plan** at a fraction of that (leave slack for the unknown).
5. **Revisit** as AI tooling changes throughput. Some teams report higher output with wider variance between engineers, and review becomes the new bottleneck.

### Prompts

```text
Here's an export of completed Jira issues for the last 2 quarters (key, type, labels,
epic, created, resolved, assignee role) and our on-call incident log. {{paste}}

Calculate: % of work by category (roadmap, KTLO, bugs, interrupts, security),
throughput per sprint (median and range), and how on-call weeks affect throughput.
Show the method. Don't compute per-person productivity.
```

```text
Given this historical capacity {{paste results}} and this candidate roadmap {{paste}},
what fits in the quarter at 70% of median throughput? What's the first thing to cut?
```

## Headcount case

### Template

```markdown
# Headcount request: {{role}}
**Ask:** {{N}} {{role}} by {{date}}

## Problem
{{What's not getting done; evidence: backlog, SLAs missed, on-call load, risk}}

## Impact of not hiring
{{Risk, revenue, customer, compliance, attrition}}

## Alternatives considered
{{Reprioritize, automate, contractor, borrow from another team, AI tooling}}

## What this hire does in their first 6 months

## Cost and timeline
```

### Prompts

```text
Draft a headcount case using the template above. Evidence: {{paste data}}. Org
priorities: {{paste}}. Make the strongest honest case. Include "use AI/automation
instead" as an alternative and explain fairly why it does or doesn't cover the gap.
```

```text
Red-team this headcount case as a finance partner and as a VP who must choose between
this and two other teams' requests. What would make you say no?
```

## Pitfalls

- Per-person productivity metrics. They're unfair and they backfire.
- Estimates from the model. It doesn't know your codebase.
- Headcount cases that ignore "could AI tooling or automation cover this?" Leadership will ask.

## Checklist

- [ ] Capacity from historical data, with KTLO and on-call included
- [ ] Plan leaves slack
- [ ] Headcount case shows evidence, impact, and real alternatives
