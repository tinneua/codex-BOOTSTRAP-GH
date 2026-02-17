Toolset for codex that support my workflow. Contains basic instructions to be used for new project initialization. Could and should be adjusted and filled with project-related details

# Project Documentation System

This repository uses a strict separation:
- `.agent/` = agent operating mechanics
- `docs/` = product and engineering knowledge

Goal: a new out-of-context agent can identify current state, scope, and next actions in minutes with minimal token usage.

## Catch-up path (recommended)

1. `.agent/CONTINUITY.md`
2. `docs/execution/execplans/INDEX.md`
3. Active ExecPlan in `docs/execution/execplans/active/`
4. `docs/product/SCOPE.md` (only if reprioritizing or checking dependencies)
5. `docs/product/PRD.md` and `docs/technical/TECHNICAL_GUIDANCE.md` as needed

## Document ownership

`AGENTS.md`
- Purpose: operating contract and read order for agents.
- Put here: workflow rules, update discipline, canonical navigation.
- Do NOT put: product requirements, design specs, feature-level implementation details.

`.agent/CONTINUITY.md`
- Purpose: compact current-state handoff.
- Put here: goal, now, next, blockers, active plan, key receipts.
- Do NOT put: long rationale, full plan details, duplicated scope/PRD text.

`.agent/PLANS.md`
- Purpose: ExecPlan format and lifecycle contract.
- Put here: naming, required sections, archival rules, linkage rules.
- Do NOT put: feature requirements or project-specific roadmap content.

`docs/product/PRD.md`
- Purpose: business and product requirements baseline.
- Put here: problem, users, goals, success metrics, requirements, non-goals.
- Do NOT put: daily status, implementation task lists, CI/CD procedures.

`docs/product/SCOPE.md`
- Purpose: planning map from phases to epics to ExecPlans.
- Put here: phase objectives, epic outcomes, status, PRD references, ExecPlan links.
- Do NOT put: deep technical design or minute-by-minute execution logs.

`docs/technical/TECHNICAL_GUIDANCE.md`
- Purpose: technical policy (engineering, QA, CI, CD, reliability, security).
- Put here: coding standards, test strategy, quality gates, release rules.
- Do NOT put: product prioritization or UI copy decisions.

`docs/technical/ARCHITECTURE.md`
- Purpose: high-level system design and boundaries.
- Put here: components, interfaces, data flows, constraints.
- Do NOT put: implementation checklist per task.

`docs/design/DESIGN_SYSTEM.md`
- Purpose: reusable design language and component rules.
- Put here: tokens, component patterns, accessibility conventions.
- Do NOT put: backlog status or sprint tasks.

`docs/design/UI_SKELETON.md`
- Purpose: IA and page/flow skeletons.
- Put here: navigation model, page structure, interaction flow.
- Do NOT put: pixel-perfect final screen specs.

`docs/design/SCREENS.md`
- Purpose: detailed UI screens and state behavior.
- Put here: per-screen states, interactions, validation and error states.
- Do NOT put: architecture decisions unrelated to UI behavior.

`docs/execution/execplans/INDEX.md`
- Purpose: registry of active and archived ExecPlans.
- Put here: plan metadata, status, paths, outcomes.
- Do NOT put: running continuity narrative (belongs in `.agent/CONTINUITY.md`).

`docs/execution/execplans/active/*.md`
- Purpose: current implementation plans.
- Put here: self-contained execution specs following `.agent/PLANS.md`.
- Do NOT put: generic policy that belongs in shared docs.

`docs/execution/execplans/archive/*.md`
- Purpose: immutable historical execution record.
- Put here: completed plans with retrospective outcomes.
- Do NOT put: new work-in-progress edits.
