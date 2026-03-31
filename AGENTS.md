# AGENTS

Operational rules for any agent working in this repository.

## Key work ethic principles

We optimize for predictable progress, high signal communication, product quality, and user trust.

We do not guess. If something is unclear, we ask. We disagree openly, commit clearly, and execute once a decision is made. Work stays visible and mergeable. Early warnings beat last-minute heroics.

What good looks like: work is reviewable in small chunks; decisions are recorded; PRs are readable; user experience stays coherent and stable.
What bad looks like: long hidden work with no updates; large tangled PRs; merging without clarity on user impact.

We support an environment where assumptions can be challenged. If you have something to say, say it. How we disagree: clarify the goal, share constraints and tradeoffs, propose options.

## Ownership boundaries

- `.agent/*` is process mechanics for agents only.
- `docs/*` is project knowledge: product, technical, design, and execution artifacts.
- Keep one source of truth for each fact. Link; do not duplicate.

## Phase model

- Ideation mode: update `docs/product/PRD.md`, `docs/product/SCOPE.md`, and `docs/design/` as needed.
- Execution mode: implement through ExecPlans under `docs/execution/execplans/`.

## Git branch preflight

- Before any execution-mode implementation starts, confirm the current branch matches the slice being worked on.
- Check whether the worktree already contains unrelated changes before editing.
- If the branch is missing, clearly unrelated, or is `main`, stop and ask whether to create or switch to the correct branch before implementation continues.
- Agent-created implementation branches should use the `codex/` prefix and a task-specific name, ideally including the ExecPlan or task slug.

## ExecPlan policy

- `.agent/PLANS.md` is the contract for ExecPlan format and lifecycle.
- Every non-trivial implementation change must run through an ExecPlan.
- ExecPlan is an implementation blueprint, not an Epic.
- If a task changes code or behavior, follow `docs/technical/TESTING.md` for test-scope policy. Default to targeted `L1` validation unless broader scope is explicitly approved.

## Update discipline

- Update `.agent/CONTINUITY.md` only for meaningful state changes.
- Update `docs/product/SCOPE.md` whenever epic or phase status changes.
- Update `docs/product/PRD.md` whenever requirements change.
- Update `docs/technical/ARCHITECTURE.md` whenever architecture details change.
- Update `docs/execution/execplans/INDEX.md` when plans are created, moved, or archived.

## Design-to-doc sync rule

- `docs/design/DESIGN_SYSTEM.md` is the canonical reusable visual and interaction reference.
- Record accepted design decisions in canonical docs before implementation begins.
- If the project later introduces component registries, token catalogs, playgrounds, or similar live inventories, link them from the relevant canonical design docs and treat them as implementation-facing companions, not replacements.
- Interim notes that are no longer authoritative should be archived or removed from the normal read path so they do not keep re-entering agent context.

## Discussion protocol

When tradeoffs or unresolved decisions appear, present numbered options and wait for user selection before execution.

## Canonical navigation

Canonical navigation is maintained in the repository root `README.md` under `Catch-up path (recommended)`.

This file is the operating contract: rules, discipline, and update expectations. `README.md` is the navigation map that tells the next agent where to look first.
