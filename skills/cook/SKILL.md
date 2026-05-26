---
name: cook
description: "Implement coding tasks from a reviewed contract, plan, risk gate, tests, and evidence artifacts."
---

# Cook

Use when Sếp asks to build, change, or implement code/features.

## Non-negotiables

- Do not write implementation code until there is a reviewed plan.
- `--fast` may skip deep research, not the plan.
- High-risk implementation must stop for human approval before finalize/commit/ship/deploy.
- Auto mode means proceed only when evidence is sufficient and risk is acceptable.

## Contract before plan

Collect or derive these 5 items. Ask only if a missing item blocks safe implementation.

1. **Expected output / artifact** — what Sếp will see or use.
2. **Acceptance criteria** — input/output or behavior that can be verified.
3. **Scope boundary** — what is explicitly not included this round.
4. **Non-negotiable constraints** — stack, file locations, naming, compatibility, conventions.
5. **Touchpoints** — modules/files/API contracts/data/contracts likely touched.

## Workflow

1. **Clarify contract**
   - Convert vague request into expected artifact + acceptance criteria.
   - State assumptions briefly if acting without more questions.

2. **Plan**
   - Produce a small implementation plan.
   - Include files/modules, tests, and verification signal.
   - Review the plan against scope boundary and constraints.

3. **Risk gate**
   - Classify low / medium / high.
   - High risk includes auth, billing, migrations, destructive ops, production runtime, security, public API contracts, broad refactor.
   - Stop for approval when high risk before irreversible/final stages.

4. **Implement**
   - Keep changes surgical and aligned with repo conventions.
   - Do not add architecture, fallback, abstraction, or cleanup outside scope.

5. **Test and verify**
   - Run targeted tests first.
   - Add or update tests when acceptance criteria require.
   - Run impacted/broader checks when touchpoints justify.

6. **Review**
   - Use reviewer/tester/debugger subagents for larger or production-risk work when available.
   - Check acceptance, regressions, public contracts, and docs/finalization needs.

7. **Finalize**
   - Produce artifacts for hard stages.
   - Decide PASS, PASS_WITH_RISK, or BLOCKED.

## Required artifacts for hard stages

Before ship/push/PR/deploy, create or update artifacts under `.openclaw-artifacts/cook-<slug>/`:

- `context-snippets.json`: task, acceptance criteria, touchpoints, public contracts, blast radius, scout/contract summary
- `risk-gate.json`: high-risk or not, reasons, auto-stop needed, human approval status
- `verification.json`: commands run, pass/fail, before/after evidence
- `review-decision.json`: PASS/PASS_WITH_RISK/BLOCKED, critical count, regression proof
- `adversarial-validation.json`: disproven claims, unverified claims, reachable regressions

No model score can approve work. Critical evidence blocks. Artifact generation may retry once; if it fails again, escalate.

## Output

Final answer should include:

- artifact/output created
- files changed
- verification run and result
- what is intentionally out of scope
- remaining risk, if any
