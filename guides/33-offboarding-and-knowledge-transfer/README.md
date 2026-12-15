# 33 · Offboarding & knowledge transfer

When someone leaves, changes teams, or goes on long leave, their knowledge often leaves with them. AI makes it practical to capture that knowledge fast: interview the person, mine their tickets, docs, and code ownership, and produce handoff docs the team will actually use.

## Workflow

1. **Map what they own:** services, code areas, runbooks, recurring tasks, relationships, on-call knowledge.
2. **Mine artifacts:** commits/PRs, tickets, docs, Slack threads they answered.
3. **Structured interview(s)** to capture what isn't written down.
4. **Generate handoff docs**, reviewed by the leaver and the receiver.
5. **Shadowing** period where possible.
6. **Access removal** on the right date (security teams: coordinate with IT/IAM).

## Prompts

### Ownership map

```text
Here's a list of PRs, tickets, and docs authored by Engineer A in the last year,
plus CODEOWNERS. {{paste}} Group them into areas of ownership. For each: what it is,
how recently they worked on it, who else has touched it (by role), and bus-factor risk.
```

### Knowledge interview

```text
Interview me as if I'm Engineer A leaving the team. For {{area}}, ask one question at
a time about: how it works, what breaks and how to fix it, undocumented gotchas,
recurring tasks, key contacts (by role), in-flight work, and decisions they'd make
differently. After 10-15 questions, produce a handoff doc.
```

(Run this with the departing engineer in the driver's seat, in an approved tool.)

### Handoff doc

```text
Turn these notes and artifacts into a handoff doc: overview, architecture summary,
runbook (common tasks and failures), open work with status, contacts by role, links.
Mark anything uncertain for the leaver to confirm.
```

### Team announcement

```text
Draft a short, warm message announcing Engineer A's departure to the team and
stakeholders, with who's covering what. No details about why they're leaving.
```

## Pitfalls

- Starting knowledge transfer in the last week. Start as soon as you know.
- Personal details or exit reasons in any document.
- Leaving access active. Coordinate with IT/IAM on day one of notice.

## Checklist

- [ ] Ownership mapped and new owners assigned
- [ ] Handoff docs reviewed by leaver and receiver
- [ ] Access removal scheduled
- [ ] Bus-factor risks addressed
