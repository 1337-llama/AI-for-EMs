# 24 · Team health & burnout

Security and platform teams burn out quietly: pager load, alert fatigue, interrupts, and "hero" engineers who absorb everything. AI can help you spot overload in data you already have and run better pulse checks. It can't replace asking people how they're doing.

## Signals worth watching

| Signal | Source |
|---|---|
| Pages per on-call shift, out-of-hours pages | PagerDuty/Opsgenie export |
| Alert volume vs actionable alerts | SIEM/alerting data |
| Interrupt tickets per week | Jira labels |
| Work concentrated on one person (reviews, incidents) | GitHub/Jira |
| After-hours commits and messages (team-level only) | Git/Slack |
| PTO not taken | HR system |
| Pulse survey trends | Survey tool |

Look at **team-level patterns** and **concentration**, not individual monitoring. Surveillance destroys the trust you're trying to protect.

## Prompts

### On-call load analysis

```text
Here's our on-call export for the last quarter (shift, timestamp, alert name,
severity, acknowledged, resolved, actionable y/n). {{paste}} Calculate: pages per shift,
% out of hours, % actionable, top 10 noisiest alerts, and whether load is evenly
spread across the rotation. Suggest the 5 alerts most worth fixing or tuning.
```

### Concentration check

```text
Here are PR reviews and incident responders for the last 2 months, by role (Engineer A, B...).
Is work concentrated on one or two people? Where's our bus factor lowest?
```

### Pulse survey

```text
Write a 5-question anonymous pulse survey on workload, clarity, on-call, and
psychological safety. Mix 1-5 scales and one open question. Then write a short
message to the team explaining why I'm asking and what I'll do with it.
```

### Analyze results

```text
Summarize these anonymous pulse results and compare with last quarter. Themes,
changes, and representative quotes. Don't try to identify who wrote what.
```

### Burnout conversation

```text
I'm worried an engineer is burning out (signs: {{non-identifying}}). Give me 6 gentle,
open questions for a 1:1 and 5 concrete things I could take off their plate or change.
```

## Pitfalls

- Using activity data to judge individuals. Use it to find systemic overload.
- Surveys with no follow-up. Share results and one change you'll make.
- Trying to identify anonymous respondents.

## Checklist

- [ ] On-call and alert load reviewed quarterly
- [ ] Work concentration checked
- [ ] Pulse surveys followed by visible action
- [ ] No individual surveillance
