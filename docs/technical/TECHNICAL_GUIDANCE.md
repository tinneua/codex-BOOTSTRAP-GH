# TECHNICAL_GUIDANCE

## Definition
Purpose: technical operating policy for implementation quality and delivery reliability.

What belongs here:
- engineering principles and design constraints
- QA strategy and test depth
- CI policy and required checks
- CD and release gates
- reliability, observability, and security rules

What does not belong here:
- product prioritization or epic sequencing
- per-feature implementation plans
- UI-level content specs

## 1) Engineering Principles

- Prefer small, cohesive, reviewable changes.
- Optimize for correctness first, then performance.
- Fail loudly on unexpected states; do not hide errors.
- Keep module boundaries explicit and stable.

## 2) Implementation Standards

- Use clear naming and predictable interfaces.
- Avoid silent fallbacks and empty error handlers.
- Introduce dependencies only with explicit justification.
- Update impacted docs in the same change set.

## 3) QA Strategy

- Validate at unit, integration, and end-to-end levels as applicable.
- Cover happy paths, edge cases, and failure modes.
- Add regression tests for every fixed bug.
- Capture reproducible verification steps.

## 4) CI Policy (Pull Request Gates)

Minimum required checks:
- build succeeds
- lint passes
- tests pass
- security/dependency scan passes (if configured)

## 5) CD and Release Policy

- Deploy only from green CI.
- Use staged rollout where feasible.
- Keep rollback instructions current.
- Verify post-deploy health checks and key user journeys.

## 6) Reliability and Observability

- Every critical flow should have logs, metrics, traces, or equivalent observability.
- Alerting should map to actionable runbook steps.
- Record incidents and mitigations in project-operational records.

## 7) Security and Dependency Hygiene

- Least privilege by default.
- No secrets in code or logs.
- Track dependency risk and upgrade posture.
- Document exceptions and compensating controls.

## 8) Definition of Done (Technical)

A change is technically done when:
- acceptance criteria are demonstrably met
- automated and manual verification pass
- documentation is updated
- operational impact is addressed
