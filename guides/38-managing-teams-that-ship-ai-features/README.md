# 38 · Managing teams that ship AI features

More teams now build features on top of LLMs: summarization, agents, copilots, classification, search. Managing that work is different from managing traditional features. Outputs are probabilistic, quality needs evaluation sets rather than only unit tests, costs scale with usage, and the security risks are new. This guide is for EMs whose teams build with AI, not just use it.

## What's different

| Traditional feature | LLM feature |
|---|---|
| Deterministic, unit-testable | Probabilistic; needs evals on representative examples |
| Fixed infra cost | Per-request inference cost that grows with usage and prompt size |
| Known failure modes | Hallucination, prompt injection, drift when the model changes |
| Ship when tests pass | Ship when evals meet a quality bar, then monitor in production |

## Practices

1. **Define "good" first.** Write an eval set (50-200 real examples with expected outcomes or grading criteria) before building. No eval set, no ship decision.
2. **Evals in CI.** Run them on every prompt or model change, and track scores over time.
3. **Human review of samples** in production, regularly.
4. **Cost budget.** Estimate cost per request and per user; alert on spikes. Use caching and smaller models where they're good enough.
5. **Security review** using the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/): prompt injection, sensitive data disclosure, excessive agency, insecure output handling. See [Threat modeling](../26-threat-modeling/).
6. **Model change management.** Pin model versions; treat a model upgrade like a dependency upgrade, with evals.
7. **Fallbacks.** What happens when the model is slow, down, or wrong?
8. **User transparency.** Tell users when they're seeing AI output and give them a way to report problems.

## Prompts

### Eval set design

```text
We're building {{feature}} that {{does what}} for {{users}}. Help me design an eval set:
categories of inputs to cover (including edge cases and adversarial inputs), how many
examples per category, how to grade each (exact match, rubric, LLM-as-judge with
human spot checks), and the quality bar to ship.
```

### Launch readiness review

```text
Review this LLM feature's launch plan for gaps: evals and quality bar, cost estimate
and budget alerts, security review (OWASP LLM Top 10), privacy (what data goes to which
provider), fallbacks, monitoring, user feedback, and model version pinning. {{paste}}
```

### Cost estimate

```text
Estimate monthly inference cost for this feature: {{requests/day}}, average input
{{tokens}}, output {{tokens}}, model pricing {{paste current prices}}. Show the math,
then suggest 3 ways to reduce cost and their quality tradeoffs.
```

### Explaining AI quality to leadership

```text
Explain to non-technical leadership why our AI feature is "92% accurate on our eval
set" and what that means for users, what the 8% looks like, and how we're managing it.
Under 150 words.
```

## Pitfalls

- Shipping on vibes from a demo.
- No eval set, so every prompt change is a gamble.
- Agents with broad tool access reading untrusted input.
- Surprise bills from usage growth or long prompts.

## Checklist

- [ ] Eval set and quality bar defined before building
- [ ] Evals run on every prompt/model change
- [ ] Security review against OWASP LLM Top 10
- [ ] Cost budget and alerts
- [ ] Model versions pinned; fallbacks in place
