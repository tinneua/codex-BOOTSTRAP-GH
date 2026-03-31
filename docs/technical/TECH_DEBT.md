# Technical Debt Register

Meta:
- Kind: technical
- Status: SCAFFOLD
- Source of truth for: open technical debt that should stay visible for future planning
- Read when: deciding whether a non-blocking issue should remain visible after the current slice

## Purpose

This file tracks only open debt.

If a debt item is resolved and the owning ExecPlan or merge history already captures the fix well enough, remove it from this register rather than turning this file into a history dump.

## Open Items

No currently tracked open debt items.

Add a new entry here only when all of the following are true:

- the issue is real and accepted
- it does not block the current slice from shipping
- it should remain visible for future planning
- the owning active ExecPlan is not the right long-term home for it

## Entry Template

### `TD-###`

Severity:
Status: `OPEN`
Owner EP:
File or area:

**Problem:** What is wrong.

**Fix:** What should change.

**Why it matters:** Why this should stay visible.
