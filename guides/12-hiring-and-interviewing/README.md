# 12 · Hiring & interviewing

AI helps with the writing-heavy parts of hiring: job descriptions, interview questions, rubrics, and debrief notes. It must stay out of judging candidates. Automated screening and scoring of candidates carries real legal and bias risk, and is regulated in some places (for example, New York City's law on automated employment decision tools and the EU AI Act's treatment of hiring systems as high-risk). Check with your recruiting and legal partners.

## Where AI helps

- Writing and de-biasing job descriptions
- Designing an interview loop that covers the competencies you need
- Writing structured questions and scoring rubrics
- Preparing interviewers
- Organizing your own debrief notes

## Where AI stays out

- Screening or ranking résumés
- Scoring candidates or recommending hire/no-hire
- Analyzing recordings of interviews unless your company has an approved, disclosed process
- Pasting candidate personal data into unapproved tools

## Prompts

### Job description

```text
Write a job description for a {{level}} {{role}} on a {{domain, e.g. cloud detection
and response}} team. What they'll do in the first 6 months: {{bullets}}. Must-haves:
{{max 5}}. Nice-to-haves: {{max 3}}.
Use inclusive, plain language. Avoid inflated requirements, jargon like "rockstar"
or "ninja", and years-of-experience requirements unless essential. Keep the
must-have list short; long lists discourage qualified applicants.
```

### De-bias an existing JD

```text
Review this job description for gendered or exclusionary language, unnecessary
requirements, and unclear expectations. Quote each issue and suggest a fix. {{paste}}
```

### Interview loop design

```text
Design an interview loop for {{role}} at {{level}}. Competencies we need: {{list}}.
Constraints: {{N}} interviews of {{M}} minutes. For each interview, give: the
competencies it covers, the format, and why. Make sure each competency is covered
at least once and no more than twice.
```

### Questions and rubric

```text
For the competency "{{e.g. incident response judgment}}" at {{level}}, write:
- 2 behavioral questions ("tell me about a time...") with follow-up probes
- 1 scenario question relevant to {{domain}}
- A rubric with concrete signals for strong / meets / weak
Questions must be job-related and asked identically of every candidate.
```

### Interviewer prep

```text
Write a one-page brief for interviewers on this loop: their focus area, the
questions, the rubric, what not to ask (illegal or irrelevant topics), and how to
write feedback (evidence first, then rating).
```

### Clean up your own notes

```text
Here are my raw interview notes (candidate referred to as Candidate X, no personal
details). Organize them into evidence per competency in our rubric. Quote what the
candidate said or did. Don't add evaluations or a recommendation.
```

## Pitfalls

- Vendor tools that quietly score candidates. Ask what any hiring tool does with AI.
- Generic questions that every candidate has rehearsed with AI. Use scenarios from your real domain.
- Candidates using AI in interviews. Decide your policy, tell candidates up front, and design questions that reward reasoning out loud.

## Checklist

- [ ] No AI screening, scoring, or recommendations on candidates
- [ ] JD reviewed for bias and inflated requirements
- [ ] Every competency has a structured question and rubric
- [ ] Candidate data only in approved tools
- [ ] Recruiting/legal know which AI tools are used in the process
