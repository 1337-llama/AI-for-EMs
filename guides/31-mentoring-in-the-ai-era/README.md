# 31 · Mentoring engineers in the AI era

AI changes how engineers learn. Juniors can produce working code fast without building the understanding that used to come from struggling with it. Seniors can ship more, which makes review the bottleneck. EMs need to adjust mentoring, review norms, and growth expectations deliberately.

## What changes

- **Juniors** get working code quickly but may skip debugging, reading docs, and understanding why. Their growth can stall in ways that don't show up until an incident.
- **Review load** rises: more and bigger PRs, sometimes from people who can't fully explain them.
- **Valuable skills shift** toward judgment, design, debugging, reading code, security thinking, and knowing when not to trust output.

## Practices

1. **"Explain your PR" norm.** Anyone should be able to explain every line they submit, however it was written. Reviewers can ask "walk me through this".
2. **No-AI learning blocks.** For new areas, juniors do some work without AI first (a kata, a bug, a small feature), then compare with an AI approach.
3. **Design write-ups.** Short "options I considered and why" notes on non-trivial PRs build judgment.
4. **Pairing** juniors with seniors on hard debugging, where AI helps least.
5. **AI as tutor, not ghostwriter.** Teach prompts that explain and quiz, not just generate.
6. **Review the reviewers.** Make sure AI-assisted review isn't replacing human understanding on critical code.

## Prompts to give your engineers

### Tutor mode

```text
I'm learning {{topic}}. Don't give me the solution. Ask me questions that guide me
toward it, check my reasoning, and only show code when I've tried. At the end, quiz
me with 3 questions.
```

### Explain before merge

```text
Here's code I wrote with AI help. Quiz me on it: ask 5 questions about why it works,
edge cases, and what would break if requirements changed. Tell me where my answers
are weak.
```

### Learn from an incident

```text
Here's a postmortem. Explain the root cause at a level for a {{junior}} engineer, the
concepts involved, and 3 exercises I could do to understand them better.
```

## Prompts for you

### Mentoring plan

```text
Design a 3-month mentoring plan for a junior engineer on a {{domain}} team who uses AI
heavily and ships quickly but struggles to debug and explain design choices. Include
weekly practices, pairing, no-AI blocks, and how I'll measure growth.
```

### Hiring rubric update

```text
Our interview loop tests syntax recall and algorithm puzzles. Suggest how to adapt it
to test judgment, debugging, code reading, and security thinking in a world where
candidates use AI on the job. Include an AI-assisted pairing exercise with a rubric.
```

## Pitfalls

- Banning AI for juniors entirely. They'll use it anyway, without guidance.
- Mandating AI for everyone. Don't; make it available and teach good use.
- Measuring growth by output volume.

## Checklist

- [ ] "Explain your PR" norm in place
- [ ] Juniors have structured no-AI learning and pairing
- [ ] Growth measured by judgment and understanding, not volume
- [ ] Hiring loop updated for AI-assisted work
