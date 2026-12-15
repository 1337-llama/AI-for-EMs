# 27 · Compliance, audits & security questionnaires

SOC 2, ISO 27001, FedRAMP, PCI, customer security questionnaires: the work is mostly finding evidence, writing control narratives, and answering the same 300 questions in slightly different words. It's a great fit for AI, with one rule: **every answer must be true and traceable**. An inaccurate questionnaire answer can become a contractual or legal problem.

## Workflow

1. **Build a knowledge base:** approved policies, past questionnaire answers (reviewed), control narratives, architecture summaries. Keep it current and versioned.
2. **Draft answers** from the knowledge base only, with citations.
3. **Human review** by the control owner for every answer.
4. **Feed back** approved answers into the knowledge base.
5. **Evidence collection:** automate pulling screenshots, configs, and reports where possible; have owners verify.

Dedicated trust-management platforms (for example Vanta, Drata, and similar tools) offer AI features for this. The prompts below work in any approved general-purpose tool too.

## Prompts

### Answer a questionnaire

```text
Answer these security questionnaire items using ONLY the knowledge base provided.
For each: answer (Yes/No/Partial/N/A), a 1-3 sentence explanation, and the source
document and section. If the knowledge base doesn't answer it, write "NEEDS OWNER"
and suggest which team owns it. Never guess or claim a control we haven't documented.

Knowledge base: {{attach}}
Questions: {{paste}}
```

### Control narrative

```text
Write a control narrative for {{control, e.g. "access reviews are performed quarterly"}}
based on this process description and evidence. {{paste}} Include: who, what, when,
how, and the evidence produced. Plain language an auditor can test. Flag gaps
between the process and the evidence.
```

### Evidence gap check

```text
Here's our control list and the evidence we've collected so far. {{paste}} For each control:
evidence complete, partial, or missing. For partial/missing, what exactly is needed
and from whom (by role)?
```

### Policy plain-language summary

```text
Summarize this security policy for engineers in under 200 words: what they must do,
what they must never do, and where to ask. {{paste}}
```

### Audit request triage

```text
Here's the auditor's request list. Group requests by owning team, flag duplicates of
evidence we've already provided, and draft a short request message to each owner.
```

## Pitfalls

- Answers that sound right but describe controls you don't have. This is the biggest risk.
- Stale knowledge bases. Date every entry and review quarterly.
- Over-sharing in questionnaire answers. Answer the question; don't volunteer architecture.

## Checklist

- [ ] Answers only from approved, current sources, with citations
- [ ] Control owner reviewed every answer
- [ ] "NEEDS OWNER" items resolved by humans
- [ ] Approved answers added back to the knowledge base
