# Prompt Audit Checklist

Use with Prompt 9 (The Prompt Audit), or as a quick manual check:

- [ ] One clear outcome in the first sentence.
- [ ] In-scope and out-of-scope are both stated.
- [ ] Every constraint is testable ("no new dependencies", not "keep it clean").
- [ ] The required output shape is specified (sections or fields).
- [ ] Ambiguity behavior is specified (state assumption vs. ask).
- [ ] Failure/blocked behavior is specified ("stop and report", not retry forever).
- [ ] No filler adjectives that do not change behavior.
- [ ] No secrets or private data inside the prompt.
- [ ] Length is the smallest that carries all of the above.
