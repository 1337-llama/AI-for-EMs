# 29 · Presentations & all-hands

EMs present more than they expect: quarterly reviews, demos, architecture proposals, team all-hands, conference talks. AI is useful for structuring the story, drafting speaker notes, and rehearsing Q&A. Most AI tools can now produce slides directly; the story still has to be yours.

## Workflow

1. **Audience and goal:** who's in the room and what you want them to think, feel, or do.
2. **Storyline first:** one sentence per slide, before any design.
3. **Slides:** one idea per slide; visuals over bullets.
4. **Speaker notes** in your voice.
5. **Rehearse** with likely questions.

## Prompts

### Storyline

```text
I'm presenting to {{audience}} for {{N}} minutes. Goal: {{what they should do or decide}}.
Content: {{paste one-pager, update, or notes}}.
Give me a storyline: slide-by-slide headline sentences (the slide's main point as a
full sentence, not a topic), max {{N}} slides. Start with why it matters to this audience.
```

### One-pager → deck

```text
Turn this one-pager into a {{6}}-slide deck. For each slide: headline sentence, the one
visual that makes the point (chart, diagram, table, screenshot), and 3-4 lines of
speaker notes. No bullet walls.
```

### Q&A rehearsal

```text
Here's my deck. You're {{audience}}. Ask me the 8 hardest questions, one at a time.
After each of my answers, tell me if it was clear, defensive, or evasive, and how
to tighten it.
```

### Team all-hands

```text
Draft an outline for a 30-minute team all-hands: wins (with specific people's
contributions), what's changing and why, what's next quarter, open Q&A. Warm,
honest, no corporate speak. Inputs: {{paste}}.
```

### Demo script

```text
Write a 5-minute demo script for {{feature}} for {{audience}}: the problem in one
sentence, the before, the live demo steps, the after, and a fallback if the demo breaks.
```

## Pitfalls

- Generic AI decks with topic titles and bullet walls.
- Charts with invented numbers. Use your data.
- Over-polish that sounds unlike you, especially at team all-hands.
- Confidential data in slides that get forwarded.

## Checklist

- [ ] Headline sentences tell the story when read alone
- [ ] Every number sourced
- [ ] Rehearsed with hard questions
- [ ] Safe to be forwarded
