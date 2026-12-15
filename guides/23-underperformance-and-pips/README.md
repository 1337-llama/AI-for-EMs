# 23 · Underperformance & improvement plans

Addressing underperformance early and clearly is kind and necessary. It's also where mistakes have legal, ethical, and human consequences. **Involve HR early.** Use AI for structure, clarity, and preparation. Keep it far away from decisions.

## Hard rules

- **HR first.** Follow your company's process. Many require HR review before any written plan.
- **No AI decisions.** Not on whether someone is underperforming, whether to start a plan, or whether they passed.
- **Approved tools only, pseudonymized.** Remove health, leave, family, and protected characteristics entirely. If someone discloses a health issue, stop and talk to HR.
- **Deliver live.** Written plans follow a conversation; they never replace one.

## Workflow

1. **Notice early** and give clear feedback in 1:1s, with examples. Most problems end here.
2. **Look for causes:** unclear expectations, wrong role, personal circumstances, team issues, your own management.
3. **Document** specific, observable gaps against expectations.
4. **Talk to HR** before any formal plan.
5. **Write the plan** with clear, measurable, achievable goals and real support.
6. **Check in** weekly and document.

## Prompts

### Is my feedback specific?

```text
Here's feedback I gave in a 1:1 (pseudonymized): {{paste}}. Is it specific, tied to an
expectation, observable, and actionable? Would the person know exactly what to do
differently? Suggest a clearer version.
```

### Possible causes

```text
An engineer is missing {{expectation}} (details: {{non-identifying}}). Give me a list of
possible causes to explore, including ones about expectations, tools, team, and my
own management, and a non-leading question for each that I could ask in a 1:1.
```

### Improvement plan structure

```text
Help me structure an improvement plan draft for HR review. Gaps (observable, with
examples): {{paste}}. For each gap: the expectation, what success looks like in
{{N}} weeks (measurable), the support I'll provide, and check-in cadence. Neutral,
factual tone. No characterizations of the person.
```

### Language check

```text
Review this draft for language that is subjective, personal, or could be read as
biased or retaliatory. Quote each issue and suggest neutral, behavior-based wording.
```

### Rehearse the conversation

Use the role-play prompt in [1:1s & coaching](../07-one-on-ones-and-coaching/). Practice staying clear when the person gets upset or pushes back.

## Pitfalls

- Waiting too long, then surprising someone with a formal plan.
- Vague goals ("show more ownership") that can't be measured.
- Plans designed to fail. If the outcome is already decided, talk to HR about that honestly.
- Sensitive details in tools not approved for them.

## Checklist

- [ ] Clear feedback was given early, in person
- [ ] HR involved before any formal plan
- [ ] Goals specific, measurable, achievable, with support
- [ ] Data pseudonymized, approved tools only
- [ ] Every conversation delivered live
