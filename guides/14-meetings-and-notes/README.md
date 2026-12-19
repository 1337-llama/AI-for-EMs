# 14 · Meetings & notes

EMs spend much of their week in meetings. AI helps you run fewer, shorter, better ones, and turn the ones you have into decisions and action items instead of forgotten notes.

Many note tools now have AI built in (for example Notion AI meeting notes, or AI recaps in your video tool and Slack huddles). Use them for capture if your policy allows, then use the prompts below to turn raw notes into decisions and actions, and put them through your [voice skill](../39-writing-in-your-own-voice/) before you send a recap under your name.

## Prompts

### Agenda

```text
I'm running a {{30}}-minute meeting with {{attendees' roles}} to {{goal: decide X /
align on Y}}. Draft an agenda with time boxes, the decision to make, and the
pre-read people need. If this could be an async doc instead, say so.
```

### Notes → decisions and actions

```text
From these meeting notes or transcript, extract:
- Decisions made (and who made them)
- Action items: owner, task, due date (leave due date blank if not stated)
- Open questions
- Anything that sounds like a disagreement that wasn't resolved
Don't invent owners or dates. {{paste}}
```

### Follow-up message

```text
Write a short follow-up to post in Slack after this meeting: decisions, actions with
owners, and open questions. Under 100 words. {{paste extracted items}}
```

### Meeting audit

```text
Here's my calendar for the last 2 weeks (titles, durations, attendee counts,
recurring or not). Which meetings look like candidates to cancel, shorten, make
async, or delegate? Explain why. {{paste}}
```

### Weekly self-review

```text
Here are my notes, calendar, and completed tasks from this week. Help me reflect:
what moved my team's goals forward, where did my time go that it shouldn't have,
what did I drop, and what are my top 3 priorities for next week?
```

## On AI note-takers

Recording and transcription tools are convenient but carry real considerations:

- **Consent:** tell attendees, and follow recording-consent law and policy. Some people speak less candidly when recorded.
- **Sensitive meetings:** never record 1:1s, HR conversations, or incident/legal discussions unless policy explicitly allows it.
- **Accuracy:** transcripts misattribute speakers and summaries drop nuance. Review before sharing.
- **Retention:** know where transcripts are stored and for how long.

## Checklist

- [ ] Every meeting has a goal and an agenda
- [ ] Notes end in decisions, owners, and dates
- [ ] Recording only with consent and never for sensitive meetings
