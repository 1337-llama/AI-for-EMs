# 00 · Foundations

The habits that make every other guide in this repo work. If you only read one page, read this one.

These work in whatever AI tools you have: general assistants like Claude, ChatGPT/Codex, and Gemini, agentic coding tools like Claude Code, Codex, and Gemini CLI, and the AI built into the apps you already use, such as Slack AI, Atlassian Rovo, and Notion AI.

## 0. Set your voice before you write anything with AI

The most common EM mistake with AI is over-relying on it without teaching it how you sound. The result is generic "AI slop" with your name on it, and more time spent rewriting than you saved. Spend an hour building a personal **voice skill**: have an approved AI tool read a sample of your own Slack messages and other writing, describe your style as concrete rules, and save those rules as a reusable skill or instruction. Drafts that already sound like you need light edits, not rewrites. Full workflow and prompts: [Writing in your own voice](../39-writing-in-your-own-voice/).

## 1. Build a context pack once, reuse it everywhere

Most bad AI output comes from missing context, not a weak model. Keep a short, **non-sensitive** text file about your world and paste it (or load it as a project/custom instruction) at the start of manager work.

```markdown
# My context pack
- Role: Engineering manager, {{team name}}, {{N}} engineers ({{levels}})
- Domain: {{e.g. detection engineering for a cloud security product}}
- Org: I report to {{director role}}. Peers: {{peer teams}}. Key stakeholders: {{PM, security, SRE...}}
- Current quarter goals: {{3 bullets}}
- Planning tools: Jira ({{project keys}}), GitHub ({{org/repos}}), Slack
- Writing style: see my voice skill ({{link or file}}); short version: direct, short paragraphs, bottom line up front, no corporate filler
- Audience defaults: my director wants risks and asks first; my team prefers context and "why"
```

Leave out names of reports, customer names, incident specifics, and anything you'd not post in a company-wide channel. Add those per task, only in approved tools (see [Security & privacy](../01-security-and-privacy/)).

## 2. Use the draft → critique → edit loop

One-shot prompts produce average text. A three-pass loop produces good text.

1. **Draft:** give facts, audience, goal, and constraints. Ask for a draft.
2. **Critique:** ask the model to attack its own draft as the audience would.
3. **Edit:** you rewrite the parts that matter, in your voice. With a good [voice skill](../39-writing-in-your-own-voice/) this step gets much shorter.

```text
Critique this draft as {{audience}} would read it. What's unclear, what's missing,
what would make them stop trusting it, and what can be cut? Be blunt. Don't rewrite yet.
```

## 3. Tell it what you want, not just what you have

A good manager prompt has five parts. Use them as a mental checklist:

| Part | Example |
|---|---|
| **Role/audience** | "My director, who has 2 minutes and cares about delivery risk" |
| **Goal** | "Get approval to slip the launch by one sprint" |
| **Facts** | Pasted tickets, notes, metrics |
| **Constraints** | "Under 150 words. No blame. Name one ask." |
| **Format** | "Bullets: status, risks, asks" |

## 4. Ask for questions before answers

When a task is fuzzy (a plan, a reorg proposal, a hard message), start with:

```text
Before drafting anything, ask me up to 5 questions whose answers would most change
what you write. Ask them one at a time.
```

## 5. Verify like it's a junior engineer's PR

Treat AI output as a confident first draft from someone who just joined. Check:

- **Facts:** every date, number, name, and ticket key traces back to a source you gave it.
- **Omissions:** summaries drop the awkward parts first. Did the risk survive?
- **Invented detail:** watch for plausible specifics you never provided.
- **Tone:** read it aloud as the recipient.

A useful trick: ask the model to list every factual claim in its output with the source line it came from. Anything without a source gets deleted or checked.

## 6. Save what works

When a prompt works, save it. A personal `prompts/` folder (or this repo) compounds over time. Most tools support reusable instructions or skills: Claude Projects and Skills, Codex `AGENTS.md` and custom prompts, Gemini Gems and `GEMINI.md`, and agent or instruction settings in Slack AI, Rovo, and Notion AI. Put your context pack, your voice skill, and your best prompts there. This repo's [`prompts/`](../../prompts/) folder is a starting set to copy from.

## 7. Know when not to use AI

- A decision that hinges on trust or relationships you haven't explained to it.
- The actual delivery of hard feedback, a firing, or a promotion conversation.
- Anything where your company policy says no. Policies vary a lot: some companies allow almost any model with token quotas, others approve one tool for a few data classes. Check yours before you start (see [Security & privacy](../01-security-and-privacy/)).
- When writing it yourself takes two minutes and editing AI output takes five.

## Checklist

- [ ] Voice skill built and saved in the tools I draft with
- [ ] Context pack written and stripped of sensitive detail
- [ ] I know which AI tools my company has approved, and for what data
- [ ] I verify facts before anything leaves my hands
- [ ] I keep a folder of prompts that worked
