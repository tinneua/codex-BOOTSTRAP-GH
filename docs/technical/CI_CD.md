# CI/CD

Meta:
- Kind: technical
- Status: SCAFFOLD
- Source of truth for: branch, PR, CI, and release policy
- Read when: defining merge readiness, required checks, or release workflow
- Related: `docs/technical/TECHNICAL_GUIDANCE.md`, `docs/technical/TESTING.md`

## Purpose

This document defines how changes should move from task branch to `main`, what CI must prove before merge, and what release automation should do once the project is ready to ship.

Keep this document practical. `TECHNICAL_GUIDANCE.md` holds high-level policy. This file is the operational contract.

## Branching and Merge Policy

- Use short-lived feature branches from `main`.
- Agent-created implementation branches should use the `codex/` prefix and task-specific names.
- Confirm branch hygiene before implementation starts.
- Changes should reach `main` only through pull requests once branch protection is configured.

Recommended protection rules for `main`:

- require pull requests before merge
- require required status checks to pass
- require at least one review before merge
- dismiss stale approvals on new commits
- block force-pushes

## Pull Request Requirements

Every implementation PR should include:

- the scoped code or docs changes
- matching doc updates when architecture, execution state, or technical policy changed
- relevant ExecPlan lifecycle updates when a slice is completed or re-scoped
- verification evidence in the PR description or linked CI run

## Required CI Checks

Minimum recommended checks:

1. build succeeds
2. tests pass
3. lint and format checks pass when configured
4. security or dependency scan passes when configured
5. documentation consistency checks pass when ExecPlans or scope links move

Add project-specific checks here once the stack is known, for example:
- project generation checks
- release-build verification
- binary guard checks
- migration safety checks

## Local Pre-Merge Checklist

Until CI exists, developers should run the equivalent checks locally before merge. Replace these placeholders with the actual project commands:

```bash
<build command>
<test command>
<lint command>
<format or static-analysis command>
```

## Release and CD Policy

- Merge only from green CI unless an explicit documented exception is approved.
- Use staged rollout where feasible.
- Keep rollback or revert instructions current.
- Document approval steps for any release process that is not fully automated.

## Recommended Workflow Layout

Prefer a small set of clear workflows over many overlapping ones:

- one PR workflow for required checks
- one release workflow for tags or manual dispatch
- one optional docs-policy workflow if documentation consistency deserves a separate lightweight gate

## Failure Handling Policy

If CI fails:

- do not merge on red
- do not bypass a failing required check without an explicit documented exception
- prefer fixing root cause over weakening the gate

If a gate is flaky, stabilize it or narrow it with evidence. Do not leave unstable checks in place long enough to train the team to distrust CI.
