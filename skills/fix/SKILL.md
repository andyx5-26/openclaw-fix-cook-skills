---
name: fix
description: "Investigate and fix code bugs with scout, diagnosis, risk gates, and verification artifacts."
---

# Fix

Use when Sếp asks to debug, repair, or root-cause a code/runtime failure.

## Non-negotiables

- Do not propose or implement a fix before completing **Scout** and **Diagnose**.
- If 3 fix attempts fail, stop patching. Treat it as possible architecture/design issue and escalate with evidence.
- High-risk fixes must stop for human approval before finalize/commit/ship/deploy.
- Claims need evidence. Root cause needs log/error, code path/file:line, and reproduction or verification.

## Workflow

1. **Intake**
   - State exact symptom as observed.
   - Identify requested outcome and affected flow.

2. **Scout** before hypotheses or user questions unless genuinely blocked:
   - project type, language, framework
   - symptom file and direct caller/dependent
   - related tests
   - last 20 commits touching relevant files
   - existing repo patterns/conventions for similar fixes

3. **Diagnose**
   - Reproduce deterministically when possible.
   - Compare expected vs actual behavior.
   - Trace evidence chain to root cause.
   - Answer: exact symptom, reproduction steps, expected vs actual, root cause + file:line, why now, blast radius.

4. **Risk gate**
   - Classify risk: low / medium / high.
   - High risk includes auth, billing, data migration, deployment, public API contract, destructive ops, security, broad refactor, production runtime.
   - If high risk: stop before final mutation/ship and ask approval with evidence.

5. **Implement minimal fix**
   - Match existing codebase convention over textbook ideal.
   - Keep scope surgical. Do not opportunistically refactor.

6. **Verify**
   - Run targeted test/repro first.
   - Run impacted tests or broader validation when blast radius requires.
   - Record before/after evidence.

7. **Review and decide**
   - Check acceptance, regression, contracts, and reachable edge cases.
   - Decide PASS, PASS_WITH_RISK, or BLOCKED.

## Required artifacts for hard stages

Before ship/push/PR/deploy, create or update artifacts under a task-local folder such as `.openclaw-artifacts/fix-<slug>/`:

- `context-snippets.json`: task, acceptance criteria if known, touchpoints, public contracts, blast radius, scout summary
- `risk-gate.json`: risk level, reasons, auto-stop needed, human approval status
- `verification.json`: commands run, pass/fail, before/after evidence
- `review-decision.json`: PASS/PASS_WITH_RISK/BLOCKED, critical count, regression proof
- `adversarial-validation.json`: disproven claims, unverified claims, reachable regressions

Artifact generation may retry once. If it fails again, escalate; do not bypass.

## Output

Keep final concise:

- root cause with file:line
- what changed
- verification run and result
- remaining risk or `không thấy lỗi còn lại trong phạm vi đã test`
