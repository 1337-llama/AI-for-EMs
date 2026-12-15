# 08 · PR review & learning code review

Many EMs don't write much code anymore but still need to understand what's shipping, spot risk, review when the team is short, and coach good review culture. Some came up through security, ops, or another stack and are learning to review in an unfamiliar codebase. AI makes this far more approachable.

## When to use it

- Understanding a large or unfamiliar PR before review
- Learning a codebase or language well enough to review in it
- Spotting security and risk areas a reviewer should focus on
- Checking your team's review health (speed, load, depth)

## Ground rules

- **AI review is a first pass, not an approval.** A human approves every merge.
- **Never auto-approve** changes to authn/authz, crypto, secrets handling, billing, data deletion, PII, or infra/permissions.
- **Code goes only into tools approved for source code.** Many companies approve code in specific enterprise tools; check.
- **Be a reviewer the team wants**: ask questions, explain why, separate blocking from nits.

## Workflow: reviewing a PR you don't fully understand

1. **Get the shape.** Read the PR description and linked ticket. Then ask AI to explain the change (prompt 1). With the GitHub CLI you can grab the diff: `gh pr diff {{number}} > pr.diff`. Agentic tools (Claude Code, Copilot, etc.) can read the repo directly for fuller context.
2. **Map the risk.** Ask where a reviewer should look hardest (prompt 2).
3. **Read the code yourself**, starting from the risky parts.
4. **Write comments** as questions with reasons. Use AI to check your comment is clear and kind, not to generate the review.
5. **Learn from it.** Ask about anything you didn't understand (prompt 4). That's how review skill grows.

## Prompts

### 1. Explain this PR

```text
Explain this pull request to an engineering manager who knows {{languages}} but not
this codebase. Cover: what changed and why (from the description), the main
code paths touched, how data flows through the change, and what's not obvious
from the diff. Then list questions you'd ask the author.

PR description: {{paste}}
Diff: {{paste}}
```

### 2. Risk map

```text
For this diff, list the areas a reviewer should scrutinize, ranked by risk.
Consider: authn/authz, input validation, injection, secrets, logging of sensitive
data, error handling, concurrency, migrations and backward compatibility, missing
tests, performance, and observability. For each, cite the file and lines, and say
what could go wrong. Say "none found" rather than inventing issues.
```

### 3. Is this comment good?

```text
Here's a review comment I wrote: {{paste}}. Make it clearer and kinder, phrase it as
a question if appropriate, include the reason, and mark it as blocking or non-blocking.
Keep it short.
```

### 4. Teach me

```text
I'm learning to review {{language/framework}}. In this diff, explain {{the pattern or
line I didn't understand}}. Why might the author have done it this way? What are
the common mistakes with this pattern, and what should I look for next time?
```

### 5. Review a test suite

```text
Here's the change and its tests. What behaviors are untested? What edge cases are
missing? Which tests would still pass if the feature were broken?
```

### 6. Summarize a contentious thread

```text
Summarize this PR discussion: the core disagreement, each side's strongest
argument, what's been agreed, and what decision is still open. Neutral tone.
{{paste comments}}
```

## Learning code review: a 30-day plan

| Week | Do |
|---|---|
| 1 | Read 2 merged PRs a day with prompt 1. Write down questions; ask the authors. |
| 2 | Shadow-review: write your comments privately, then compare with the actual review. |
| 3 | Review small, low-risk PRs for real, as a second reviewer. Use prompt 3 on your comments. |
| 4 | Pick one area (e.g. auth, data access) and go deep with prompt 4. Pair with a senior engineer. |

Also good: ask an agentic tool to produce a sequence diagram of the flow the PR touches (see [Sequence diagrams](../09-sequence-diagrams-and-architecture/)).

## Team review health

Metrics worth watching (pull them with the GitHub API or a dashboard, see [Local dashboards](../10-local-dashboards/)):

- Time to first review and time to merge
- Review load per person (is one senior reviewing everything?)
- PR size distribution
- Rounds of review per PR

```bash
# Merged PRs in the last 14 days with timestamps, for a quick look
gh pr list --repo {{org/repo}} --state merged --search "merged:>=$(date -d '-14 days' +%F)" \
  --json number,title,author,createdAt,mergedAt,reviews --limit 200 > prs.json
```

Then ask AI to analyze `prs.json` for the metrics above. Use metrics to start conversations, never to rank individuals.

## Pitfalls

- Trusting a "looks good" from the model. It misses things, especially business-logic bugs.
- Noise: AI reviewers love nits. Filter to what matters.
- Pasting proprietary code into unapproved tools.
- Using review metrics as performance metrics.

## Checklist

- [ ] Code only in approved tools
- [ ] Read the risky parts myself
- [ ] Comments are questions with reasons, marked blocking/non-blocking
- [ ] Sensitive areas had a qualified human reviewer
- [ ] I learned one thing from this review
