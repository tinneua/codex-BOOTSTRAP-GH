---
name: tinne-11-ep-writer
description: Promote a DRAFT ExecPlan stub to a complete, implementation-ready contract by following the PLANS.md protocol. Use when a stub has been reviewed and the scope is confirmed. Works one ExecPlan at a time. Requires .agent/PLANS.md to be readable.
---

# EP Writer

## Purpose

Take a DRAFT ExecPlan stub and produce a complete, verified ExecPlan contract. This skill is a harness around the project's ExecPlan protocol — it does not define what a good ExecPlan looks like; `.agent/PLANS.md` does that.

One ExecPlan at a time. Do not batch.

## Inputs

- A DRAFT ExecPlan file from `docs/execution/execplans/active/` (required)
- `.agent/PLANS.md` (required — read this before writing anything)
- The parent epic entry from `docs/product/SCOPE.md`
- `docs/product/PRD.md` for upstream intent and requirement references

## Pre-flight

Before writing anything:

1. Read `.agent/PLANS.md` in full. It is the contract for ExecPlan structure, required sections, formatting, and quality bar. Everything in that document applies.
2. Confirm the stub has a defined scope, acceptance signal, and no open questions that block writing the contract. If open questions exist — resolve them against the parent epic and PRD, or escalate before proceeding.

## Process

### Step 1 — Audit the stub

Read the DRAFT file. Identify:

- what scope is already defined
- what is missing or marked as stub placeholders
- any conflict between the stub's scope and the parent epic or PRD

Resolve conflicts explicitly. If a deviation from upstream docs is intentional, it must be recorded in `Approved Deviations / Reconciliations` per PLANS.md.

### Step 2 — Fill all required sections

Following PLANS.md, complete every required section:

- `Purpose / Big Picture`
- `Implementation Authority` (including authority order and any approved deviations)
- `Progress` (initial checklist of implementation steps)
- `Decision Log` (empty at start is fine — but the section must exist)
- `Context and Orientation`
- `Plan of Work`
- `Validation and Acceptance`

Add conditional sections only when they materially help execution, per PLANS.md guidance.

### Step 3 — Apply the PLANS.md quality bar

PLANS.md defines the bar explicitly. Before marking the plan ready, verify it meets the standard stated there: a lower-context, stateless agent or a human novice should be able to read this plan from top to bottom and produce a working, observable result.

Concretely check:

- [ ] Every required section is present and substantive — no stubs or placeholders remaining
- [ ] Every term of art is defined or avoided
- [ ] All interfaces, file paths, and module names are specific — no "similar to X"
- [ ] Validation and Acceptance describes observable behavior with specific inputs and expected outputs
- [ ] No section outsources a key decision to the reader
- [ ] The plan stands alone — no implicit knowledge from sibling plans assumed

### Step 4 — Update status and registration

When the plan passes the quality bar:

1. Set `Status: ACTIVE` in the plan file header
2. Update `docs/execution/execplans/INDEX.md` — change the entry from `Status:DRAFT` to `Status:ACTIVE`
3. Verify the parent epic in `docs/product/SCOPE.md` already links to this file — add the link if missing

## Flags to raise

- Scope too large for a single execution cycle — escalate to re-slice before continuing
- Interface required by this plan not defined anywhere — block until resolved
- Conflict between this plan and the parent epic that cannot be resolved here — escalate
- Open question in the stub that cannot be answered from PRD or epic — do not guess; escalate
