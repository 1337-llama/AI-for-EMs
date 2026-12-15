# 00 · Foundations

The habits that make every other guide in this repo work. If you only read one page, read this one.

## 1. Build a context pack once, reuse it everywhere

Most bad AI output comes from missing context, not a weak model. Keep a short, **non-sensitive** text file about your world and paste it (or load it as a project/custom instruction) at the start of manager work.

```markdown
# My context pack
- Role: Engineering manager, {{team name}}, {{N}} engineers ({{levels}})
- Domain: {{e.g. detection engineering for a cloud security product}}
- Org: I report to {{director role}}. Peers: {{peer teams}}. Key stakeholders: {{PM, security, SRE...}}
- Current quarter goals: {{3 bullets}}
- Planning tools: Jira ({{project keys}}), GitHub ({{org/repos}}), Slack
- Writing style: direct, short paragraphs, bottom line up front, no corporate filler
- Audience defaults: my director wants risks and asks first; my team prefers context and "why"
```

Leave out names of reports, customer names, incident specifics, and anything you'd not post in a company-wide channel. Add those per task, only in approved tools (see [Security & privacy](../01-security-and-privacy/)).

## 2. Use the draft → critique → edit loop

One-shot prompts produce average text. A three-pass loop produces good text.

1. **Draft:** give facts, audience, goal, and constraints. Ask for a draft.
2. **Critique:** ask the model to attack its own draft as the audience would.
3. **Edit:** you rewrite the parts that matter, in your voice.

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

When a prompt works, save it. A personal `prompts/` folder (or this repo) compounds over time. Many tools also support reusable instructions or skills, for example Claude Projects/Skills, Custom GPTs, Copilot instructions, or a `CLAUDE.md` file. Put your context pack and your best prompts there.

## 7. Know when not to use AI

- A decision that hinges on trust or relationships you haven't explained to it.
- The actual delivery of hard feedback, a firing, or a promotion conversation.
- Anything where your company policy says no.
- When writing it yourself takes two minutes and editing AI output takes five.

## Checklist

- [ ] Context pack written and stripped of sensitive detail
- [ ] I know which AI tools my company has approved, and for what data
- [ ] I verify facts before anything leaves my hands
- [ ] I keep a folder of prompts that worked
