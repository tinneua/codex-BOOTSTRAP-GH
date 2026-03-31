# Testing Scope Policy

Meta:
- Kind: technical
- Status: SCAFFOLD
- Source of truth for: test-scope selection during implementation versus integration verification
- Read when: running validation for an active ExecPlan
- Related: `docs/technical/TECHNICAL_GUIDANCE.md`, `docs/technical/CI_CD.md`, `.agent/PLANS.md`

## Purpose

This document defines a strict test-scope model so implementation loops stay fast and focused while broader integration verification happens at the right time.

The default is targeted validation, not the broadest possible test run.

## Scope Levels

### `L1`: Targeted iteration

Use this during normal implementation and bug fixing.

- Run only tests directly related to the active slice.
- Prefer narrow selectors or filtered commands when the toolchain supports them.
- Fix failures before broadening scope.

### `L2`: Feature hardening

Use this when the slice is mostly complete and you want wider confidence around the feature area.

- Run the full feature-related unit and integration subset.
- Still prefer filtered or scoped commands over whole-suite runs when practical.
- Use only when explicitly requested by the user or explicitly declared in the active ExecPlan phase.

### `L3`: Integration verification

Use this only as a final gate.

- Run broad integration coverage or full relevant suites.
- Use when a plan explicitly calls for final verification or the user approves broad validation.

## Command Contract

Use the narrowest command the project toolchain supports.

Examples:

```bash
pytest tests/path/test_feature.py::test_specific_case
vitest run src/feature/foo.test.ts
xcodebuild test ... -only-testing:Target/TestCase/testMethod
go test ./pkg/feature -run TestSpecificCase
cargo test feature_module::specific_case
```

Broader examples for `L2` or `L3`:

```bash
pytest tests/path
vitest run src/feature
go test ./...
cargo test
```

## Guardrails

- Do not silently escalate from `L1` to `L2` or `L3`.
- Announce intended level before running broader validation when the scope changes materially.
- If the user provides a custom `L1/L2/L3` matrix for an ExecPlan, follow it exactly.

## Per-Plan Override

If a project or plan needs a custom testing matrix, copy it into the active ExecPlan under `Test Scope Declaration` and treat it as binding for that slice.
