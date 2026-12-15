# 30 · Vendor & AI tool evaluation

EMs regularly evaluate tools: a new scanner, an observability platform, an on-call tool, and now a stream of AI products. AI helps build requirements, compare options fairly, and write the procurement case. For AI tools specifically, a security-minded review matters: where data goes, what the tool can do on your behalf, and how it fails.

## Workflow

1. **Problem and requirements** before looking at vendors.
2. **Shortlist** 2-4 options plus "build" and "do nothing".
3. **Score** against weighted requirements with real trials, not marketing.
4. **Security and privacy review** (with your security team).
5. **Write the case** with total cost of ownership.

## Prompts

### Requirements

```text
We need a tool to {{problem}}. Our context: {{team size, stack, constraints, compliance}}.
Draft requirements as must-have / should-have / nice-to-have, including security,
integration, admin, cost, and exit (data export, lock-in). Keep must-haves to what
would truly disqualify a vendor.
```

### Comparison matrix

```text
Build a comparison matrix for {{vendors}} against these weighted requirements.
Use only the trial notes and docs I provide; mark "unknown" rather than guessing.
{{paste}} Then list questions to ask each vendor to fill the unknowns.
```

### AI tool security review

```text
Draft a security review questionnaire for an AI tool vendor covering: data retention
and training on customer data, data residency, subprocessors, SSO/SCIM, audit logs,
admin controls over connectors and permissions, what actions the tool can take
(read/write/execute), prompt injection defenses, model providers used, incident
notification, certifications, and data deletion on exit.
```

### Agent permissions review

```text
This AI tool connects to {{systems}} with these scopes: {{list}}. What's the worst a
prompt injection or compromised account could do with these permissions? What's the
minimum set of scopes for our use case?
```

### Total cost

```text
Estimate total cost of ownership for {{option}} over 3 years: licenses, usage-based
costs (for AI tools: tokens/seats and expected growth), implementation, admin time,
training, and migration out. Show assumptions so I can correct them.
```

## Pitfalls

- Choosing on demo polish. Run a real trial on your data (in a sandbox).
- AI tools with broad write access and no audit log.
- Usage-based AI pricing that grows faster than expected.
- Single-vendor dependency for critical workflows.

## Checklist

- [ ] Requirements written before demos
- [ ] Trial on real use cases
- [ ] Security review completed (data, permissions, logs, exit)
- [ ] TCO with assumptions
