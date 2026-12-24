# Agent Starter Pack — Free Sample

A small, copy-paste starter kit for developers using CLI coding agents. This repository contains the free sample of **Agent Starter Pack** by **Northbaseline**: two prompts plus a short `AGENTS.md` template and a prompt audit checklist.

The problem it addresses: CLI agents are fast but inconsistent — they edit before planning, guess when a command fails, and report success without running the check. These prompts add a small discipline layer around that: a written task brief and hypothesis-first debugging.

## What's inside

- [`prompts/task-brief.md`](prompts/task-brief.md) — turn a vague request into a concrete brief before coding.
- [`prompts/hypothesis-first-debugging.md`](prompts/hypothesis-first-debugging.md) — rank three hypotheses, test the cheapest one, quote the output.
- [`templates/AGENTS.md`](templates/AGENTS.md) — a short operational checklist template for a repository.
- [`checklists/prompt-audit.md`](checklists/prompt-audit.md) — a quick manual checklist for improving a prompt.

## Copy-paste example

Paste this into your CLI agent at the start of a non-trivial task:

```text
Do not start coding yet. Turn my request into a task brief.

Request: <paste your request>

Return exactly this structure:
- Goal: one sentence, written as the user-visible outcome.
- In scope: 3-7 bullets of what must change.
- Out of scope: 2-5 bullets of what must not change or be touched.
- Constraints: rules, style, compatibility, files not to edit, limits.
- Acceptance checks: concrete commands, tests, or observations that prove it works.
- Open questions: at most 3; for each, give your recommended default.
- Stop conditions: what should make you stop and ask instead of guessing.

Rules:
- If the request is ambiguous, choose the most likely reading, state it as an assumption, and continue.
- Do not propose a design or a plan yet.
- Keep the whole brief under 200 words.
```

Then reply: `Work to this brief. Ask only the open questions whose default you cannot accept.`

## Quickstart

1. Copy a prompt from `prompts/` and paste it into your agent.
2. Replace anything in `<angle brackets>`.
3. Keep the agent's output in your task notes.
4. For a new repository, copy `templates/AGENTS.md` and fill in the sections.

Works with plain-text CLI agents such as OpenCode, Claude Code, Codex CLI, Cursor CLI, Gemini CLI, and similar tools. No plugins or dependencies.

## Links

- **Full pack (12 prompts, 2 workflows, templates):** see the Northbaseline organization profile for the current product link.
- **Fixed-scope repository audit service:** see the Northbaseline organization profile for the current listing link.

## Licence

MIT. See [LICENSE](LICENSE).

Not affiliated with OpenCode, Anthropic, OpenAI, Google, Cursor, or any other mentioned tool. Product names are trademarks of their owners.

## Topics

`ai-agents`, `coding-agents`, `prompts`, `agents-md`, `cli`
