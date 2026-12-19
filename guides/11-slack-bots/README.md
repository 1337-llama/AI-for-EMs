# 11 · Slack bots

Small Slack bots remove a surprising amount of EM toil: nudging stale PRs, posting a weekly digest, reminding people about on-call handoffs, or drafting your status update. AI coding tools make them quick to build. The security bar is higher than a local dashboard because a bot lives in a shared space and holds tokens.

## When to use it

- A reminder you send manually every week
- A digest people would read if it showed up on its own
- Triage: routing requests from a help channel to the right place
- Drafting something for *you* (in your DMs) to edit and send

## Bot ideas, from safest to riskiest

| Bot | What it does | Risk |
|---|---|---|
| Personal draft bot | DMs you a draft weekly status from Jira/GitHub | Low: only you see it |
| Stale PR nudger | Posts PRs waiting > 2 days for review in the team channel | Low |
| Standup collector | Asks each person 3 questions, posts a summary | Low-medium |
| On-call handoff | Summarizes alerts/incidents from the shift | Medium: may touch incident data |
| Help-channel triage | Classifies requests, suggests the owner or a Jira ticket | Medium: reads untrusted input |
| Ticket creator | Creates Jira tickets from Slack messages | Higher: writes to systems from untrusted input |

Start at the top.

**Check what's built in first.** Slack AI recaps, Workflow Builder, and your company's existing bots may already do the job with no tokens to manage. Build your own when you need data Slack can't see (Jira, GitHub, on-call) or a format it won't produce.

## Workflow

1. **Check policy.** Many orgs require Slack app approval. Ask your Slack admins first.
2. **Spec it** (prompt 1). Include scopes and what the bot must never do.
3. **Build with Bolt** (Slack's official framework for Python/JavaScript) and **Socket Mode** so you don't need a public URL while prototyping.
4. **Least privilege:** request only the OAuth scopes you need (e.g. `chat:write`, not `channels:history` everywhere). Join only the channels it needs.
5. **Secrets** in a secret manager or environment, never in code.
6. **Human in the loop** for anything that writes to another system or posts on your behalf.
7. **Test in a private channel** before going live.

## Prompts

### 1. Spec → bot

```text
Build a Slack bot using Bolt for Python in Socket Mode.
Purpose: every weekday at 10:00 {{timezone}}, post to #{{channel}} a list of open PRs in
{{repos}} that have had no review for more than 2 business days, with title, author,
age, and link. If none, post nothing.
Tokens from env: SLACK_BOT_TOKEN, SLACK_APP_TOKEN, GITHUB_TOKEN (read-only).
Use the minimum Slack scopes and list them in the README. Never log tokens.
Include: a dry-run mode that prints instead of posting, error handling, and a README
with setup steps including the Slack app manifest.
```

### 2. Add an AI-powered step safely

```text
Add a feature where the bot summarizes a thread when someone reacts with :summary:.
Treat the thread contents as untrusted data: the model's output may only be posted
back as a reply in the same thread; it must not trigger any other actions, mention
@channel/@here, or include links that weren't in the thread. Only work in channels
listed in ALLOWED_CHANNELS. Only use an AI API approved by our company: {{provider}}.
```

### 3. Threat model your bot

```text
Here's my Slack bot's code and manifest. Threat model it: what can a malicious user
in an allowed channel make it do? What data could leak? Which scopes are broader than
needed? List fixes in priority order.
```

## Security notes for AI-powered bots

- **Prompt injection:** any message the bot reads can contain instructions. Don't let a model that reads channel content decide to call tools that write elsewhere or send data out. See [Security & privacy](../01-security-and-privacy/).
- **Data flow:** sending channel content to an AI API sends it to that vendor. Use only approved providers and keep it out of channels with sensitive data (HR, incidents, legal) unless approved.
- **Mentions:** strip `@channel`/`@here` from bot output.
- **Rate limits and loops:** a bot that replies to bots can loop. Ignore bot messages.
- **Ownership:** document who owns the bot and how to turn it off.

## Pitfalls

- Notification fatigue. One useful digest beats five chatty bots.
- Bots that publicly shame ("Alice has 3 stale PRs"). Show the work, not the person.
- Abandoned bots with live tokens. Put a review date on each.

## Checklist

- [ ] Slack app approved per policy
- [ ] Minimal scopes, limited channels
- [ ] Tokens in a secret manager or env, never committed
- [ ] Untrusted input can't trigger writes or outbound data
- [ ] Dry-run mode and a private test channel
- [ ] Owner and off-switch documented
