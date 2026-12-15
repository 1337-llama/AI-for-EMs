# 32 · Metrics & data analysis

EMs are asked for numbers constantly: delivery, reliability, security posture, hiring, budget. You don't need to be a data analyst anymore. AI tools that can run code on a CSV (code-interpreter style tools, or an agentic coding tool) can clean, analyze, and chart data in minutes. The hard parts that remain yours: choosing the right metric, checking the method, and not misusing the result.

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

- [ ] Started from a question
- [ ] Math done in code, spot-checked
- [ ] Definitions written down
- [ ] Team-level, not individual surveillance
