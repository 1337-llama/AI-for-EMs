# Contributing

Thanks for helping other engineering managers. Contributions from EMs in any domain are welcome.

## What makes a good contribution

- **Practical:** a workflow you've actually used, not theory.
- **Tool-neutral** where possible. Prompts should work in Claude, Codex, Gemini, or in-app AI like Slack AI, Rovo, and Notion AI. Name specific tools only when the workflow needs them.
- **Safe:** respects the principles in [Security & privacy](guides/01-security-and-privacy/). Never include real names, company data, customer data, code you don't have the right to share, or secrets, even in examples.
- **Honest about limits:** include pitfalls and where AI shouldn't be used.

## Adding a guide

1. Create `guides/NN-short-name/README.md` with the next free number.
2. Use this structure:

```markdown
# NN · Title

One paragraph: what this is and why an EM cares.

## When to use it
## Workflow
## Prompts
## Pitfalls
## Checklist
```

3. Use `{{placeholders}}` for anything the reader fills in.
4. Add it to the topic index in the [README](README.md).
5. If it was on the [roadmap](ROADMAP.md), remove it from there.
6. Run `python3 scripts/build_prompts.py` to regenerate the [`prompts/`](prompts/) folder. CI fails if you forget.

## Improving a guide

Small fixes (typos, better prompts, broken links) can go straight to a pull request. For bigger changes, open an issue first so we can discuss.

## Style

- Short paragraphs, plain language, second person ("you").
- Prompts in fenced `text` blocks, under a heading that names the prompt. Only `text` blocks are copied into `prompts/`; use `markdown` for templates and examples.
- Link between guides rather than repeating content.
