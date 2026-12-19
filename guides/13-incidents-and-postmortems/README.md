# 13 · Incidents & postmortems

For any team that runs production systems, and especially security and platform teams, incidents are where an EM's communication matters most. AI can keep stakeholder updates flowing during an incident and turn a messy timeline into a clear, blameless postmortem afterward. Incident data is often **Restricted**: follow your incident response policy on which tools can see it.

## During an incident

The EM's job is usually communication and coordination, not debugging. AI helps by drafting updates from the incident channel so the responders don't have to.

### Stakeholder update

```text
Draft a stakeholder update for an ongoing incident. Audience: {{internal leadership /
customer support / customers}}. Facts so far: {{paste, redacted}}.
Format: what's happening (impact, in plain language), what we're doing, what
users should do (if anything), next update time. No speculation about cause, no
blame, no details that would help an attacker. Under 120 words.
```

### Timeline from the channel

```text
From this incident channel export, build a timeline: timestamp (UTC), event, who
(role, not name), source message. Separate facts from hypotheses. Flag gaps longer
than 30 minutes. {{paste}}
```

## After the incident: blameless postmortem

### Template

```markdown
# Postmortem: {{title}}
**Severity:** {{}} · **Duration:** {{}} · **Status:** draft

## Summary
{{3 sentences: what happened, impact, how it was resolved}}

## Impact
{{Who/what was affected, how much, for how long}}

## Timeline
{{key events, UTC}}

## Root cause and contributing factors
{{Systems and process, not people}}

## Detection
{{How we found out; how we could have found out sooner}}

## What went well / what didn't

## Action items
| Action | Type (prevent/detect/mitigate) | Owner | Ticket | Due |
```

### Draft the postmortem

```text
Using this timeline and notes, draft a blameless postmortem in the template below.
Focus on systems and process, not individuals. Use "5 whys" to go beyond the
immediate cause, but mark any causal claim not directly supported by the notes as
[hypothesis]. Propose action items, each specific and testable.
{{paste}}
```

### Blamelessness check

```text
Review this postmortem for blame: language that singles out individuals, implies
someone should have known better, or uses "human error" as a root cause. Suggest
systemic rewrites.
```

### Action items → Jira

```text
Turn these action items into Jira tickets with summary, description, acceptance
criteria, and label "postmortem-{{id}}". {{paste}}
```

### Trends across incidents

```text
Here are summaries of our last {{N}} postmortems. What contributing factors recur?
Which action items keep coming back? Where should we invest? {{paste}}
```

## Pitfalls

- Pasting live incident data, IOCs, or customer details into unapproved tools.
- AI-guessed root causes presented as fact.
- Action items like "be more careful" that can't be verified.
- Updates that sound calm but bury the customer impact.

## Checklist

- [ ] Incident data handled per IR policy
- [ ] Facts and hypotheses separated
- [ ] Blameless language
- [ ] Action items specific, owned, ticketed, and dated
