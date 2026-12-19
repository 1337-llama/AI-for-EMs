# 39 · Writing in your own voice

The most common mistake EMs make with AI isn't a data leak or a wrong fact. It's sounding like a chatbot. You lean on AI for status updates, Slack replies, kudos, and reviews, and slowly your team starts reading generic, padded text with your name on it. People notice. Trust drops, and you spend your saved time rewriting AI filler ("I hope this message finds you well", "it's worth noting", three-item lists of everything).

The fix is to teach the AI how *you* write, once, and reuse it everywhere. When the first draft already sounds close to you, you tweak a sentence instead of rewriting the whole thing. That's where the real time savings come from.

> From the maintainer: "My biggest mistake was over-relying on AI and not setting my own voice. What fixed it was having AI read through my Slack messages and write a skill that sounds like me. Now there's far less to edit."

## When to use it

- Before you use AI for anything people will read as coming from you: Slack, email, status updates, kudos, reviews, docs
- When you notice you're rewriting most of every AI draft
- When a teammate says "that sounded like ChatGPT"

**Don't** use a voice profile to impersonate yourself in places where people expect you personally: hard conversations, condolences, apologies, firing or promotion news. See [Hard messages & tone](../05-hard-messages-and-tone/).

## Workflow: build a voice skill

1. **Collect samples of your real writing.** 30 to 100 messages is plenty. Good sources: your own Slack messages (search `from:@me` and export, or let an approved tool with a Slack connector read them), sent email, status updates, PR comments, docs you wrote without AI. Use only your own words, and pick a mix: quick replies, longer explanations, good news, bad news, asks.
2. **Strip sensitive content.** Remove other people's names, customer details, people issues, and anything Restricted (see [Security & privacy](../01-security-and-privacy/)). You're capturing *how* you write, not *what* you wrote about. If a connector reads Slack directly, point it only at your own messages in channels you're comfortable with.
3. **Have the AI analyze your style** (prompt 1). Ask for concrete, checkable rules, not adjectives like "friendly but professional".
4. **Turn the analysis into a reusable skill or instruction file** (prompt 2). Where it lives depends on your tool:

   | Tool | Where to put it |
   |---|---|
   | Claude | A Skill, or Project instructions |
   | Codex | `AGENTS.md`, or a custom prompt |
   | Gemini | A Gem, or `GEMINI.md` for Gemini CLI |
   | Agentic coding tools in a notes repo | The instruction file of your [manager operating system](../16-manager-operating-system/) |
   | In-app AI (Slack AI, Atlassian Rovo, Notion AI) | Paste the short version into the custom instructions or agent settings, where offered |

5. **Test it blind.** Have it draft 3 messages you'd normally write. Compare with what you'd actually send. Fix the rules that missed (prompt 3).
6. **Keep it fresh.** Every month or so, feed it the edits you made to its drafts and ask what rule would have prevented each edit (prompt 4).

## Prompts

### 1. Analyze my writing style

```text
Below are {{N}} messages I wrote myself, with sensitive details removed. Analyze how
I write. Give me concrete, checkable rules, not adjectives. Cover:
- Sentence and message length (typical and maximum)
- How I open and close messages (or don't)
- Words and phrases I use often, and ones I never use
- Punctuation, capitalization, emoji, and formatting habits (bullets? bold? headers?)
- How I deliver good news, bad news, asks, and disagreement
- How formal I am with my team vs my director vs other teams
- Anything that makes my writing recognizably mine

Quote short examples from the samples for each rule. Don't flatter; just describe.

Samples:
{{paste}}
```

### 2. Turn it into a voice skill

```text
Turn this style analysis into a reusable instruction file called "my-voice" that an
AI assistant will follow whenever it drafts something for me to send. Include:
1. A one-paragraph summary of my voice
2. Do / don't rules (specific and testable)
3. A "never write" list of AI filler phrases I'd never use
4. Adjustments by audience: my team, my director, peers, other teams
5. 3 to 5 short example messages in my voice, written fresh (not copied from samples)
Keep it under 600 words so it fits in custom instructions.

Analysis:
{{paste}}
```

### 3. Blind test

```text
Using the my-voice skill, draft these three messages:
1. {{a quick Slack reply to a teammate's question}}
2. {{a short status note to my director}}
3. {{a kudos post for a teammate's work}}
Then list any place where you weren't sure how I'd phrase something.
```

### 4. Learn from my edits

```text
Here are drafts you wrote and the versions I actually sent. For each edit I made,
name the rule in my-voice that would have prevented it, or propose a new rule.
Then give me the updated skill file.

{{paste pairs: draft / what I sent}}
```

## Pitfalls

- **Samples written with AI.** If half your recent messages were AI drafts, you'll capture the chatbot, not you. Prefer older or clearly hand-written messages.
- **Adjective rules.** "Concise and approachable" changes nothing. "Under 60 words for Slack replies, no greeting, ask goes in the last line" does.
- **Other people's data in the samples.** You only need your words. Redact names and details before analysis.
- **Voice without facts.** A draft that sounds exactly like you but invents a date is worse than a generic one, because people trust it more. Keep [verifying](../00-foundations/#5-verify-like-its-a-junior-engineers-pr).
- **Using it for moments that need you.** Sounding like you isn't the same as being you. Hard messages stay human.

## Checklist

- [ ] Samples are my own words, mostly written without AI
- [ ] Names, customer details, and people issues removed
- [ ] Rules are concrete enough to check
- [ ] Skill saved in every tool I draft with
- [ ] Blind test passed: I'd send the drafts with light edits
- [ ] Monthly refresh from my edits on the calendar
