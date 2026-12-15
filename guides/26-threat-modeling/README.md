# 26 · Threat modeling with AI

Threat modeling is often skipped because it takes expert time. AI lowers the cost of a first draft: it can read a design doc or codebase, draw the data flow, and walk through STRIDE. The team then corrects, prioritizes, and decides. As an EM, your job is to make threat modeling routine, not heroic.

## When to use it

- New service, major feature, or new third-party integration
- Changes to auth, data storage, or trust boundaries
- Before a security review or pentest
- Adding an AI/LLM feature (see [Managing teams that ship AI features](../38-managing-teams-that-ship-ai-features/))

## Workflow

1. **Scope:** one system or feature. Gather the design doc, diagrams, and (with an agentic tool) the code.
2. **Data flow diagram:** components, data stores, external entities, trust boundaries (see [Sequence diagrams](../09-sequence-diagrams-and-architecture/)).
3. **Enumerate threats** with STRIDE per element.
4. **Workshop (45-60 min):** the team corrects the model's threats, adds missing ones, rates likelihood and impact.
5. **Mitigations** become tickets.
6. **Store** the threat model next to the code and update it when the design changes.

## Prompts

### Data flow and trust boundaries

```text
From this design doc {{paste}} (or this repository), produce a Mermaid data flow diagram
with: external entities, processes, data stores, data flows labeled with the data
type, and trust boundaries. List assumptions you made.
```

### STRIDE pass

```text
Using that data flow diagram, enumerate threats with STRIDE (Spoofing, Tampering,
Repudiation, Information disclosure, Denial of service, Elevation of privilege)
for each element and flow crossing a trust boundary. For each threat: description,
affected element, existing mitigation if visible in the design, suggested mitigation,
and a rough likelihood/impact. Be concrete to this system; skip generic threats
that don't apply. Mark uncertain items.
```

### Abuse cases

```text
Write 8 abuse cases for this feature from the point of view of: an external attacker,
a malicious insider, a compromised dependency, and a curious authenticated user.
For each, what would detect it?
```

### LLM feature threats

```text
This feature uses an LLM: {{describe inputs, tools it can call, data it can see,
where output goes}}. Map threats using the OWASP Top 10 for LLM Applications,
especially prompt injection, sensitive data disclosure, excessive agency, and
insecure output handling. Suggest mitigations.
```

### Mitigations to tickets

```text
Turn the agreed mitigations into Jira tickets with acceptance criteria and label
"threat-model-{{system}}".
```

## Pitfalls

- Generic threat lists ("SQL injection" for a system with no SQL). Ask for concreteness.
- Treating the AI output as the threat model. The workshop is where the value is.
- Threat models that are never updated.
- Pasting sensitive architecture into unapproved tools.

## Checklist

- [ ] DFD with trust boundaries reviewed by the team
- [ ] STRIDE threats corrected and rated by humans
- [ ] Mitigations ticketed
- [ ] Stored next to code, reviewed on design changes

## Further reading

- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
