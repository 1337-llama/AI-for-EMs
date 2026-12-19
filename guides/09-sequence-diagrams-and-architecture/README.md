# 09 · Sequence diagrams & architecture

A sequence diagram is the fastest way for an EM to understand how a request moves through a system, explain it to a stakeholder, or spot where security controls sit. AI tools that can read code can draft these in minutes. You verify them.

## When to use it

- Understanding a service or flow you inherited
- Explaining a design to a director, PM, or auditor
- Threat modeling: where are the trust boundaries, where is auth checked?
- Onboarding new engineers
- Reviewing a PR that changes a critical flow

## Tools

- **Mermaid** renders natively in GitHub markdown, many wikis, and Jira/Confluence plugins. Write diagrams as code so they live next to the system and are easy to update.
- **PlantUML** is an alternative with more layout control.
- An **agentic coding tool** (Claude Code, Codex, Gemini CLI, Copilot agent mode, Cursor, etc.) can read the repo and trace calls itself, which is far more accurate than pasting snippets into chat.

## Workflow

1. **Pick one flow**, with a clear start and end ("user logs in with SSO", "alert is ingested and routed").
2. **Give the tool the entry point** (route, handler, CLI command) and the repo.
3. **Ask for a Mermaid sequence diagram** with file references (prompt 1).
4. **Verify**: open each referenced file and check each arrow. Ask an engineer who owns it to review.
5. **Commit** the diagram next to the code (e.g. `docs/flows/login.md`) so it's reviewed like code.

## Prompts

### 1. Sequence diagram from code

```text
Trace the flow that starts at {{entry point, e.g. POST /api/login in
src/routes/auth.ts}} through to {{end, e.g. session cookie set}}.
Produce a Mermaid sequenceDiagram. Participants are services, modules, or external
systems. For each arrow, include the function name. Mark where authentication and
authorization checks happen, where data is persisted, and any external calls.
After the diagram, list each step with the file and line it came from.
If you're unsure about a step, mark it with a note "unverified".
```

### 2. Security view

```text
Using that diagram, mark the trust boundaries, where untrusted input enters, where
it's validated, where secrets are used, and what's logged. List the top 5 places an
attacker would probe and why.
```

### 3. Simplify for executives

```text
Rewrite this diagram for a non-technical audience: at most 5 participants, plain
names, and one-line labels. Keep it accurate.
```

### 4. Architecture overview

```text
Read this repository and produce: a one-paragraph summary of what the system does, a
Mermaid flowchart of the main components and data stores, the external dependencies,
and a list of the 5 most important files for a newcomer to read first.
```

## Example

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant API as API Gateway
    participant Auth as Auth Service
    participant IdP as Identity Provider
    participant DB as Session Store

    U->>API: POST /login
    API->>Auth: startLogin()
    Auth->>IdP: OIDC authorize redirect
    IdP-->>U: Login page
    U->>IdP: Credentials + MFA
    IdP-->>Auth: Authorization code (callback)
    Auth->>IdP: Exchange code for tokens
    Note over Auth: Validate ID token signature, issuer, audience, nonce
    Auth->>DB: createSession(userId)
    Auth-->>U: Set-Cookie (HttpOnly, Secure, SameSite)
```

## Pitfalls

- **Plausible fiction.** Models will draw the flow a typical app would have, not yours. The file/line references in prompt 1 are what make it checkable.
- **Stale diagrams.** Keep them in the repo and update them in the PRs that change the flow.
- **Too much detail.** If a diagram has 15 participants, split it.

## Checklist

- [ ] Every arrow traced to code
- [ ] Reviewed by an engineer who owns the flow
- [ ] Auth checks and trust boundaries marked
- [ ] Committed next to the code
