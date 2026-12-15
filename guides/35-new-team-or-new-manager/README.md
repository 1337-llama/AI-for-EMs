# 35 · Taking over a team (or becoming a manager)

Your first 90 days with a new team, whether as a first-time EM or an experienced one inheriting a team, set the tone for everything after. The job is mostly listening and learning fast. AI helps you get up to speed on systems and history quickly, structure your listening tour, and synthesize what you hear.

## Workflow

1. **Before day one:** read everything available (docs, roadmaps, past postmortems, last quarter's updates). Have AI summarize the history.
2. **Listening tour:** 1:1s with every report, peers, your manager, key stakeholders. Same core questions for everyone.
3. **Systems:** get architecture overviews and diagrams (see [Sequence diagrams](../09-sequence-diagrams-and-architecture/)).
4. **Synthesize** themes at around day 30.
5. **Share back** what you heard and your early priorities.
6. **First changes** at day 60-90, small and visible.

## Prompts

### History summary

```text
Here are the last {{N}} months of status updates, postmortems, and planning docs for
the team I'm taking over. {{paste}} Summarize: what the team owns, major events,
recurring problems, commitments in flight, and open questions I should ask.
```

### Listening tour questions

```text
Give me a set of 8 listening-tour questions for {{audience: my reports / peers /
stakeholders / my manager}} as a new manager of a {{domain}} team. Open-ended, about
what's working, what's not, what they'd change, and what they need from me.
```

### Synthesize the tour

```text
Here are my notes from {{N}} listening-tour conversations (pseudonymized). Group into
themes with how many people raised each, quote representative lines, and separate
quick wins from long-term issues. Note where groups disagree.
```

### First-90-days plan

```text
Draft a 30/60/90 plan for me as the new EM of {{team}}. Context: {{paste}}. Days 1-30
focused on learning and relationships, 31-60 on diagnosis and early wins, 61-90 on a
plan. Include what I'll share with the team at each stage.
```

### First-time manager coaching

```text
I'm a new engineering manager, promoted from the team I'm now managing. Give me the
10 most common mistakes in this situation and how to avoid each, especially around
former peers, code ownership, and delegation.
```

## Pitfalls

- Changing things before you understand them.
- Treating AI summaries of history as the full story. People remember things docs don't.
- Doing all the technical work yourself because it's comfortable.

## Checklist

- [ ] History summarized and questions listed
- [ ] Listening tour completed with consistent questions
- [ ] Themes shared back with the team
- [ ] First changes small and explained
