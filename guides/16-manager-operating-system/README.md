# 16 · Your manager operating system

Several EMs and directors have written about building a personal "management system" in an agentic tool like Claude Code, Codex, or Gemini CLI: a private repo of plain markdown files (projects, team roster, hiring pipeline, meeting notes) plus a handful of reusable commands (`/morning`, `/prep`, `/evening`, `/retro`) that read those files and brief you. It turns scattered notes into something an AI can reason over every day.

This is the most powerful idea in this repo, and the one that needs the most care with data.

## When to use it

- You keep notes in five places and can't find anything
- You repeat the same prompts every week (status, 1:1 prep, planning)
- You want AI help that knows your context without re-pasting it

## Architecture

```text
my-manager-os/              # PRIVATE repo or local folder, never public
├── CLAUDE.md               # or AGENTS.md (Codex) / GEMINI.md (Gemini CLI): who I am, rules for the agent
├── skills/my-voice.md      # how I write (see guide 39)
├── active/
│   ├── projects/           # one file per project: outcome, plan, links, risks
│   └── hiring/pipeline.md  # roles, stages, next steps (no candidate PII)
├── team/
│   └── roster.md           # roles, focus areas, growth goals (pseudonyms if policy needs)
├── logs/
│   ├── daily/              # one file per day: done, decisions, blockers
│   └── meetings/           # processed meeting notes
├── private/                # git-ignored: anything sensitive, never leaves the machine
├── scripts/                # small Jira/GitHub/calendar helpers (read-only tokens)
└── .claude/commands/       # or your tool's prompts/skills folder: morning.md, prep.md, evening.md, retro.md
```

Keep the **task manager** for what to do (Jira, Things, OmniFocus, Todoist) and this repo for **why and how**: outcomes, plans, context, and history.

## Core commands

Each is a markdown file the agent follows. Examples:

### `/morning`

```markdown
Read today's calendar (scripts/calendar.py), active/projects/*, active/hiring/pipeline.md,
and yesterday's daily log. Brief me in under 15 lines, ordered:
1. Broken now (incidents, blocked work, overdue commitments)
2. Today's meetings and the one thing to prepare for each
3. In flight and drifting (no update in 5+ days)
If nothing needs attention, say "clear". Create today's log in logs/daily/.
```

### `/prep {{person or meeting}}`

```markdown
Read team/roster.md, the last 3 meeting notes with {{person}}, and their recent work
(scripts/jira.py, scripts/github.py). Give me: open commitments both ways, one thing
to recognize, 2-3 questions, and any trend worth asking about. 10 bullets max.
```

### `/evening`

```markdown
Ask me, one at a time: what got done, decisions made, wins, blockers, and tomorrow's top 3.
Append answers to today's daily log. Update project files if something changed.
```

### `/retro` (weekly)

```markdown
Review this week's daily logs and commands used. Suggest: what to add to my agent instructions file,
commands to change or drop, recurring work to automate, and things I said I'd do but didn't.
Propose diffs; don't apply them until I approve.
```

`/retro` is what makes the system improve itself. Others have found it the most valuable command.

## Agent instructions starter

Name the file for your tool: `CLAUDE.md` for Claude Code, `AGENTS.md` for Codex, `GEMINI.md` for Gemini CLI. The content is the same.

```markdown
# About me
Engineering manager, {{team}}, {{N}} reports. I report to {{director role}}.

# How to work with me
- Bottom line first. Short. No filler.
- When drafting anything I'll send, follow skills/my-voice.md.
- Never invent facts about people. If notes are thin, say so.
- Ask before writing to any external system (Jira, Slack, email).

# Data rules
- Never copy content from private/ into any other file, output, or external call.
- Don't put names, PII, or secrets in generated docs unless I ask.
- Tokens come from the OS keychain via scripts/; never print them.

# Where things live
- Projects: active/projects/  · People: team/  · Logs: logs/
```

## Data and security rules

This system concentrates your most sensitive information in one place. Treat it accordingly (see [Security & privacy](../01-security-and-privacy/)):

- **Use only tools approved for this data.** If your company hasn't approved an AI tool for people data, keep people notes out of it, or pseudonymize.
- **Private repo or local only.** Never push it to a public or shared remote. Consider disk encryption and no cloud sync for `private/`.
- **Agents will copy PII into outputs** unless told not to. Put the rule in your agent instructions file and check outputs.
- **Read-only tokens** for scripts. Writes to Jira/Slack only with your approval.
- **Leaving the company:** know what you must delete or hand back.

## Pitfalls

- Over-building. Start with one command (`/morning`) and grow it with `/retro`.
- Generic templates that don't match how you actually work. Replace them with what's true.
- Transcript summaries lose tone. Add your own lines where tone matters.
- More visibility means more things to act on. Be deliberate about what you ignore.

## Checklist

- [ ] Private, approved location; sensitive folder git-ignored
- [ ] Agent instructions file (CLAUDE.md, AGENTS.md, or GEMINI.md) with data rules
- [ ] One command working well before adding more
- [ ] Weekly `/retro` to improve the system

## Further reading

- [I copied a prompt and built a management system in a week](https://www.thoughtbot.com/blog/i-copied-a-prompt-and-built-a-management-system-in-a-week) (thoughtbot)
- [Claude Code for engineering manager productivity](https://chase-seibert.github.io/blog/2026/02/08/claude-code-engineering-manager-productivity.html) (Chase Seibert)
- [Useful AI skills for engineering leaders](https://cate.blog/2026/06/09/useful-ai-skills-for-engineering-leaders/) (Cate Huston)
