# 05 · Hard messages & tone

Every EM has to deliver messages people don't want to hear: a project cancelled, a promotion denied, a request declined, a teammate's behavior that has to change, a missed commitment to another team. AI is a strong editor for these. It helps you find words that are clear *and* kind. It should not replace you delivering them.

## When to use it

- Saying no to a stakeholder or another team
- Delivering bad news (cancellation, reorg, slip, denied promotion)
- Written feedback on behavior
- De-escalating a heated Slack or email thread
- Replying when you're angry

## When not to

- Don't send AI-generated text for the most personal moments (layoffs, PIPs, terminations, condolences). Use AI to prepare, then speak in your own words, ideally live.
- Don't paste identifying details about someone's health, family, or protected characteristics. Pseudonymize (see [Security & privacy](../01-security-and-privacy/)).

## The structure that works

1. **Lead with the message.** Don't make them read three paragraphs to find out.
2. **Give the reason.** Briefly and honestly.
3. **Acknowledge the impact** on them, without over-apologizing.
4. **Say what happens next** and what you can offer.
5. **Invite a conversation.**

Clear is kind. The most common failure of "softened" messages is that the recipient doesn't realize what you told them.

## Prompts

### Clarity-and-kindness pass

```text
I need to tell {{role, e.g. "a senior engineer on my team"}} that {{the message}}.
Context: {{relevant facts, pseudonymized}}.
Here's my draft: {{paste}}

Improve it so that: the main message is in the first two sentences and cannot be
misread; the tone is respectful and warm but not apologetic or vague; it gives the
reason honestly; it says what happens next. Keep my voice. Then list anything in my
draft that could be read as blame, sarcasm, or a promise I can't keep.
```

### Tone dial

```text
Give me three versions of this message: (1) more direct, (2) as is but clearer,
(3) warmer. Keep the core message identical in all three. {{paste}}
```

### "Did they get it?" test

```text
Read this message as the recipient. In one sentence, what are you being told?
What will you feel? What will you do next? What question will you ask?
{{paste}}
```

If the one-sentence summary doesn't match your intent, the message is too soft.

### Saying no to another team

```text
Another team asked us to {{request}} by {{date}}. We can't because {{reason}}.
Draft a reply that says no clearly in the first line, explains briefly, offers
{{alternative}} if appropriate, and keeps the relationship good.
```

### Cool down an angry draft

```text
I wrote this while frustrated. Keep every legitimate point, remove the heat,
sarcasm, and absolutes ("always", "never"), and make it about the work, not the
person. {{paste}}
```

### De-escalate a thread

```text
Here's a tense thread (names replaced): {{paste}}. Summarize each side's actual
concern in neutral terms, find the common ground, and suggest a short reply that
moves this to a live conversation.
```

### Rehearse the live conversation

See [1:1s & coaching](../07-one-on-ones-and-coaching/) for a role-play prompt to practice the conversation before you have it.

## Pitfalls

- Over-softening until the message disappears.
- Corporate filler ("I want to acknowledge...", "circle back") that makes it sound scripted.
- Leaking sensitive context into a tool not approved for people data.
- Sending something you haven't read as the recipient.

## Checklist

- [ ] Main message in the first two sentences
- [ ] "Did they get it?" test passes
- [ ] Sounds like me
- [ ] No promises I can't keep
- [ ] Delivered live (or offered live) for anything personal
