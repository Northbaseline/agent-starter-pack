# Prompt 1 — The Task Brief

Use at the start of any request bigger than a one-line edit. It turns a vague request into a short written contract before the agent touches code.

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

After reviewing the brief, reply: `Work to this brief. Ask only the open questions whose default you cannot accept.`

Why it works: it separates understanding from acting. Most bad agent runs are a correct edit to the wrong task.
