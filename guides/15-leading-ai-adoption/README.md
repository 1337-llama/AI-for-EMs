# 15 · Leading AI adoption on your team

Beyond your own use, you're responsible for how your team uses AI: what's allowed, what good looks like, how to learn together, and how to tell whether it's helping. Teams adopt best when the manager models it, sets clear guardrails, and measures honestly.

## 1. Set team norms

Write a short team agreement and revisit it quarterly. A starting point:

```markdown
# How we use AI on {{team}}

- **Approved tools:** {{list}}, used through company accounts only.
- **Data:** no secrets, customer data, vuln details, or people data in tools not
  approved for them. When in doubt, ask.
- **Ownership:** you own what you ship, whoever (or whatever) wrote it. AI-written code
  gets the same review as human-written code.
- **Disclosure:** mention significant AI use in PR descriptions (e.g. "tests generated
  with {{tool}}, reviewed by me").
- **Sensitive areas:** auth, crypto, secrets, permissions, and data deletion changes
  require review by {{qualified reviewer}} regardless of how they were written.
- **Voice:** anything sent under your name should sound like you. Build a
  [voice skill](../39-writing-in-your-own-voice/) rather than shipping generic AI text.
- **Learning:** share a prompt or workflow that worked in #{{channel}} or our repo.
```

## 2. Help people learn

- **Demo days:** 15 minutes in a team meeting where someone shows a real workflow.
- **Shared prompt library:** a folder in your team repo (or fork this one).
- **Pairing:** pair enthusiasts with skeptics on a real task.
- **Psychological safety:** make it fine to say "this didn't help" or "I don't want to use it for this."
- **Watch for skill atrophy** in early-career engineers: make sure they still build fundamentals and can explain code they submit.

## 3. Measure honestly

Avoid vanity metrics (lines of AI code, prompts sent). Look at outcomes and side effects:

| Look at | Why |
|---|---|
| Cycle time and time to first review | Is work flowing faster? |
| PR size and review load | AI can inflate PR size and overload reviewers |
| Change failure rate, incidents, escaped bugs | Is quality holding? |
| Team sentiment (short survey) | Is it reducing toil or adding stress? |
| Time spent on toil (manager and team) | The real goal |

Compare before/after over a quarter, not a week. Survey frameworks like DORA and SPACE are useful lenses.

## 4. Policy partners

Work with security, legal, and procurement rather than around them. Whatever your domain, you can help shape a policy that is safe and still useful: approved tools for each data class, connector scopes, logging, usage quotas, and a fast path to evaluate new tools. If your policy is already permissive, your job shifts to team norms and spending tokens where they pay off.

## Prompts

### Draft team norms

```text
Draft an AI usage agreement for a {{size}}-person {{domain}} engineering team. Our
company-approved tools: {{list}}. Our sensitive data: {{types}}. Keep it under one page,
practical, and non-preachy. Include ownership, data handling, review, disclosure,
and learning.
```

### Adoption survey

```text
Write a 6-question anonymous survey to understand how my team uses AI, where it
helps, where it gets in the way, and concerns about it. Mix scale and open questions.
```

### Analyze survey results

```text
Summarize these anonymous survey responses into themes, with counts and
representative quotes. Separate what's working, what's not, and requests.
```

## Checklist

- [ ] Team norms written and agreed
- [ ] Regular, low-pressure sharing of workflows
- [ ] Measuring outcomes and quality, not usage
- [ ] Security/legal involved in tool choices
