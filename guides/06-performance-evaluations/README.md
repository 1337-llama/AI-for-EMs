# 06 · Performance evaluations

Evaluations are where AI can save the most time and do the most harm. Used well, it helps you organize a year of evidence, write specific feedback, and catch biased language. Used badly, it produces generic, inflated, or unfair reviews about real people's careers.

**Read [Security & privacy](../01-security-and-privacy/) first.** Check your company's HR policy on AI and employee data before you start.

## Ground rules

1. **AI never decides a rating, promotion, or compensation outcome.** You do, with calibration.
2. **Evidence only.** Every statement traces to something real: a PR, a doc, a project outcome, peer feedback, your notes.
3. **Pseudonymize** unless your tool is explicitly approved for HR data. Remove health, leave, and personal details entirely.
4. **You rewrite the final.** The employee should hear your voice and specifics, not template prose.

## Workflow

1. **Collect evidence all year.** Keep a running "brag doc" or notes file per report (you or they maintain it). This is the single biggest quality lever.
2. **Pull artifacts:** completed epics, notable PRs, design docs, incident roles, peer feedback, their self-review.
3. **Cluster** evidence against your company's competency framework (prompt 1).
4. **Find gaps:** where you have no evidence, ask peers or note it. Don't let AI fill it.
5. **Draft** strengths and growth areas (prompt 2).
6. **Bias and specificity check** (prompt 3).
7. **Rewrite** in your voice, calibrate, deliver live.

## Prompts

### 1. Cluster evidence against the framework

```text
Below is our competency framework for {{level}} and a list of evidence for
Engineer A from the past {{period}}. Map each piece of evidence to the competencies
it supports. Then list competencies with strong, thin, or no evidence. Don't
evaluate performance or suggest a rating.

Framework: {{paste}}
Evidence: {{paste bullet list with links/dates}}
```

### 2. Draft from evidence

```text
Using only the mapped evidence below, draft:
- 3 strengths, each with a specific example and its impact
- 2 growth areas, each with a specific observable behavior, why it matters at the
  next level, and one concrete suggestion
Write in second person, plain language, no superlatives. Don't add anything not in
the evidence. Mark weak claims with [needs evidence].
```

### 3. Bias and specificity check

```text
Review this performance review draft for:
- Vague or personality-based language ("not a team player", "abrasive", "lacks
  executive presence") — suggest behavior-based rewrites
- Gendered or coded words and uneven standards (e.g. "assertive" vs "aggressive")
- Feedback not tied to an expectation or observable behavior
- Claims without an example
- Mismatch between the tone of the narrative and the {{rating}}
List issues with the line quoted and a suggested fix. Don't rewrite the whole thing.
```

### 4. Summarize peer feedback

```text
Summarize this peer feedback into themes. For each theme, note how many peers
raised it and quote the most specific line. Keep disagreements visible; don't
average them away.
```

### 5. Promo packet review

```text
Here's a promotion packet for {{level}} → {{next level}} and our level
expectations. Where is the case strongest? Where would a calibration committee push
back? What evidence is missing? Don't judge readiness.
```

### 6. Help your reports write self-reviews

Share this prompt with your team so they can turn their brag docs into a self-review. Encourage them to edit heavily; a generic, AI-sounding self-review is itself a signal worth coaching.

```text
Here's my brag doc for the year and my level expectations. Help me write a
self-review that leads with impact, uses specific examples, and honestly names one
or two areas I'm working on. Ask me questions where my notes are thin.
```

## Pitfalls

- **Recency bias:** AI only knows what you paste. If you only paste Q4, the review is about Q4.
- **Inflation:** models default to glowing language. Every report sounds like a top performer.
- **Hallucinated examples:** a plausible project that never happened, in a document that affects pay.
- **Bias carry-over:** biased notes in, biased review out. The check in prompt 3 helps, not cures.
- **Uniform voice:** if all your reviews read alike, your team will notice.

## Checklist

- [ ] Data pseudonymized or tool approved for HR data
- [ ] Every claim has a real example
- [ ] Bias/specificity check done and fixed
- [ ] Rating decided by me and calibration, not the model
- [ ] Rewritten in my voice
- [ ] Delivered in a live conversation
