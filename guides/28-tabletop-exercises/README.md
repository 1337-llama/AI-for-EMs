# 28 · Tabletop exercises

Tabletop exercises test your incident response before a real incident does. They're often run rarely because writing a good scenario is expensive, so scenarios get stale and teams already know the answers. AI makes it cheap to generate fresh, realistic scenarios tailored to your environment, and to adapt injects to the team's decisions in real time.

## Workflow

1. **Pick the objective:** e.g. test escalation to legal, test the ransomware runbook, practice customer comms, test a new on-call rotation.
2. **Give context:** your systems, cloud, critical assets, playbooks, compliance obligations, team structure. Generic scenarios produce generic lessons.
3. **Generate** the scenario and a set of injects (prompt 1).
4. **Facilitator review:** a person checks realism, fixes errors, and removes anything that leaks answers.
5. **Run it** (60-90 min). Optionally generate injects live based on decisions.
6. **Log** decisions and timing.
7. **After-action report** and tickets.

## Prompts

### 1. Scenario and injects

```text
Design a {{90}}-minute tabletop exercise for a {{team description}}.
Objective: {{objective}}. Environment: {{generic description of stack, cloud, critical
assets, SaaS}}. Playbooks we have: {{list}}. Compliance obligations: {{e.g. breach
notification timelines}}.

Produce: a starting scenario (realistic for our environment), 6-8 timed injects that
escalate, the decisions each inject forces, who should be involved, and what "good"
looks like for each. Include at least one inject about communication or escalation
friction, not just technical response. Avoid well-known public incident scripts.
```

### 2. Live inject

```text
The team just decided: {{decisions so far, in order}}. Given the scenario and their
actions, generate the next inject that realistically follows from what they did
(including consequences of anything missed). Keep it consistent with earlier injects.
```

### 3. After-action report

```text
From this exercise log (injects, decisions, timestamps, notes), write an after-action
report: summary, what went well, gaps (people, process, technology), timing of key
decisions vs targets, and recommended action items with suggested owners by role.
Blameless.
```

### 4. Executive tabletop

```text
Adapt this scenario for an executive tabletop (45 minutes, non-technical): focus on
decisions about customer notification, legal, PR, business continuity, and ransom
policy. 5 injects.
```

## Pitfalls

- Generic scenarios that don't match your stack. Feed real (redacted) context.
- AI-ranked "right answers" taken as truth. Often there's no ground truth; the facilitator judges.
- Losing coherence: later injects that ignore earlier decisions. Always pass the decision log forward.
- Only technical injects. Real incidents fail on communication and escalation.

## Checklist

- [ ] Objective defined
- [ ] Scenario tailored to our environment and reviewed by a facilitator
- [ ] Decisions and timings logged
- [ ] After-action items ticketed

## Further reading

- [Why most tabletop exercises fail and what an AI version has to get right](https://stackoverflow.blog/2026/12/07/why-most-tabletop-exercises-fail-and-what-an-ai-version-has-to-get-right/) (Stack Overflow)
- [Leveraging generative AI for tabletop exercise development](https://www.cisecurity.org/insights/white-papers/leveraging-generative-artificial-intelligence-for-tabletop-exercise-development) (CIS)
- [Using LLMs for tabletop exercises within the security domain](https://arxiv.org/abs/2403.01626) (arXiv)
