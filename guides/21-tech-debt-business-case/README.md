# 21 · Making the case for tech debt

Engineers know where the debt is. Leadership funds what it understands. The EM translates. AI helps you find and quantify debt in the codebase and the ticket history, and turn it into a business argument. AI-assisted coding can also create new debt quickly (duplicated code, unreviewed patterns), so it's worth watching.

## Workflow

1. **Inventory:** ask the team, then scan code and tickets for evidence.
2. **Quantify the cost:** incidents, bugs, slowed delivery, on-call pages, security exposure.
3. **Prioritize** by cost of delay and risk, not by how ugly the code is.
4. **Write the case** in business terms.
5. **Fund it** as a steady allocation (e.g. 15-20% per sprint) or as a named project.

## Prompts

### Find debt in the code (agentic tool, in the repo)

```text
Survey this repository for technical debt. Look for: outdated or vulnerable
dependencies, duplicated logic, modules with no tests, very large files or functions,
TODO/FIXME/HACK comments, deprecated APIs, and inconsistent patterns. Rank by likely
impact on reliability, security, and delivery speed. Cite files. Don't fix anything.
```

### Find debt in the ticket history

```text
Here are bugs and incidents from the last 6 months (summary, component, labels,
time spent). {{paste}} Which components produce the most bugs, incidents, and
interrupt work? Estimate the engineering time each component cost us. Show the method.
```

### Write the business case

```text
Write a one-page case for addressing {{debt item}}. Evidence: {{paste}}.
Frame it in terms leadership cares about: incidents and customer impact, delivery
speed on roadmap items that touch this area, security/compliance risk, and on-call
burden. Give options: fix now, fix incrementally, accept the risk. Recommend one.
No jargon.
```

### Debt register entry

```text
Turn this into a debt register row: item, area, impact (reliability/security/speed),
evidence, estimated effort (T-shirt size, to be confirmed by the team), cost of delay,
owner, decision.
```

## Pitfalls

- Arguments based on code aesthetics. Leadership hears "engineers want to rewrite things."
- AI effort estimates. Have the team size the work.
- Big-bang rewrites. Prefer incremental fixes tied to roadmap work.

## Checklist

- [ ] Debt tied to measurable cost (incidents, time, risk)
- [ ] Options include "accept the risk"
- [ ] Team sized the work
- [ ] Debt register kept current
