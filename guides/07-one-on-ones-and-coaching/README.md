# 07 · 1:1s & coaching

1:1s are the core of the job. AI can help you show up prepared, notice patterns across weeks, plan someone's growth, and rehearse hard conversations. It cannot listen for you.

## When to use it

- Prepping for a 1:1 in five minutes
- Spotting themes across months of notes
- Building a growth plan with a report
- Practicing a difficult conversation before you have it
- Coaching yourself as a manager

## Workflow: weekly 1:1 prep

1. Keep a private running notes doc per report (date, topics, commitments, mood).
2. Before the 1:1, pull: last notes, their recent tickets/PRs, open commitments (yours and theirs).
3. Run the prep prompt. Pick 1-2 topics; leave most of the time for *their* agenda.
4. After, add 3-5 lines to the notes. That's your evidence for reviews later (see [Performance evaluations](../06-performance-evaluations/)).

## Prompts

### 1:1 prep

```text
Help me prepare a 1:1 with Engineer A (pseudonym). Inputs: my notes from the last
3 1:1s, their recent work, and open commitments. {{paste}}

Give me: commitments to follow up on (mine and theirs), one thing to recognize
specifically, 2-3 open questions worth asking, and anything that looks like a
trend (workload, energy, blocked work). Keep it to 10 bullets. Don't diagnose
feelings; frame trends as questions.
```

### Patterns across months

```text
Here are 3 months of my 1:1 notes with Engineer A. What themes recur? What did I
say I'd do that I haven't followed up on? What topics have we not talked about at
all (career, feedback for me, workload)? Quote dates.
```

### Growth plan

```text
Engineer A is a {{level}} who wants to grow toward {{goal}}. Our expectations for the
next level: {{paste}}. Their current strengths and gaps (from evidence): {{paste}}.

Suggest a 3-month growth plan with 2-3 goals, each with: a concrete stretch
opportunity on our team, how we'll know it's working, and how I'll support it.
I'll co-write the final version with them.
```

### Rehearse a hard conversation (role-play)

```text
Role-play a 1:1. You're Engineer A: {{short description of their perspective,
style, and likely reactions — pseudonymized}}. I need to {{goal of the conversation}}.
Respond realistically, including pushback or emotion; don't make it easy.
After 6-8 exchanges, step out of the role and give me feedback: where was I clear,
where was I vague or defensive, and what should I say differently?
```

### Coach the coach

```text
I'm an engineering manager. Here's a situation I handled: {{describe}}.
Ask me 3 coaching questions that help me reflect, then share 2 alternative
approaches and their tradeoffs. Don't tell me I did great.
```

### Question bank

```text
Give me 10 1:1 questions for {{purpose: building trust with a new report / checking on
burnout / career conversation / getting feedback on me as a manager}}. Open-ended,
not leading.
```

## Pitfalls

- Over-summarized notes: "discussed workload" hides "said they're thinking of leaving." Keep raw notes.
- Treating patterns the model sees as facts about a person's feelings. Ask; don't conclude.
- Over-prepared 1:1s that crowd out the report's own agenda.
- Storing 1:1 notes in tools not approved for people data.

## Checklist

- [ ] Notes are private, in an approved place, and pseudonymized when pasted
- [ ] Prep takes < 10 minutes and leaves room for their agenda
- [ ] Commitments tracked and followed up
- [ ] Role-play before any hard conversation
