# 37 · Release notes, changelogs & customer communication

Engineering teams ship more than they communicate. AI turns merged PRs and tickets into clear release notes, changelogs, and customer-facing messages, and helps write security advisories that are accurate and calm. Anything customer-facing goes through the right reviewers (product, support, legal, security).

## Workflow

1. **Collect** merged PRs and done tickets for the release.
2. **Classify:** features, improvements, fixes, security, breaking changes, internal-only.
3. **Draft** for each audience (engineers, customers, support, sales).
4. **Review** for accuracy and anything that shouldn't be public.
5. **Publish** and link from tickets.

## Prompts

### Changelog from PRs

```text
Here are merged PRs for release {{version}} (title, description, labels). {{paste}}
Write a changelog grouped by: Breaking changes, Features, Improvements, Fixes,
Security. One line each, user-facing language, PR links. Exclude internal-only changes
(refactors, CI, tests) and list them separately for my review.
```

### Customer release notes

```text
Turn this changelog into customer release notes: lead with the 2-3 changes customers
will care about most, explain the benefit, and include any action they must take.
Plain language, no internal names or ticket numbers.
```

### Support enablement

```text
For this release, write a brief for the support team: what changed, likely customer
questions with answers, known issues, and how to escalate.
```

### Security advisory

```text
Draft a security advisory for {{issue}}. Facts: {{affected versions, severity, impact,
fix, workaround, CVE if any, credit}}. Structure: summary, affected, impact, fix and
how to upgrade, workarounds, timeline, credits. Accurate and calm; no exploit details.
For review by security and legal.
```

### Deprecation notice

```text
Write a deprecation notice for {{feature/API}}: what's changing, why, the timeline,
what customers need to do, and migration help. Firm on dates, helpful in tone.
```

## Pitfalls

- Internal names, ticket keys, or unreleased features leaking into public notes.
- Overstating fixes ("fully resolved") before they're verified.
- Security advisories published without security and legal review.

## Checklist

- [ ] Classified, with breaking changes called out
- [ ] Nothing internal or unreleased in public notes
- [ ] Customer-facing text reviewed by the right owners
- [ ] Security advisories reviewed by security and legal
