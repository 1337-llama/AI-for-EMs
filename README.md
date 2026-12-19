# AI for Engineering Managers

A practical playbook for engineering managers in software and IT who use AI for the *management* side of the job: planning, reporting, people, communication, and keeping a hand on the code without writing most of it.

Most AI material for engineers is about writing code faster. This repo is about everything else an EM does in a week: turning a vague ask into Jira epics, writing the status update your director actually reads, drafting a review that is fair and specific, softening a hard message without burying it, reviewing a PR in a codebase you don't know well, and building small tools (dashboards, Slack bots) that save you hours.

It's written for **any EM in the software or IT industry**: product engineering, platform, infrastructure, data, IT, or security. The author manages a security team, so the playbook takes data handling seriously and includes a [security leadership](#security-leadership) section, but security is one section, not the theme. Everything else applies to any engineering team.

## How to use this repo

1. Read [Foundations](guides/00-foundations/), [Security & privacy](guides/01-security-and-privacy/), and [Writing in your own voice](guides/39-writing-in-your-own-voice/) first. Everything else builds on them.
2. Jump to the guide for the task in front of you. Each guide has the same shape:
   - **When to use it** and when not to
   - **Workflow**: the steps, in order
   - **Prompts**: copy, paste, fill the `{{placeholders}}`
   - **Pitfalls**: what goes wrong
   - **Checklist**: what to verify before anything leaves your hands
3. Adapt the prompts. They are starting points, not scripture.
4. Just need a prompt? Every prompt from every guide is also in [`prompts/`](prompts/), one file per guide, ready to copy.

### Tools

The prompts are tool-neutral. The workflows were built and tested with:

- **General assistants:** Claude, ChatGPT/Codex, and Gemini
- **Agentic coding tools:** Claude Code, Codex, and Gemini CLI, for anything that reads a repo, runs code on data, or builds a dashboard or bot
- **AI inside the apps you already use:** Slack AI, Atlassian Rovo (Jira and Confluence), and Notion AI. These are often the fastest option for summaries, recaps, and search, because the data is already there.

Where a guide needs a specific kind of tool, it says so.

### Check your company's AI policy first

AI policies vary widely. Some companies allow almost any model for almost any work, with token quotas as the main limit. Others approve one tool for a narrow set of data. The guides assume you know which tools are approved for which data, and they still hold you to careful handling of people data, secrets, and security data even where the policy is permissive. See [Security & privacy](guides/01-security-and-privacy/).

## Topic index

### Start here
| # | Guide | What you get |
|---|---|---|
| 00 | [Foundations](guides/00-foundations/) | Context packs, the draft-critique-edit loop, verification |
| 01 | [Security & privacy](guides/01-security-and-privacy/) | What can go into an AI tool, redaction, agent permissions, prompt injection |
| 39 | [Writing in your own voice](guides/39-writing-in-your-own-voice/) | A personal voice skill built from your own Slack messages, so drafts need light edits, not rewrites |
| 16 | [Your manager operating system](guides/16-manager-operating-system/) | A private repo of notes plus `/morning`, `/prep`, `/evening`, `/retro` commands |
| 17 | [Request triage & daily briefing](guides/17-triage-and-daily-briefing/) | Sweep Slack, email and Jira into a short, prioritized daily brief |

### Planning and execution
| # | Guide | What you get |
|---|---|---|
| 02 | [Jira planning](guides/02-jira-planning/) | Epics, tickets, acceptance criteria, bulk edits, JQL, Jira Cloud vs Data Center, Rovo |
| 19 | [OKRs & quarterly planning](guides/19-okrs-and-quarterly-planning/) | Outcome-based OKRs, "not doing" lists, roadmap narratives |
| 20 | [Capacity & headcount](guides/20-capacity-and-headcount/) | Capacity from historical data, headcount cases |
| 21 | [Making the case for tech debt](guides/21-tech-debt-business-case/) | Finding debt, quantifying it, and selling it to leadership |
| 13 | [Incidents & postmortems](guides/13-incidents-and-postmortems/) | Stakeholder updates, timelines, blameless postmortems |
| 14 | [Meetings & notes](guides/14-meetings-and-notes/) | Agendas, notes to decisions and actions, weekly self-review |
| 32 | [Metrics & data analysis](guides/32-metrics-and-data-analysis/) | Weekly engineering signals from Jira and GitHub, analysis in code, avoiding misuse |

### Communication up and out
| # | Guide | What you get |
|---|---|---|
| 03 | [Reporting to your director](guides/03-reporting-to-your-director/) | Engineering signals, wins and losses, risks, blockers, asks, and shout-outs in one BLUF update |
| 04 | [One-pagers & decision docs](guides/04-one-pagers-and-decision-docs/) | One-pagers, ADRs, red-teaming your own doc |
| 05 | [Hard messages & tone](guides/05-hard-messages-and-tone/) | Bad news, saying no, de-escalating, without losing the message |
| 29 | [Presentations & all-hands](guides/29-presentations-and-all-hands/) | Storylines, decks, Q&A rehearsal, demo scripts |
| 34 | [Stakeholders & cross-team alignment](guides/34-stakeholders-and-cross-team-alignment/) | Stakeholder maps, negotiation prep, dependency agreements, RFCs |
| 37 | [Release notes & customer comms](guides/37-release-notes-and-customer-comms/) | Changelogs, customer notes, security advisories, deprecations |

### People
| # | Guide | What you get |
|---|---|---|
| 06 | [Performance evaluations](guides/06-performance-evaluations/) | Evidence gathering, drafting, bias checks |
| 07 | [1:1s & coaching](guides/07-one-on-ones-and-coaching/) | 1:1 prep, growth plans, role-playing hard conversations |
| 12 | [Hiring & interviewing](guides/12-hiring-and-interviewing/) | JDs, loops, rubrics, and where AI must stay out |
| 18 | [Onboarding new hires](guides/18-onboarding-new-hires/) | 30/60/90 plans, codebase tours, good first tickets |
| 22 | [Career growth & promotions](guides/22-career-growth-and-promotions/) | Gap maps, stretch work, promotion cases, career ladders |
| 23 | [Underperformance & improvement plans](guides/23-underperformance-and-pips/) | Early clear feedback, HR-first plans, language checks |
| 24 | [Team health & burnout](guides/24-team-health-and-burnout/) | On-call load, work concentration, pulse surveys |
| 31 | [Mentoring in the AI era](guides/31-mentoring-in-the-ai-era/) | Keeping juniors learning, "explain your PR", tutor-mode prompts |
| 33 | [Offboarding & knowledge transfer](guides/33-offboarding-and-knowledge-transfer/) | Ownership maps, knowledge interviews, handoff docs |
| 35 | [Taking over a team](guides/35-new-team-or-new-manager/) | Listening tours, history summaries, first 90 days |
| 36 | [Recognition & kudos](guides/36-recognition-and-kudos/) | Weekly recognition sweeps, specific kudos, fairness checks |

### Technical oversight
| # | Guide | What you get |
|---|---|---|
| 08 | [PR review & learning code review](guides/08-pr-review-and-learning-code-review/) | Reviewing unfamiliar code, a 30-day learning plan, review health |
| 09 | [Sequence diagrams & architecture](guides/09-sequence-diagrams-and-architecture/) | Mermaid diagrams from code, and verifying them |
| 38 | [Managing teams that ship AI features](guides/38-managing-teams-that-ship-ai-features/) | Eval sets, cost budgets, LLM security, model change management |

### Security leadership

For security EMs, and for any EM whose team owns services that get scanned, audited, or attacked.

| # | Guide | What you get |
|---|---|---|
| 25 | [Vulnerability management & risk reporting](guides/25-vulnerability-management-reporting/) | Grouping findings, SLA reports, exec risk summaries |
| 26 | [Threat modeling](guides/26-threat-modeling/) | Data flow diagrams, STRIDE passes, abuse cases, LLM threats |
| 27 | [Compliance, audits & questionnaires](guides/27-compliance-audits-and-questionnaires/) | Cited questionnaire answers, control narratives, evidence gaps |
| 28 | [Tabletop exercises](guides/28-tabletop-exercises/) | Tailored scenarios, live injects, after-action reports |

### Building your own tools
| # | Guide | What you get |
|---|---|---|
| 10 | [Local dashboards](guides/10-local-dashboards/) | Small local apps that pull Jira/GitHub data into one view |
| 11 | [Slack bots](guides/11-slack-bots/) | Reminders, digests, and triage bots, built safely |
| 30 | [Vendor & AI tool evaluation](guides/30-vendor-and-ai-tool-evaluation/) | Requirements, comparisons, AI vendor security reviews, TCO |

### Leading the change
| # | Guide | What you get |
|---|---|---|
| 15 | [Leading AI adoption on your team](guides/15-leading-ai-adoption/) | Team norms, an AI use policy, measuring impact honestly |

## Principles

These hold across every guide:

1. **You own the output.** AI drafts; you decide, edit, and sign. Nothing goes to a person with your name on it that you haven't read line by line.
2. **Sound like yourself.** Teach the AI your voice once, so what you send reads like you wrote it. Generic AI text costs you trust and editing time.
3. **Evidence in, evidence out.** Feed real facts (tickets, PRs, notes). Never let the model fill gaps with plausible fiction, especially about people.
4. **Protect the data.** Know your company's approved tools and data classes; policies differ a lot between companies. People data and security data are the two most sensitive things an EM touches. See [Security & privacy](guides/01-security-and-privacy/).
5. **Human words for human moments.** AI can help you prepare for a hard conversation. It should not have the conversation for you.
6. **Automate the toil, not the judgment.** Status rollups, ticket hygiene, and summaries are great targets. Ratings, hiring decisions, and prioritization calls are yours.

## Roadmap and contributing

See [ROADMAP.md](ROADMAP.md) for topics queued for later versions and [CONTRIBUTING.md](CONTRIBUTING.md) for how to add a guide.

## License

The guides and other written content are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt them for any purpose, including commercially, as long as you give credit and link back to this repo.

Code snippets, prompts meant to be copied, and any future code examples are also available under the [MIT License](https://opensource.org/license/mit), so you can drop them into your own scripts, bots, and tools under the more permissive terms developers expect.

## Further reading

Sources that informed this playbook:

- [AI in the Engineering Manager Workflow: What Actually Helps, What Quietly Breaks](https://resources.rework.com/guides/engineering-manager-playbooks/ai-in-em-workflow) (Rework)
- [Best practices for AI-assisted performance evaluations](https://www.wga.com/news/best-practices-ai-assisted-performance-evaluations-how-managers-can-use-it-well-and-avoid-the-traps/)
- [How to use AI for annual job reviews while reducing bias risks](https://news.bloomberglaw.com/daily-labor-report/how-to-use-ai-for-annual-job-reviews-while-reducing-bias-risks) (Bloomberg Law)
- [How engineering managers can use GenAI](https://leaddev.com/management/how-engineering-managers-can-use-genai) (LeadDev)
- [8 AI workflows that fix engineering manager bottlenecks](https://www.augmentcode.com/guides/8-ai-workflows-that-actually-fix-engineering-manager-bottlenecks) (Augment Code)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [I copied a prompt and built a management system in a week](https://www.thoughtbot.com/blog/i-copied-a-prompt-and-built-a-management-system-in-a-week) (thoughtbot)
- [Claude Code for engineering manager productivity](https://chase-seibert.github.io/blog/2026/02/08/claude-code-engineering-manager-productivity.html) (Chase Seibert)
- [Useful AI skills for engineering leaders](https://cate.blog/2026/06/09/useful-ai-skills-for-engineering-leaders/) (Cate Huston)
- [EM and AI: how LLMs change engineering management in 2026](https://www.techinterview.org/post/3233475304/em-and-ai-how-llms-change-engineering-management-2026/)
- [Why most tabletop exercises fail and what an AI version has to get right](https://stackoverflow.blog/2026/12/07/why-most-tabletop-exercises-fail-and-what-an-ai-version-has-to-get-right/) (Stack Overflow)
