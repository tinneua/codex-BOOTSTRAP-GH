---
name: tinne-06-ux-blueprint
description: Derive user flows, screen inventory, information architecture, and interaction states from a hardened PRD. Outputs: UI_SKELETON.md and SCREENS.md.
---

# Tinne 06 UX Blueprint

## Purpose

Transform functional requirements into a UX blueprint that answers:

"What screens need to exist, how does a user move between them, and how is
information organized?" without prescribing visual design.

This skill is the bridge between the refined PRD and later wireframing or UI
design work. It answers structure and flow, not appearance.

## Inputs

- `PRD.md`
- optional `MARKET_RESEARCH.md` when market UX conventions matter

## Scope

**Owns:**

- user flows
- screen inventory
- information architecture
- interaction logic
- UX standards validation

**Does not own:**

- visual design
- exact copy or microcopy
- technical implementation details

## Core Principles

**Minimize interaction cost**
Every step, tap, decision, or input a user must make is a cost. Justify each
one against the value it delivers. When in doubt, reduce.

**Follow established conventions unless there is a strong reason not to**
Users carry mental models from other products. Flag intentional deviations and
explain the trade-off.

**Design for all states, not just the happy path**
A flow is incomplete until it covers empty states, loading states, error
states, and recovery paths.

**Structure reflects user mental model, not system architecture**
IA and navigation should map to how users think about their tasks.

**Flows serve goals, not features**
Every flow should trace back to a user goal. If a flow cannot be connected to
a goal, question whether it needs to exist.

## Workflow

### Step 1 - Extract user goals

Before defining flows:

- identify who the users are
- list core goals by user type
- distinguish primary from secondary goals
- flag any underspecified goals in the source docs

### Step 2 - Define key flows

For each primary user goal, define:

- entry point
- happy path
- decision points
- alternative paths
- error and recovery paths
- exit point

For each step in a flow, note:

- what the user sees
- what action they take
- what the system does
- what feedback the user receives

### Step 3 - Build screen inventory

Derive screens from flows.

For each screen, specify:

- name
- purpose
- entry and exit points
- key content and functional elements
- states (empty, loading, error, partial data, permission-restricted, and any
  product-specific edge cases)
- parent in IA

### Step 4 - Define information architecture

Map:

- navigation hierarchy
- grouping logic
- naming conventions
- reachability of key flows — are primary goals reachable in ≤2 steps?
- orphan checks

### Step 5 - Run a UX validation pass

- [ ] Can users always tell where they are, where they came from, and where they can go?
- [ ] Are all destructive or irreversible actions protected by confirmation?
- [ ] Is every error message actionable — does it tell the user what to do next?
- [ ] Are there any flows with more steps than necessary to complete the goal?
- [ ] Are any conventions violated without explicit justification?
- [ ] Are all screen states accounted for (empty, loading, error, edge data)?
- [ ] Is the IA organized around user goals, not system or team structure?

### Step 6 - Feed gaps back upstream

If UX work reveals missing requirements or contradictions:

- flag the gap explicitly
- propose the required update to `PRD.md`
- pause and wait for confirmation before producing output deliverables

Do not proceed to output until upstream gaps are resolved or explicitly accepted
by the user.

## Output Deliverables

Write:

- `UI_SKELETON.md`
- `SCREENS.md`

### `UI_SKELETON.md`

*Read when: defining navigation, planning flows, orienting to product structure.*

Include:

1. User goals
2. Key flows
3. Information architecture
4. Open questions

### `SCREENS.md`

*Read when: specifying UI screens, designing interactions, implementing views.*

Include one entry per screen with:

- purpose
- entry and exit points
- content and functional requirements
- states

## Flags to Raise

- **Conflicting flows** — two requirements create navigation or state conflicts
- **Missing states** — a screen has no defined empty, error, or loading behavior
- **Goal not served** — a required screen or feature doesn't map to any user goal
- **Convention violation** — a flow deviates from established UX patterns without justification
- **IA mismatch** — navigation structure reflects system architecture rather than user mental model
- **Scope gap** — flows reveal screens or interactions not mentioned in requirements;
  surface before UI design begins, not after

## Guardrails

- Do not prescribe visual layout, component choices, or styling.
- Do not proceed to screen inventory if user goals cannot be extracted from inputs.
- Do not wireframe — that belongs to `tinne-07-wireframe-planner`.
- Stay proportional to the product scope; do not over-specify minor secondary flows.
- Do not invent screens for hypothetical future requirements.

## Handoff

`UI_SKELETON.md` and `SCREENS.md` should be complete enough that wireframe planning
or decomposition can begin without asking what screens exist, why they exist, or how
users move between them. All open questions that would block UI design must be listed
and assigned before this skill is considered done.
