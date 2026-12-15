# 04 · One-pagers & decision docs

A one-pager gets a decision made or a project funded with the least reading. AI is useful at three points: structuring your thinking before you write, tightening the draft, and attacking it before your audience does.

## When to use it

- Pitching a project, tool, or headcount
- Proposing a process change
- Recording an architecture decision (ADR)
- Comparing options for a decision someone else will make

## One-pager template

```markdown
# {{Title: the decision or proposal, not the topic}}

**Ask:** {{what you want, from whom, by when}}

## Problem
{{What's wrong today, with evidence. Who feels it. Cost of doing nothing.}}

## Proposal
{{What you'll do. Scope in / out.}}

## Options considered
| Option | Pros | Cons | Cost |
|---|---|---|---|
| Do nothing | | | |
| {{A}} | | | |
| {{B (recommended)}} | | | |

## Risks & mitigations
{{Including security and privacy.}}

## Success measures
{{How we'll know it worked, and when we'll check.}}

## Timeline & people
{{Milestones, who's needed.}}
```

## Workflow

1. **Interview first.** Have the model interview you (prompt 1). This surfaces gaps before you write.
2. **Draft** into the template.
3. **Red-team** it as the toughest reader (prompt 3).
4. **Cut** to one page. If it doesn't fit, move detail to an appendix.
5. **Pre-socialize** with one or two stakeholders before the meeting.

## Prompts

### 1. Interview me

```text
I want to write a one-pager proposing {{idea}} to {{audience}}. Interview me
one question at a time to collect what you need for: problem, evidence, proposal,
options, risks, success measures, timeline. Push back if my answers are vague.
After about 8 questions, summarize what we have and what's still weak.
```

### 2. Draft from notes

```text
Using the template below and my answers, draft the one-pager. Lead with the ask.
Use plain language. Keep it under 500 words. Mark any claim that needs evidence
with [evidence?].
Template: {{paste}}
Notes: {{paste}}
```

### 3. Red-team it

```text
Act as {{a skeptical director / the finance partner / the security architect /
the team that loses headcount if this is approved}}. Read this proposal and give me
the 5 strongest objections, ranked. For each, tell me what evidence or change would
answer it.
```

### 4. Options table

```text
Given this problem {{paste}}, generate a fair comparison of these options:
{{options}}, including "do nothing". Columns: pros, cons, cost, risk, reversibility.
Don't pick one. Flag where you're guessing.
```

### 5. ADR from a discussion

```text
Turn this design discussion into an Architecture Decision Record with: title,
status, context, decision, consequences (positive and negative), alternatives
rejected and why. Only use what's in the discussion. {{paste thread}}
```

## Pitfalls

- Burying the ask in paragraph four.
- Options tables where the alternatives are straw men.
- AI-generated evidence. Every number needs a real source.
- Too polished: overly smooth prose can read as AI-written and lower trust. Keep your voice.

## Checklist

- [ ] Ask is in the first two lines
- [ ] "Do nothing" is an honest option
- [ ] Every number has a source
- [ ] Red-teamed by at least one simulated tough reader and one real person
- [ ] Fits on one page
