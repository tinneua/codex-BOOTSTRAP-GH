# SCOPE

## Definition

Purpose: map strategy to execution using a strict hierarchy.

Hierarchy:
- Phase: a time-bounded outcome group
- Epic: a shippable business slice inside a phase
- ExecPlan: an implementation blueprint for one technical delivery slice

Rule:
- ExecPlan is not an Epic.
- One Epic can be delivered by one or many ExecPlans.

What belongs here:
- phase definitions and objectives
- links to optional per-phase detail files under `docs/product/scope/`
- epic outcomes and status
- PRD requirement references
- linked ExecPlans per epic

What does not belong here:
- detailed implementation instructions
- technical policy
- narrative continuity log

## Phase Index

### PHASE-01: <name>

Status: `PLANNED | ACTIVE | DONE | BLOCKED`
Objective:
Success signal:
Detail file: `docs/product/scope/PHASE-01.md` (optional)
Epics:
- `EPIC-0001`

## Epic Catalog

### EPIC-0001: <title>

Status: `PLANNED | ACTIVE | BLOCKED | DONE`
Phase: `PHASE-01`
Outcome:
PRD refs: `FR-001`, `FR-002`
Acceptance signal:
ExecPlans:
- `docs/execution/execplans/active/EP###-DDMMYY__slug.md`
Dependencies:
Notes:

## Backlog Intake Rule

A new epic is valid only if it has:
- clear outcome statement
- PRD linkage
- acceptance signal
- initial execution path (existing or planned ExecPlan)
