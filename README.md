# AI for Engineering Managers

A practical playbook for engineering managers who use AI for the *management* side of the job: planning, reporting, people, communication, and keeping a hand on the code without writing most of it.

Most AI material for engineers is about writing code faster. This repo is about everything else an EM does in a week: turning a vague ask into Jira epics, writing the status update your director actually reads, drafting a review that is fair and specific, softening a hard message without burying it, reviewing a PR in a codebase you don't know well, and building small tools (dashboards, Slack bots) that save you hours.

It was written from the seat of an engineering manager in **cybersecurity**, so it takes data handling seriously. The practices apply to any engineering team.

## How to use this repo

1. Read [Foundations](guides/00-foundations/) and [Security & privacy](guides/01-security-and-privacy/) first. Everything else builds on them.
2. Jump to the guide for the task in front of you. Each guide has the same shape:
   - **When to use it** and when not to
   - **Workflow**: the steps, in order
   - **Prompts**: copy, paste, fill the `{{placeholders}}`
   - **Pitfalls**: what goes wrong
   - **Checklist**: what to verify before anything leaves your hands
3. Adapt the prompts. They are starting points, not scripture.

Prompts are tool-agnostic. They work in Claude, ChatGPT, Gemini, Copilot, or whatever your company has approved. Where a workflow needs an agentic coding tool (for example Claude Code or Copilot agent mode) the guide says so.

## Topic index

### Start here
| # | Guide | What you get |
|---|---|---|
| 00 | [Foundations](guides/00-foundations/) | The habits that make every other guide work: context packs, the draft-critique-edit loop, verification |
| 01 | [Security & privacy](guides/01-security-and-privacy/) | What can and can't go into an AI tool, redaction, approved tools, agent permissions, prompt injection |

### Planning and execution
| # | Guide | What you get |
|---|---|---|
| 02 | [Jira planning](guides/02-jira-planning/) | Turning asks into epics and tickets, acceptance criteria, status hygiene, bulk edits, JQL |
| 13 | [Incidents & postmortems](guides/13-incidents-and-postmortems/) | Timelines, blameless postmortems, stakeholder updates during an incident |
| 14 | [Meetings & notes](guides/14-meetings-and-notes/) | Agendas, notes to decisions and action items, weekly self-review |

### Communication up and out
| # | Guide | What you get |
|---|---|---|
| 03 | [Reporting to your director](guides/03-reporting-to-your-director/) | Weekly status, risk flags, the "bottom line up front" format, skip-level prep |
| 04 | [One-pagers & decision docs](guides/04-one-pagers-and-decision-docs/) | One-pagers, proposals, ADRs, and having AI attack your own doc |
| 05 | [Hard messages & tone](guides/05-hard-messages-and-tone/) | Delivering bad news, saying no, de-escalating, without losing the message |

### People
| # | Guide | What you get |
|---|---|---|
| 06 | [Performance evaluations](guides/06-performance-evaluations/) | Evidence gathering, drafting, bias checks, promo packets |
| 07 | [1:1s & coaching](guides/07-one-on-ones-and-coaching/) | 1:1 prep, growth plans, practicing hard conversations with a role-play |
| 12 | [Hiring & interviewing](guides/12-hiring-and-interviewing/) | Job descriptions, interview loops, rubrics, debrief synthesis, and where AI must stay out |

### Technical oversight
| # | Guide | What you get |
|---|---|---|
| 08 | [PR review & learning code review](guides/08-pr-review-and-learning-code-review/) | Reviewing PRs in unfamiliar code, learning to review, team review health |
| 09 | [Sequence diagrams & architecture](guides/09-sequence-diagrams-and-architecture/) | Mermaid sequence diagrams from code, architecture overviews, verifying them |

### Building your own tools
| # | Guide | What you get |
|---|---|---|
| 10 | [Local dashboards](guides/10-local-dashboards/) | Small local apps that pull Jira/GitHub data into one view |
| 11 | [Slack bots](guides/11-slack-bots/) | Reminders, digests, and triage bots, built safely |

### Leading the change
| # | Guide | What you get |
|---|---|---|
| 15 | [Leading AI adoption on your team](guides/15-leading-ai-adoption/) | Team norms, an AI use policy, measuring impact honestly |

## Principles

These hold across every guide:

1. **You own the output.** AI drafts; you decide, edit, and sign. Nothing goes to a person with your name on it that you haven't read line by line.
2. **Evidence in, evidence out.** Feed real facts (tickets, PRs, notes). Never let the model fill gaps with plausible fiction, especially about people.
3. **Protect the data.** Know your company's approved tools and data classes. People data and security data are the two most sensitive things an EM touches. See [Security & privacy](guides/01-security-and-privacy/).
4. **Human words for human moments.** AI can help you prepare for a hard conversation. It should not have the conversation for you.
5. **Automate the toil, not the judgment.** Status rollups, ticket hygiene, and summaries are great targets. Ratings, hiring decisions, and prioritization calls are yours.

## Roadmap and contributing

V1 is a starting point. See [ROADMAP.md](ROADMAP.md) for topics queued for later versions and [CONTRIBUTING.md](CONTRIBUTING.md) for how to add a guide.

## Further reading

Sources that informed V1:

- [AI in the Engineering Manager Workflow: What Actually Helps, What Quietly Breaks](https://resources.rework.com/guides/engineering-manager-playbooks/ai-in-em-workflow) (Rework)
- [Best practices for AI-assisted performance evaluations](https://www.wga.com/news/best-practices-ai-assisted-performance-evaluations-how-managers-can-use-it-well-and-avoid-the-traps/)
- [How to use AI for annual job reviews while reducing bias risks](https://news.bloomberglaw.com/daily-labor-report/how-to-use-ai-for-annual-job-reviews-while-reducing-bias-risks) (Bloomberg Law)
- [How engineering managers can use GenAI](https://leaddev.com/management/how-engineering-managers-can-use-genai) (LeadDev)
- [8 AI workflows that fix engineering manager bottlenecks](https://www.augmentcode.com/guides/8-ai-workflows-that-actually-fix-engineering-manager-bottlenecks) (Augment Code)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
