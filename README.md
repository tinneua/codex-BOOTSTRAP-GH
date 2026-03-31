Bootstrap structure and working agreements for new projects. This repo is intentionally generic and should be copied, then expanded with project-specific detail rather than treated as complete documentation on its own.

# Project Documentation System

This repository uses a strict separation:

- `.agent/` = agent operating mechanics
- `docs/` = project knowledge

Goal: a new out-of-context agent should be able to identify current state, scope, and next actions in minutes with minimal token usage.

`AGENTS.md` is the operating contract. This file is the navigation map.

## Catch-up path (recommended)

1. `.agent/CONTINUITY.md`
2. `docs/execution/execplans/INDEX.md`
3. Active ExecPlan in `docs/execution/execplans/active/`
4. `docs/product/SCOPE.md` (only if reprioritizing or checking dependencies)
5. `docs/product/PRD.md`, `docs/technical/TECHNICAL_GUIDANCE.md`, and `docs/technical/TESTING.md` as needed

## Quick "where do I look?"

- What is the current goal or next actions? -> `.agent/CONTINUITY.md`
- What is the active implementation plan? -> `docs/execution/execplans/active/*` via `docs/execution/execplans/INDEX.md`
- What defines product intent and requirements? -> `docs/product/PRD.md`
- What defines current phase, epic, and ExecPlan linkage? -> `docs/product/SCOPE.md`
- What defines technical policy and release discipline? -> `docs/technical/TECHNICAL_GUIDANCE.md` and `docs/technical/CI_CD.md`
- What test scope should I run for this slice? -> `docs/technical/TESTING.md`
- What defines architecture boundaries? -> `docs/technical/ARCHITECTURE.md`
- What defines design behavior and reusable UI rules? -> `docs/design/UI_SKELETON.md`, `docs/design/SCREENS.md`, and `docs/design/DESIGN_SYSTEM.md`
- Where does background research live? -> `docs/research/` until promoted into canonical docs

## Document ownership

`AGENTS.md`
- Purpose: operating contract for agents.
- Put here: workflow rules, update discipline, discussion protocol, escalation rules.
- Do not put here: product requirements, detailed design handoff, feature-level implementation specifics.

`.agent/CONTINUITY.md`
- Purpose: compact current-state handoff.
- Put here: goal, now, next, blockers, active plan, and key receipts.
- Do not put here: long rationale, full plan detail, or duplicated scope and PRD text.

`.agent/PLANS.md`
- Purpose: ExecPlan format and lifecycle contract.
- Put here: naming, required sections, authority rules, archive rules, and linkage rules.
- Do not put here: feature requirements or project roadmap content.

`docs/product/PRD.md`
- Purpose: product intent and requirements baseline.
- Put here: problem, users, goals, success metrics, requirements, non-goals, assumptions.
- Do not put here: task breakdowns, CI/CD procedures, or implementation logs.

`docs/product/SCOPE.md`
- Purpose: planning map from phases to epics to ExecPlans.
- Put here: phase objectives, epic outcomes, status, PRD references, and ExecPlan links.
- Do not put here: deep technical design or minute-by-minute execution history.

`docs/product/scope/`
- Purpose: optional per-phase detail files when `SCOPE.md` becomes too dense.
- Put here: per-phase epic detail, dependencies, acceptance signals, and linked ExecPlans.
- Do not put here: feature implementation instructions.

`docs/technical/TECHNICAL_GUIDANCE.md`
- Purpose: high-level technical policy.
- Put here: engineering principles, QA policy, release discipline, reliability, security.
- Do not put here: project-specific CI workflow mechanics when those deserve their own file.

`docs/technical/CI_CD.md`
- Purpose: concrete branch, PR, CI, and release contract.
- Put here: required checks, branch policy, merge policy, local pre-merge checklist, release gates.
- Do not put here: feature scope or product prioritization.

`docs/technical/TESTING.md`
- Purpose: test-scope policy for implementation and integration.
- Put here: validation levels, escalation rules, and project-specific test matrices when needed.
- Do not put here: broad architectural rationale.

`docs/technical/TECH_DEBT.md`
- Purpose: open debt register.
- Put here: active, accepted non-blocking debt that should remain visible for planning.
- Do not put here: resolved debt history if archived ExecPlans already capture it.

`docs/technical/ARCHITECTURE.md`
- Purpose: system design and boundaries.
- Put here: components, interfaces, data flows, and constraints.
- Do not put here: task-specific implementation checklists.

`docs/design/UI_SKELETON.md`
- Purpose: navigation and major flow structure.
- Put here: information architecture, flow inventory, global state rules.
- Do not put here: final visual polish decisions.

`docs/design/SCREENS.md`
- Purpose: screen-level behavior.
- Put here: states, interactions, validation behavior, and accessibility expectations.
- Do not put here: architecture policy unrelated to UI behavior.

`docs/design/DESIGN_SYSTEM.md`
- Purpose: reusable design language.
- Put here: tokens, component rules, accessibility baselines, motion and content rules.
- Do not put here: sprint status or implementation sequencing.

`docs/execution/execplans/INDEX.md`
- Purpose: registry of active and archived ExecPlans.
- Put here: plan metadata, status, paths, and short outcomes.
- Do not put here: continuity narrative or next actions.

`docs/execution/execplans/active/*.md`
- Purpose: current implementation plans.
- Put here: self-contained execution specs that follow `.agent/PLANS.md`.
- Do not put here: generic repo policy that belongs in shared docs.

`docs/execution/execplans/archive/*.md`
- Purpose: immutable historical execution record.
- Put here: completed plans with outcomes and retrospective notes.
- Do not put here: new work-in-progress edits.

`docs/research/`
- Purpose: optional background research lane.
- Put here: candidate research, benchmark notes, and long-form exploration that has not yet been promoted into canonical docs.
- Do not put here: final decisions without promoting them into PRD, scope, design, or technical docs.

## Doc status labels (recommended)

- `FINAL`: canonical for the topic; read this first.
- `DRAFT`: active and evolving.
- `RESEARCH`: input material; not canonical.
- `SCAFFOLD`: starter template; not yet authoritative.
- `ARCHIVED`: historical only.

## Doc header template (recommended)

Add this near the top of docs when useful:

```text
Meta:
- Kind: <product|technical|design|execution|research|agent>
- Status: <FINAL|DRAFT|RESEARCH|SCAFFOLD|ARCHIVED>
- Source of truth for: <questions this doc answers>
- Read when: <when this doc matters>
- Inputs: <upstream docs, if any>
- Related: <adjacent docs>
```
