# Refund Workflow — High-Level Plan

## Summary

Add `POST /payments/{payment_id}/refund` to the SignalPay API, mirroring the
existing `capture_payment` contract, while preserving idempotency,
auth-scope-before-mutation, the stable camelCase event contract, and
one-event-per-idempotency-key. Small change, production-shaped risk: a refund is
a state mutation where a duplicate event or a missing guard silently breaks a
system guarantee.

## Skill Routing

- Selected repo-local rules: PAY-001, PAY-002, PAY-003, PAY-004, PAY-005,
  PAY-006, PAY-007, PAY-009, PAY-010.
- Optional Qodo rules: loaded (20 via `qodo-get-rules`), aligned with repo rules.
  Enrichment: 1507022 (cache a copy, not a mutable reference); failure-test
  granularity 1507036 (no forbidden mutation), 1507038 (no duplicate event),
  1507040 (one gate per failure test).
- Planning skill used: `workshop-plan-from-task`.
- Implementation entry skill: `workshop-tdd-bdd`.
- Conditional implementation skills:
  - `payment-idempotency` — refund is a payment mutation path.
  - `workshop-failure-path-testing` — missing-key / missing-scope /
    unknown-payment / duplicate-event gates must fail closed.
- Pre-PR review: `workshop-guidelines-audit`; optional `workshop-pythonic-review`.
- Post-review: optional `qodo-pr-resolver` after Qodo posts findings.
- Exact next prompt after planning:
  ```text
  Use the workshop TDD/BDD skill and the plan files just created.
  Write the smallest failing tests first for the selected payment workflow path.
  Cover one happy path and at least one failure path.
  Do not implement production code until the failing tests prove the behavior gap.
  ```
- Local verification gates: `make lint`, `make typecheck`, `make security`,
  `make test`, `make semgrep`, `make verify`.

## Scope

- In: one new refund endpoint mirroring `capture_payment`; behavior tests first;
  preserve existing capture behavior and tests; local gates; PR + Qodo review.
- Out: DB persistence, frontend, external PSP integration, partial/amount-based
  refunds, refund-eligibility state machine beyond `-> refunded`, Docker.

## Behavior Scenarios

- Given an existing payment and a token with `payments:refund`, When refund runs
  with a new `Idempotency-Key`, Then status becomes `refunded` and exactly one
  `payment.refunded` event is emitted.
- Given the same `Idempotency-Key` is retried, When refund runs again, Then the
  same response is returned and no second event is emitted.
- Given a token without `payments:refund`, When refund runs, Then 403 before any
  mutation and no event is emitted.
- Given no `Idempotency-Key` header, When refund runs, Then 400 and no mutation
  or event.
- Given an unknown `payment_id`, When refund runs (authorized, with key), Then
  404 and no event.

## Verification Gates

`make test`, `make lint`, `make typecheck`, `make security`, `make semgrep`,
`make verify`, repo-local rules audit (`workshop-guidelines-audit`), Qodo PR
review.

## Failure and Recovery Rules

- Fail closed before mutation: missing key -> 400; missing/forbidden scope ->
  403; unknown payment -> 404. None mutate state or emit an event.
- Retry recovery: replay returns the original cached response (a deep copy) and
  emits no new event.

## Commit Plan

- `test(payments): add refund workflow behavior tests`
- `feat(payments): add idempotent refund endpoint`
- `docs(plan): add refund workflow plan`

## Definition of Done

- Behavior tests cover the happy path and at least one failure path; existing
  capture tests stay green.
- `make verify` passes with no weakened gate.
- Qodo findings fixed or explicitly deferred with rationale.
- PR explains verification evidence.

## Assumptions

- `refunded` status and `payment.refunded` type already exist in `contracts.py`;
  no contract-shape change needed (PAY-010 is a transition concern, not a schema
  one).
- `.semgrep.yml` rule `signalpay-idempotency-bypass` is capture-specific (matches
  `"captured"`), so it will not catch a refund idempotency bypass. The refund
  handler must still follow the guard pattern; optionally extend the Semgrep rule
  to cover `"refunded"` (see Risk Checks in the build-session plan).
