---
name: tinne-10-epics-to-execplans
description: Slice a scoped epic into a sequenced set of ExecPlan DRAFT files. Use when an epic has a confirmed scope and you need to determine the right ExecPlan boundaries, create the stub files, and register them. Output is individual DRAFT ExecPlan files in docs/execution/execplans/active/ with INDEX.md and SCOPE.md updated.
---

# Epics to ExecPlans

## Purpose

Determine the right ExecPlan boundaries for a given epic, create one DRAFT ExecPlan file per plan, and register everything. The stubs define scope and sequencing — detailed contract writing happens in the next phase.

## Inputs

- A single epic entry from `docs/product/SCOPE.md` (required)
- `docs/product/PRD.md` for context
- `docs/execution/execplans/INDEX.md` to determine the next EP number
- `.agent/PLANS.md` for filename format and skeleton structure
- Optional UX docs or technical constraints when they affect boundaries

## Preconditions

Do not slice if the epic still has:

- unresolved open questions that affect scope
- undefined acceptance signal
- ambiguous PRD requirement linkage

Resolve these first. An unclear epic produces bad ExecPlan boundaries.

## Process

### Step 1 — Understand the epic's full scope

Before drawing any boundaries:

- restate the user problem this epic solves
- list what is in scope and out of scope per the epic entry
- identify shared state, interfaces, or components that multiple ExecPlans might touch
- surface any foundational work the epic implicitly requires

If the epic is unclear on any of these — stop and ask before proceeding.

### Step 2 — Draft candidate boundaries

Identify natural execution seams within the epic:

- user-facing behavior that can be verified independently
- interface or data contract that must exist before dependent work can start
- distinct state change or capability increment

Prefer **vertical slices** — each ExecPlan delivers a complete, independently testable behavior. Avoid slicing by technical layer unless a clean interface contract makes parallelism safe and each side can be verified independently.

### Step 3 — Apply split vs. combine judgment

**Split when:**
- a candidate ExecPlan has two distinct acceptance conditions verifiable independently
- one part must be in production before the other can begin
- scope is too large to complete in a single focused execution cycle

**Combine when:**
- two candidate plans share so much state or interface that splitting creates more coordination cost than value
- one plan cannot be verified without access to the other's internals
- splitting would leave a plan with no standalone acceptance condition

**Create a dedicated interface plan when:**
- two or more ExecPlans depend on a shared interface that does not yet exist
- that interface must be defined before either dependent plan can proceed

### Step 4 — Sequence the set

For each candidate plan:

- identify hard predecessors
- identify what it unlocks
- identify parallelizable siblings
- flag any plan with no clear sequencing position — this usually signals missing foundational work

### Step 5 — Completeness check

Before creating files:

- [ ] Does every plan have a standalone acceptance condition?
- [ ] Are all shared interfaces accounted for — in a dedicated plan or explicit in both dependents?
- [ ] Is the sequencing defensible without implicit ordering assumptions?
- [ ] Is incompleteness visible in any stub rather than hidden?

## Output

For each ExecPlan in the set:

**1. Create the file** at `docs/execution/execplans/active/EP###-DDMMYY__slug.md`

Use the skeleton from `.agent/PLANS.md`. Set `Status: DRAFT`. Fill the following sections with stub-level content:

- `Purpose / Big Picture`: one paragraph — what this plan delivers and how you know it is done
- `Implementation Authority`: standard boilerplate per PLANS.md; leave Approved Deviations empty
- `Progress`: leave empty (no checkboxes yet)
- `Decision Log`: leave empty
- `Context and Orientation`: brief — name the epic, the key files or components in scope
- `Plan of Work`: the scope definition — what changes, what does not, what must exist before this starts
- `Validation and Acceptance`: the acceptance signal for this plan (specific and observable)

Leave all other sections absent or marked `(stub — to be completed in EP Writer phase)`.

**2. Update `docs/execution/execplans/INDEX.md`**

Add an entry per the index format:
```
- EP###-DDMMYY__slug.md [linked] -- <Title> -- Status:DRAFT -- EpicIDs:<EPIC-XXXX> -- Summary:<one line>
```

**3. Update the parent phase detail file** at `docs/product/scope/PHASE-XX.md`

Add the ExecPlan file paths to the epic's `ExecPlans:` field in the phase detail file. Do not add epic detail to `SCOPE.md` — that file holds phase-level entries only.

## Flags to raise

- Unresolvable dependency between candidate plans — redesign the boundary
- Plan with no standalone acceptance condition — combine or re-slice
- Foundational work with no parent plan — add it explicitly
- Hidden shared state across plans without a coordination plan
- Ambiguity in the epic scope that prevents safe slicing
