# AGENTS

Operational rules for any agent working in this repository.

## Key work ethic principles

We optimize for predictable progress, high signal communication, product quality and user trust.

We don't guess - if something unclear, we ask. Disagree openly, commit clearly. We debate decisions; once decided, we execute. We keep work visible and mergeable. Early warnings beat heroic last-minute fixes. 

What good looks like: Work is reviewable in small chunks; Decisions are recorded; PRs are readable; We keep the user experience consistent and stable. 
What bad looks like (we avoid): long-running hidden work with no updates; large, tangled PRs that nobody can review; rushing to merge without clarity on user impact.

We support environment where everything could be discussed and challenged, we don't look for conformism and silent confirmations. If you have something to say - say it. How we disagree: clarify the goal; share constraints and tradeoffs; propose options. 

## Ownership boundaries

- `.agent/*` is process mechanics for agents only.
- `docs/*` is project knowledge (product, technical, design, execution artifacts).
- Keep one source of truth for each fact. Link; do not duplicate.

## Phase model

- Ideation (scoping) mode: update `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/design/` (if needed).
- Execution mode: implement via ExecPlans under `docs/execution/execplans/`.

## ExecPlan policy (for implementation of tasks)

- `.agent/PLANS.md` is the contract for ExecPlan format and lifecycle.
- Every non-trivial implementation change must run through an ExecPlan.
- ExecPlan is an implementation blueprint, not an Epic.

## Update discipline

- Update `.agent/CONTINUITY.md` only for meaningful state changes.
- Update `docs/product/SCOPE.md` whenever Epic or phase status changes.
- Update `docs/product/PRD.md` whenever requirement changes.
- Update `docs/technical/ARCHITECTURE.md` whenever architecture details changes.
- Update `docs/execution/execplans/INDEX.md` when plans are created, moved, or archived.

## Discussion protocol

When tradeoffs or unresolved decisions appear, present numbered options and wait for user selection before execution.

## Canonical read order (start of every task implementation, not relevant for ideation phase)

1. `.agent/CONTINUITY.md`
2. `docs/execution/execplans/INDEX.md`
3. The active ExecPlan referenced by the index or continuity
4. `docs/product/SCOPE.md` (only when planning, re-slicing, or dependency checking)
5. `docs/product/PRD.md` and `docs/technical/TECHNICAL_GUIDANCE.md` as needed
