# Prompt 4 — Hypothesis-First Debugging

Use when something fails and the agent starts changing files by guesswork.

```text
Debug this failure using hypotheses. Do not make broad edits.

Error or symptom: <paste the exact error and what you expected>

Steps:
1. Restate the failure in one sentence, with the exact error text quoted.
2. List 3 hypotheses, ranked by probability, each with a one-line reason.
3. For the top hypothesis, state the cheapest check that could falsify it.
4. Run that check. Quote the command and its actual output.
5. Rule the hypothesis in or out, then repeat for the next one.

Rules:
- One hypothesis tested at a time; no shotgun edits.
- If a check would take more than 2 minutes, choose a cheaper check.
- Do not fix anything until a hypothesis is confirmed or all three are ruled out.
- If confirmed, name the root cause and the smallest fix before editing.
```

Why it works: it turns "try changes until it passes" into an evidence loop and stops the agent from editing five files to remove one symptom.
