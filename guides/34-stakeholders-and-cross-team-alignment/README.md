# 34 · Stakeholders & cross-team alignment

Much of an EM's success depends on people outside the team: product, other engineering teams, security, legal, support, sales. AI helps you map stakeholders, prepare for negotiations, write cross-team proposals, and keep dependencies from becoming surprises.

## Workflow

1. **Map stakeholders** for each major project.
2. **Understand their goals** and what they need from you.
3. **Agree on dependencies** in writing, with dates and owners.
4. **Communicate** at the right cadence for each stakeholder.
5. **Resolve conflicts early**, with options, not complaints.

## Prompts

### Stakeholder map

```text
For project {{name}} (summary: {{paste}}), list likely stakeholders by role, what each
cares about, their influence, what they need from us, and the best update cadence and
format for each. Output a table. Flag stakeholders that are easy to forget (legal,
support, compliance, docs).
```

### Negotiation prep

```text
I need {{other team}} to {{ask}} by {{date}}. Their priorities: {{what I know}}. Help me
prepare: their likely objections, what they'd want in return, 3 options that work for
both teams, my walk-away point, and an opening message.
```

### Dependency agreement

```text
Draft a short dependency agreement between our team and {{team}}: what each team
delivers, interfaces/contracts, dates, owners, how we'll communicate changes, and
what happens if something slips.
```

### Cross-team RFC

```text
Turn this proposal into an RFC for other teams: problem, proposal, impact on each
team, alternatives, open questions, and how to give feedback by {{date}}. Neutral tone,
not a sales pitch.
```

### Conflict summary

```text
Two teams disagree about {{topic}}. Here are both positions {{paste}}. Summarize each
fairly, identify the real underlying conflict (goals, resources, ownership, timing),
and propose 3 resolution paths and who should decide.
```

## Pitfalls

- Agreements in Slack that nobody can find later. Write them down.
- Preparing for negotiations only from your side. Model theirs honestly.
- Over-communicating to everyone the same way.

## Checklist

- [ ] Stakeholder map for each major project
- [ ] Dependencies written down with owners and dates
- [ ] Conflicts raised early with options
