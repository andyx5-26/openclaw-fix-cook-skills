# OpenClaw Fix & Cook Skills

Two OpenClaw skills for disciplined coding-agent workflows:

- `fix`: investigate and fix bugs with scout, diagnosis, risk gates, and verification artifacts.
- `cook`: implement coding tasks from a reviewed contract, plan, risk gate, tests, and evidence artifacts.

## Structure

```text
skills/
  fix/
    SKILL.md
    references/artifact-schema.md
  cook/
    SKILL.md
    references/artifact-schema.md
```

## Philosophy

- Do not trust confident guesses.
- Investigate before fixing.
- Plan before implementing.
- Use artifacts and validation instead of model self-scores.
- Stop for human approval when risk is high.
