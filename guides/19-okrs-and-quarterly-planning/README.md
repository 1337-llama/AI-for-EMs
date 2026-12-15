# 19 · OKRs & quarterly planning

Quarterly planning is mostly writing and negotiating: turning company goals into team goals, picking what not to do, and explaining tradeoffs. AI is useful as a thinking partner, a critic of vague goals, and a drafter of roadmap narratives.

## Workflow

1. **Inputs:** company/org goals, last quarter's results, backlog, KTLO load, known commitments, team capacity.
2. **Draft objectives** that ladder up to org goals.
3. **Write key results** that are outcomes, measurable, and honest.
4. **Critique** each OKR (prompt 2).
5. **Cut:** list what you're explicitly *not* doing.
6. **Narrative:** a short doc that explains the plan to your director and team.
7. **Mid-quarter check-in** using the same data.

## Prompts

### 1. Draft OKRs

```text
Org goals for next quarter: {{paste}}. Our team owns {{scope}}. Last quarter's
results: {{paste}}. Capacity: {{N}} engineers, ~{{X}}% on KTLO/on-call.
Candidate work: {{paste list}}.

Propose 2-3 objectives that ladder to org goals, each with 2-4 key results.
Key results must be outcomes (not tasks), measurable, with a baseline and target.
Flag where we lack a baseline. Then list what we would NOT do under this plan.
```

### 2. Critique OKRs

```text
Critique these OKRs. For each KR: is it an outcome or an output? Measurable with
data we have? Could we hit it and still fail the objective? Is it sandbagged or
unrealistic? Suggest a sharper version.
```

### 3. Security-team OKRs

```text
Suggest outcome-based KRs for a security engineering team focused on {{area: detection,
appsec, vuln management, cloud security}}. Prefer measures like mean time to remediate,
coverage of critical assets, % of critical vulns within SLA, detection coverage of
priority techniques, or reduction in a risk, over counts of tools deployed.
```

### 4. Roadmap narrative

```text
Turn this plan into a one-page narrative for my director and team: where we are,
what we'll achieve this quarter and why it matters, what we're not doing and why,
key risks, and what we need. Plain language, no OKR jargon.
```

### 5. Mid-quarter check

```text
Here are our OKRs and current data. For each KR: on track / at risk / off track,
with the reason. What should we drop or change? What should I tell my director?
```

## Pitfalls

- Task lists dressed as key results ("ship feature X").
- AI-invented baselines. Every number needs a real source.
- Too many objectives. Three is plenty.
- Ignoring KTLO and on-call. Plans that assume 100% project time always slip.

## Checklist

- [ ] Each objective ladders to an org goal
- [ ] KRs are outcomes with real baselines
- [ ] "Not doing" list written and shared
- [ ] Capacity accounts for KTLO and on-call
