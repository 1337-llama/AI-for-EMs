# 01 · Security & privacy

Engineering managers handle two of the most sensitive kinds of data in a company: **people data** (performance, compensation, health, leave, conflicts) and **technical data** (source code, vulnerabilities, incidents, customer details, credentials). This guide applies to every EM, whatever your team builds, and it was written by a security EM, so it errs on the careful side. Read it before the people guides and before building any bot or dashboard.

## The one rule

> If you wouldn't paste it into a vendor's public support ticket, don't paste it into an AI tool your company hasn't approved for that data class.

Everything below is how to apply that rule in practice.

## 1. Know your approved tools and data classes

**AI policies vary enormously between companies.** Some let you use almost any model for almost any work, with token quotas as the main limit. Others approve a single enterprise tool for a few data classes and block the rest. Neither tells you what *your* company allows, and a permissive policy today can tighten after one incident. Read your own policy, and re-check it when you adopt a new tool or connector.

Find out, in writing, from security/legal/IT:

- Which AI tools are approved (enterprise tenants, not personal accounts).
- Which **data classifications** each tool is approved for (e.g. Public, Internal, Confidential, Restricted).
- Whether prompts are retained, used for training, or reviewed by the vendor. Enterprise plans usually differ from consumer plans here.
- Whether connectors (Jira, Slack, GitHub, Drive) are allowed, and with what scopes.
- Whether the AI built into your existing apps (Slack AI, Atlassian Rovo, Notion AI, and similar) is turned on, and what data it can see. These features often inherit the app's permissions, so they can surface anything you can read.
- Whether there are usage quotas or budgets, and who to ask when a real project needs more.

**Even under a permissive policy,** the habits in this guide still matter: people data is still legally protected, secrets still leak, and prompt injection doesn't care what your policy allows. "Allowed" means you may use the tool, not that every use is wise.

Keep a small table for yourself:

| Data | Example | Approved tool? |
|---|---|---|
| Public | Blog post, public docs | Any approved tool |
| Internal | Roadmap, Jira tickets, architecture | Enterprise tenant only |
| Confidential | Source code, unreleased features | {{check policy}} |
| Restricted | Vuln details, incident data, PII, people data, comp | Often **no**, or only specific tools |

## 2. People data needs the most care

Performance notes, ratings, compensation, health, leave, immigration status, investigations, and conflict details are often legally protected. Before using AI for evaluations or hard messages:

- Check your HR and legal policy for AI use on employee data. Some jurisdictions regulate automated decisions about employees.
- **Pseudonymize:** replace names with roles ("Engineer A"), remove health/leave/family details, and generalize identifying specifics.
- Never ask AI to *decide* a rating, a promotion, a hire, or a termination. Use it to organize evidence and improve wording.
- Don't store drafts of reviews in personal tools or chat histories you don't control.

## 3. Security data: vulnerabilities, incidents, and code

- **Unpatched vulnerabilities and active incidents** are usually Restricted. Summarize the shape of the problem without exploit details, hostnames, IPs, or customer names unless the tool is approved for it.
- **Secrets:** never paste logs or configs without scanning for tokens, keys, and passwords. Assume anything pasted is stored.
- **Source code:** follow your company's policy. Many approve code in enterprise tools but not in consumer chat apps.

## 4. A quick redaction pass

Before pasting, run this checklist (or a small script) over the text:

- [ ] Names → roles (`Engineer A`, `Customer 1`)
- [ ] Emails, phone numbers, employee IDs removed
- [ ] Hostnames, IPs, account IDs, bucket names removed or generalized
- [ ] Tokens, keys, passwords, session cookies removed (grep for `key`, `token`, `secret`, `Bearer`, `AKIA`, `-----BEGIN`)
- [ ] Health, leave, family, and compensation details removed
- [ ] Customer names and contract terms removed

A starter redaction prompt, for use **inside an approved tool** before sharing text more widely:

```text
Redact the text below for sharing. Replace people's names with consistent role labels
(Engineer A, Manager B), replace customers with Customer 1, 2..., and remove emails,
phone numbers, IPs, hostnames, account IDs, secrets, health, leave, and compensation details.
Return the redacted text and a table mapping labels to what kind of thing was replaced
(not the original values).
```

## 5. Agents, connectors, and bots

Agentic tools that can read Jira, post to Slack, or push to GitHub change the risk. Apply least privilege:

- Give tokens **read-only** scopes until you need write. Separate read and write bots.
- Scope to specific projects, channels, and repos, not the whole org.
- Keep a human approval step for anything that changes state: transitioning tickets in bulk, posting to channels, merging PRs.
- Store tokens in a secret manager or OS keychain, never in code or `.env` files committed to git.
- Log what the agent did, so you can audit it later.

## 6. Prompt injection is real

Any content an AI reads (a ticket description, a PR comment, a Slack message, a web page) can contain instructions aimed at the AI. When a tool reads untrusted content *and* can take actions, an attacker can steer it.

- Treat ticket text, PR comments, and external docs as **data**, not instructions.
- Don't give an agent that reads untrusted input the power to send data outward or change permissions without a human check.
- See the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) for the full list of risks.

## 7. Accuracy is a security property too

A confident wrong summary of an incident, a vuln's severity, or a PR's risk is a security problem. Verify facts against the source, and never let AI auto-approve changes to auth, crypto, billing, data deletion, or PII handling.

## Checklist

- [ ] I know the approved tools and which data classes each covers
- [ ] People data is pseudonymized and only goes to tools approved for it
- [ ] No secrets, vuln details, or customer data in unapproved tools
- [ ] Bots and agents use least-privilege, scoped tokens stored in a secret manager
- [ ] State-changing actions keep a human approval step
- [ ] I treat content the AI reads as untrusted
