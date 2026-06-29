# Refund Workflow — Build-Session Execution Plan

## Summary

One short build session to implement the idempotent refund endpoint under the
quality gates, tests first.

## Starting State

- Branch: `feat/payment-workflow` (cut from `main`).
- Current local verification: starter `make verify` passes.
- Selected repo-local rule IDs: PAY-001, PAY-002, PAY-003, PAY-004, PAY-005,
  PAY-006, PAY-007, PAY-009, PAY-010 (PAY-008 N/A).
- Optional Qodo rules status: loaded (20 rules), aligned; enrichment 1507022.

## Implementation Skill Handoff

- Planning skill completed: `workshop-plan-from-task`.
- First implementation skill to run: `workshop-tdd-bdd`.
- Required implementation prompt:
  ```text
  Use the workshop TDD/BDD skill and the plan files just created.
  Write the smallest failing tests first for the selected payment workflow path.
  Cover one happy path and at least one failure path.
  Do not implement production code until the failing tests prove the behavior gap.
  ```
- Conditional skills to keep active: `payment-idempotency` (idempotency keys,
  auth-before-mutation, event shape, retry); `workshop-failure-path-testing`
  (missing-key, missing-scope, unknown-payment, duplicate-event gates).
- Review/remediation: `workshop-guidelines-audit`; optional
  `workshop-pythonic-review`; optional `qodo-pr-resolver`.

## Execution Steps

1. `make doctor`.
2. `make verify` on the clean starter.
3. Read `AGENTS.md` and `rules/README.md`.
4. Confirm `PAY-*` selection (001-007, 009, 010).
5. Optionally compare with Qodo rules (done; enrichment 1507022 noted).
6. Fill in the Implementation Skill Handoff (done above).
7. Run the `workshop-tdd-bdd` prompt from the handoff.
8. Write failing refund tests (happy + retry + failure paths).
9. Implement the smallest refund endpoint in `app.py`, mirroring `capture_payment`.
10. Run targeted tests.
11. `make verify`.
12. Run `workshop-guidelines-audit`.
13. Commit with Conventional Commits.
14. Push, open PR.
15. Inspect Qodo findings.
16. PR Resolver or manual remediation; re-run `make verify`.

## Test Plan

- Targeted: success-path refund (200, status `refunded`, one event); idempotent
  retry (identical response, `len(payment_events) == 1`); missing-scope failure
  (403, no event, no state change); missing-key failure (400). Mirror patterns in
  `tests/test_payments_api.py` (`client()`, `auth()`, `reset_state()`).
- Full: `make verify` (existing capture tests must stay green).

## Risk Checks

- Idempotency: cache key is `("refund", payment_id, idempotency_key)` — operation
  string `"refund"`, never reuse `"capture"`; store a `deepcopy` of the response
  (1507022).
- Auth scope: `require_principal(authorization, required_scope="payments:refund")`
  runs before any mutation.
- Event contract: emit via `build_payment_event(event_type="payment.refunded", ...)`;
  no hand-built dicts; camelCase aliases preserved by `response_model_by_alias=True`.
- Static analysis: Semgrep gap — `signalpay-idempotency-bypass` will not flag a
  refund bypass; optionally extend it to cover `"refunded"`.
- Secrets: none in plan, tests, or code.

## Completion Notes

Filled at the end of the build: local verification result, repo rules applied,
Qodo findings, remediation summary.
