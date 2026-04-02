---
name: tinne-09-prd-to-epics
description: Slice a validated PRD into sequenced epics organized by phase, write lean phase entries into SCOPE.md, and create per-phase detail files under docs/product/scope/. Use when moving from a finalized PRD to an epic structure ready for ExecPlan work. Do not use if the PRD still has unresolved scope, ambiguous user problems, or open major assumptions.
---

# PRD to Epics

## Purpose

Transform a validated PRD into a set of sequenced epics, organized by phase. Output is two things: lean phase entries in `docs/product/SCOPE.md` (IDs and links only) and per-phase detail files under `docs/product/scope/` (where epic detail lives).

## Inputs

- `PRD.md` (required)
- `docs/product/SCOPE.md` (read before writing — it may already have phases)
- Optional UX docs when flow boundaries affect slicing seams

## Preconditions

**Doc sync audit check:** Before proceeding, scan the project root and `docs/` for any `.md` file whose name or content contains "audit" or "doc-sync" or "doc_sync". If no such file is found, ask the user: *"I couldn't find a doc sync audit report. The ideation doc audit (`tinne-08-doc-sync-audit`) should complete with a READY signal before decomposition starts. Has it been run? If so, point me to the file — otherwise run it first."* If the user confirms it was done but no file exists, proceed with a visible warning.

Do not slice if the PRD is still ambiguous about:

- the user problem being solved
- scope boundaries
- major assumptions
- core scenarios

If any of these are unresolved, send the work back to the PRD phase.

## Process

### Step 1 — Understand before slicing

Read the full PRD. Establish:

- the user problem and target outcome
- what is in scope and out of scope
- constraints and non-negotiables
- what must not break
- unresolved assumptions that could distort epic boundaries

If the input is unclear on any of these — stop and ask before proceeding.

### Step 2 — Identify phases

Determine whether the epics naturally group into time-bounded phases. A phase is a group of epics that together achieve a meaningful outcome milestone with a verifiable success signal.

Do not create phases for their own sake. If the epics form a single coherent delivery, one phase is correct.

### Step 3 — Find natural epic seams

Slice along boundaries that create independently deliverable value increments:

- user journey segment
- distinct capability boundary
- demonstrable outcome a user or stakeholder can verify

Prefer **vertical slices** — each epic delivers a complete, testable behavior end-to-end. Avoid slicing by technical layer or team structure. Avoid epics that exist only to hold technical chores; if infrastructure is needed, make its dependency on a user-facing epic explicit.

### Step 4 — Map PRD references per epic

For each epic, identify which PRD functional requirements (`FR-XXX`) it delivers. Every epic must have at least one PRD ref. If an epic cannot be linked to a PRD requirement, it either is missing from the PRD or does not belong in scope.

### Step 5 — Sequence and map dependencies

For each epic:

- identify hard dependencies (what must exist before this epic starts)
- identify what this epic unlocks
- confirm the phase ordering reflects these dependencies

### Step 6 — Completeness check

Before writing output:

- [ ] Does every epic have a clear outcome and acceptance signal?
- [ ] Does every epic link to at least one PRD requirement?
- [ ] Are dependencies named explicitly — no implicit sequencing?
- [ ] Can each epic be understood without reading the others?
- [ ] Is incompleteness visible rather than hidden?

## Output

Two writes per phase.

---

**1. Update `docs/product/SCOPE.md`** — lean phase entry only, no epic detail:

```
### PHASE-XX: <name>

Status: PLANNED
Objective: <what this phase achieves>
Success signal: <observable signal that the phase is complete>
Epics:
- `EPIC-XXXX`
- `EPIC-XXXY`
Detailed scope: [docs/product/scope/PHASE-XX.md](scope/PHASE-XX.md)
```

Do not add epic detail to SCOPE.md. Epic IDs and the link to the detail file are all that belongs here.

---

**2. Create `docs/product/scope/PHASE-XX.md`** — all epic detail lives here:

```
# PHASE-XX: <name>

Status: PLANNED

Objective: <what this phase achieves>

Success signal: <observable signal that the phase is complete>

## EPIC-XXXX: <title>

Status: PLANNED
Outcome: <what the user can do or experience after this epic ships>
PRD refs: FR-XXX, FR-XXX
Acceptance signal: <specific, observable behavior that marks this done>
ExecPlans: (none yet)
Dependencies: <epic IDs or "none">
Notes: <open questions or constraints — omit if empty>
```

One file per phase. All epics for that phase go in the same file.

---

After writing both, verify that each epic ID listed in SCOPE.md has a matching entry in its phase detail file.

## Flags to raise

- Unresolvable dependency between candidate epics — redesign the boundary
- Epic with no linkable PRD requirement — add to PRD or drop the epic
- Epic too large to treat as a single shippable slice — split it
- Hidden shared state across epics without a coordination plan
- Ambiguity that blocks safe slicing
