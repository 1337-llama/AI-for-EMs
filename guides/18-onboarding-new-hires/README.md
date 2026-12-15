# 18 · Onboarding new hires

Good onboarding is one of the best returns on an EM's time, and one of the first things to slip when you're busy. AI helps you build a real 30/60/90 plan, generate up-to-date docs from the codebase, and give new hires a way to get answers without interrupting senior engineers all day.

## Workflow

1. **Before day one:** draft the 30/60/90 plan, pick a buddy, pick a first ticket.
2. **Docs:** generate or refresh the "how our system works" docs from the repo, and have an owner review them.
3. **First weeks:** a starter ticket that touches the main deploy path; regular check-ins.
4. **Feedback loop:** ask the new hire to fix every doc gap they hit. They're your best doc reviewers.

## Prompts

### 30/60/90 plan

```text
Draft a 30/60/90-day onboarding plan for a {{level}} {{role}} joining a team that
{{what the team does}}. Our systems: {{list}}. On-call: {{yes/no, when they join it}}.
For each phase: goals, concrete activities, people to meet (by role), and how we'll
know they're on track. Include security training and access requests in week 1.
Make the 90-day goal a real, shipped piece of work.
```

### Codebase tour (agentic tool, in the repo)

```text
Write an onboarding guide for this repository for a new engineer: what the system
does, a Mermaid diagram of main components, how to build/test/run locally, the
5 most important files to read first and why, common gotchas, and where tests live.
Reference real file paths. Mark anything you're unsure of. Don't include secrets,
internal hostnames, or names of people.
```

### Good first tickets

```text
Here's our backlog export. Suggest 5 tickets that would be good first tasks for a
new engineer: small, well-defined, touch the main code paths and the deploy
process, low risk. Explain why for each.
```

### Onboarding Q&A helper

Give the new hire a prompt (in an approved tool connected to your docs) like:

```text
I'm new on {{team}}. Answer using only our docs and code. Cite the file or doc for
every answer. If the docs don't cover it, say so and suggest who (by role) to ask.
```

And ask them to log every "docs didn't cover it" answer. That list is your doc backlog.

### Welcome message

```text
Write a short, warm welcome message for {{new hire}} joining #{{channel}}: their role,
what they'll work on first, their buddy, and one fun fact they shared. Under 80 words.
```

## Pitfalls

- Generated docs that are confidently wrong. Every generated doc needs an owner's review.
- Over-reliance: new hires who ask the AI instead of building relationships. Schedule the 1:1s with people anyway.
- Access sprawl. Request least-privilege access, especially on security teams.

## Checklist

- [ ] 30/60/90 plan shared on day one
- [ ] Docs generated from code and reviewed by an owner
- [ ] Buddy and first ticket assigned
- [ ] Doc gaps tracked and fixed
