# 10 · Local dashboards

EMs juggle Jira, GitHub, on-call, hiring, and people notes. A small local app that pulls what *you* care about into one screen can save an hour a day. With an AI coding tool, you can build one in an afternoon even if you haven't coded in years.

## When to use it

- You check the same 4-5 pages every morning
- Your org's official dashboards don't show what you need
- You want a private view (e.g. your own 1:1 follow-ups) that shouldn't be in a shared tool

## Why local

- **Data stays on your machine.** Good for people notes and anything sensitive.
- **No approval process** for a new SaaS tool (but do follow policy on API tokens).
- **Tailored**: exactly your queries, your layout.

## Ideas

| Dashboard | Data |
|---|---|
| Morning view | Blocked tickets, PRs waiting on review > 2 days, today's on-call, today's 1:1s |
| Sprint health | Committed vs done, scope added mid-sprint, carry-over |
| Review health | Time to first review, review load per person, PR size |
| Epic tracker | Each epic's progress, last update, risk flag you set by hand |
| Security work | Open vulns by severity and age vs SLA, security-labeled tickets |
| 1:1 follow-ups | Commitments from your notes, overdue items |

## Workflow

1. **Write the spec in plain English** (prompt 1). Be specific about data sources and what each panel shows.
2. **Pick a simple stack.** Good defaults: Python + Streamlit, or a single HTML page served by a tiny Python/Node script. Avoid anything that needs a database server.
3. **Build with an agentic coding tool** in a new folder. Let it scaffold, run, and fix.
4. **Read-only tokens** for Jira and GitHub, stored in your OS keychain or environment, never in the code. Add `.env` to `.gitignore`.
5. **Bind to localhost only.** Don't expose it on your network.
6. **Iterate** a panel at a time.

## Prompts

### 1. Spec → app

```text
Build a local dashboard app for me.
Stack: Python 3 + Streamlit, single file plus requirements.txt.
Data sources:
- Jira Cloud REST API, base URL from env JIRA_URL, email from JIRA_EMAIL, token from
  JIRA_TOKEN (read-only). Project key {{KEY}}.
- GitHub via the REST API, token from env GITHUB_TOKEN (read-only), repos {{list}}.
Panels:
1. Blocked or stale tickets: status = Blocked, or In Progress and not updated in 5 days.
2. PRs open > 2 days without a review, with author and age.
3. Tickets done in the last 7 days, grouped by epic (for my status report).
Requirements: cache API calls for 10 minutes, bind to localhost only, never log tokens,
handle API errors with a visible message, include a README with setup steps.
```

### 2. Add a panel

```text
Add a panel showing {{description}}. Use the existing API client functions. Show me
the diff before applying it.
```

### 3. Security review your own tool

```text
Review this app for security issues: token handling, logging of sensitive data,
network exposure, dependency risks, and injection in any queries. List fixes.
```

## Starter skeleton

```python
# dashboard.py — run with: streamlit run dashboard.py
import os
import requests
import streamlit as st

JIRA_URL = os.environ["JIRA_URL"]
AUTH = (os.environ["JIRA_EMAIL"], os.environ["JIRA_TOKEN"])

@st.cache_data(ttl=600)
def jira_search(jql: str):
    r = requests.get(
        f"{JIRA_URL}/rest/api/3/search/jql",
        params={"jql": jql, "fields": "summary,status,assignee,updated", "maxResults": 100},
        auth=AUTH,
        timeout=30,
    )
    r.raise_for_status()
    return r.json().get("issues", [])

st.title("Morning view")
st.subheader("Stale in-progress work")
for issue in jira_search('project = KEY AND status = "In Progress" AND updated <= -5d'):
    f = issue["fields"]
    who = (f.get("assignee") or {}).get("displayName", "unassigned")
    st.write(f'**{issue["key"]}** {f["summary"]} · {who} · updated {f["updated"][:10]}')
```

(Check the current Jira Cloud search endpoint in Atlassian's docs; it has changed over time.)

Streamlit binds to all interfaces by default; run with `streamlit run dashboard.py --server.address 127.0.0.1`.

## Pitfalls

- Tokens with write access "just in case."
- Committing `.env` or a token to git. Add a pre-commit secret scanner (e.g. gitleaks).
- Dashboards that become surveillance. Show work and flow, not per-person activity counts.
- Building a tool when a saved Jira filter would do.

## Checklist

- [ ] Read-only tokens, stored outside the code
- [ ] Localhost only
- [ ] `.env` gitignored; secret scanner on
- [ ] Shows flow and blockers, not individual "productivity"
