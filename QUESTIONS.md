# Open questions for the next version

Questions for the maintainer (and any contributing EM) whose answers would make the guides more specific and grounded in real experience. Answer in an issue or PR. Resolved items are struck through with the outcome.

## From V1

1. Which security-team tasks took longest to figure out with AI? (vuln SLA reporting, audit evidence, questionnaires, tabletops...)
2. Is there a real dashboard or Slack bot that could become a runnable, sanitized example?
3. ~~Which AI tools does the team actually use (Claude, Copilot, Cursor, MCP connectors)? Guides could get tool-specific tips.~~ **Resolved:** Codex, Claude, and Gemini, plus in-app AI (Slack AI and bots, Atlassian Rovo, Notion AI). Guides are tool-neutral and name these; see the README's Tools section.
4. Any lessons from using AI for a PIP, a reorg, or a headcount case?
5. ~~What's a mistake made with AI as a manager that others should avoid?~~ **Resolved:** over-relying on AI and never setting your own voice. Fix: build a personal voice skill from your own Slack messages. See [guide 39](guides/39-writing-in-your-own-voice/).

## New in V2

6. Do you run a personal "manager operating system" (notes repo, slash commands, skills)? What's in it, and what would you share as a template?
7. ~~Which Jira setup do you use (Cloud or Data Center, team-managed or company-managed)? The JQL and API examples differ.~~ **Resolved:** both Jira Cloud and Data Center are covered, including JQL and API differences. See [guide 02](guides/02-jira-planning/).
8. ~~What has your company's AI policy allowed and blocked for people data and source code? Anonymized patterns would help other EMs talk to their security and legal teams.~~ **Resolved:** a permissive policy (almost any model, with token quotas). Policies vary by company, so the guides tell readers to check their own. See [Security & privacy](guides/01-security-and-privacy/).
9. How did you learn code review as a manager? Is there a story or a specific practice worth adding to guide 08?
10. Have you used AI for tabletop exercises or threat modeling? What worked, and what was unrealistic?
11. ~~What metrics does your director actually ask for? Guide 03 and guide 32 could include a real (sanitized) example.~~ **Resolved:** engineering signals from Jira and GitHub, wins and losses, risks, blockers, help needed, and people to praise. See [guide 03](guides/03-reporting-to-your-director/) and [guide 32](guides/32-metrics-and-data-analysis/).
12. How do you handle mentoring juniors who lean heavily on AI? Any rules or rituals that worked?
13. What's the best hard message you've had to deliver, and what did you learn about tone? (sanitized)
14. ~~Should the repo include worked before/after examples for each guide, a `prompts/` folder, or runnable code first?~~ **Resolved:** a [`prompts/`](prompts/) folder generated from the guides. Guides stay as they are; before/after examples and runnable code remain on the [roadmap](ROADMAP.md).
15. ~~Which license do you want: CC BY 4.0 for the guides (others can reuse with credit) and MIT for any code?~~ **Resolved:** CC BY 4.0 for the guides ([LICENSE](LICENSE)) and MIT for code and copy-paste prompts. See the License section of the [README](README.md#license).
16. ~~Who is the main audience: security EMs specifically, or all EMs with a security flavor? This affects how many security-specific guides to add.~~ **Resolved:** all EMs in software and IT, with security as one section. The README framing reflects this.
