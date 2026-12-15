# 36 · Recognition & kudos

Specific, timely recognition is one of the cheapest and most effective things a manager can do, and one of the easiest to forget. AI helps you notice what deserves recognition and write it specifically. It should never make recognition generic.

## What good recognition looks like

- **Specific:** what they did, not "great job".
- **Impact:** why it mattered, to whom.
- **Timely:** within days, not at review time.
- **Fair:** not only the most visible people or work. Glue work (reviews, docs, mentoring, on-call) counts.

## Workflow

1. Each week, scan completed work, incidents, reviews, and Slack for things worth recognizing.
2. Write short, specific kudos.
3. Deliver in the right place: public channel, 1:1, or to their manager's manager. Ask people what they prefer.
4. Log it. Your evidence for [performance evaluations](../06-performance-evaluations/) builds itself.

## Prompts

### Weekly recognition sweep

```text
Here's what my team completed this week (tickets, merged PRs, incident roles, reviews
given, docs written). {{paste}} Suggest 3-5 things worth recognizing, including at least
one piece of less-visible "glue work". For each, say what was done and the impact.
```

### Write specific kudos

```text
Turn this into a 2-3 sentence kudos message for #{{channel}}: {{what happened}}. Name
the specific action and its impact. Warm, not over the top, no exclamation-mark
overload. Sound like a person, not a greeting card.
```

### Team-level accomplishments report

```text
From completed Jira epics for the last 30 days, write a team accomplishments summary
for leadership, with credit to specific contributors for specific work. {{paste}}
```

### Fairness check

```text
Here's my log of recognition for the last quarter (by role, not name). Is it spread
fairly across the team? Who hasn't been recognized? What kinds of work am I missing?
```

## Pitfalls

- Templated kudos that all sound the same. People notice.
- Recognizing only shipped features, never reviews, on-call, or mentoring.
- Public praise for someone who prefers private recognition.

## Checklist

- [ ] Weekly sweep
- [ ] Specific action and impact in every message
- [ ] Glue work recognized
- [ ] Recognition logged and checked for fairness
