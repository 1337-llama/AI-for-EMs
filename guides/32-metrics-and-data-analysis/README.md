# 32 · Metrics & data analysis

EMs are asked for numbers constantly: delivery, reliability, security posture, hiring, budget. You don't need to be a data analyst anymore. AI tools that can run code on a CSV (code-interpreter features in Claude, ChatGPT, or Gemini, or an agentic coding tool like Claude Code, Codex, or Gemini CLI) can clean, analyze, and chart data in minutes. The hard parts that remain yours: choosing the right metric, checking the method, and not misusing the result.

## What your director will actually ask for

Most director reporting boils down to **engineering signals from Jira and GitHub**, plus the narrative around them: wins and losses, risks, blockers, help needed, and people to praise. The full update format is in [Reporting to your director](../03-reporting-to-your-director/). This guide covers the numbers part.

A small, stable set of signals beats a big dashboard. Start with these and report them the same way every week, so trends mean something:

| Signal | Source | Definition (write yours down) |
|---|---|---|
| Throughput | Jira | Stories/bugs moved to Done in the period, grouped by epic |
| Cycle time | Jira | Median days from In Progress to Done |
| Carryover | Jira | Items in the sprint at start that weren't Done at end |
| Blocked work | Jira | Items in Blocked (or flagged) for more than {{N}} days |
| PRs merged | GitHub | Merged PRs across team repos in the period |
| PR time to first review | GitHub | Median hours from PR opened (ready for review) to first review |
| PR time to merge | GitHub | Median hours from opened to merged |

A sanitized example of what this looks like in an update:

```markdown
**Engineering signals** (2 weeks, Jira + GitHub)
- Throughput: 14 stories, 6 bugs (last period: 12 / 9). Most in the SSO and audit epics.
- Cycle time: 3.1 days median (last: 2.4). Driven by 4 SSO stories blocked on a vendor.
- PRs: 41 merged · first review 5h median (last: 7h) · merge 1.2 days median.
- Carryover: 4 items, all SSO.
```

Notice the pattern: number, comparison, and one clause of *why*. The why is your job, not the model's.

## Useful EM metrics

| Area | Metrics |
|---|---|
| Delivery | Cycle time, throughput, PR time to first review/merge, deployment frequency |
| Reliability | Change failure rate, MTTR, incidents by severity, SLO attainment |
| Security | Vulns within SLA, mean time to remediate, detection coverage, alert actionability |
| Team | On-call load, pulse survey trends, attrition, hiring funnel |
| Cost | Cloud spend by service, tool licenses, AI usage costs |

DORA metrics and the SPACE framework are good starting lenses. Prefer team-level trends over individual numbers.

## Workflow

1. **Question first:** "Is review slowing us down?" beats "show me metrics".
2. **Export** the data (CSV/JSON from Jira, GitHub, PagerDuty, cloud billing).
3. **Analyze** with a tool that runs code, so the math is real, not guessed.
4. **Check the method:** ask it to show the code and spot-check a few rows yourself.
5. **Chart** simply: one message per chart.
6. **Interpret** with context the data doesn't have.

## Prompts

### Weekly engineering signals

```text
Attached are a Jira export (CSV) and a GitHub merged-PR export (JSON) for {{date range}},
plus last period's numbers: {{paste}}. Using code, compute these signals exactly as
defined: {{paste your definitions table}}. Report each with last period's value and the
change. Flag any data quality issues (missing resolved dates, PRs without reviews, bots).
Team-level only; don't break anything down by person. Don't explain the changes; list
the 3 biggest changes so I can add the why.
```

### Analyze a CSV

```text
Here's a CSV export of {{data}}. Use code to analyze it (don't estimate in your head).
Question: {{question}}. First describe the columns and any data quality issues
(missing values, duplicates, odd dates). Then answer, show the code, and make one
clear chart. State any assumptions.
```

### Sanity check

```text
Pick 5 random rows and walk through how each contributed to the result, so I can
verify the calculation by hand.
```

### Explain a trend

```text
Cycle time rose 30% this month. Here's the data and a list of events (holidays,
incidents, team changes, releases). {{paste}} What are plausible explanations, and
what data would confirm or rule out each? Don't claim causation.
```

### Spreadsheet formulas

```text
In Google Sheets/Excel, write a formula that {{task}}. Columns: {{describe}}. Explain it.
```

### Metric definitions

```text
Write precise definitions for these metrics as our team will measure them: {{list}}.
Include: data source, start and end events, exclusions, and known gaming risks.
```

## Pitfalls

- AI doing arithmetic "in its head". Make it run code.
- Goodhart's law: once a metric becomes a target, people optimize the number.
- Individual productivity rankings. They're unfair and erode trust.
- Charts with no question behind them.

## Checklist

- [ ] Started from a question (or from the signals my director asks for)
- [ ] Same definitions as last period, so the trend is real
- [ ] Math done in code, spot-checked
- [ ] Definitions written down
- [ ] Team-level, not individual surveillance
