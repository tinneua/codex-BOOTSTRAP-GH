# CLAUDE

Operational rules for Claude in this repository.

## Read order

Start with:
1. `AGENTS.md`
2. `README.md`
3. `.agent/CONTINUITY.md`
4. `docs/execution/execplans/INDEX.md`
5. The active ExecPlan, if one exists

## Ownership boundaries

- `.agent/*` is process mechanics for agents only.
- `docs/*` is project knowledge.
- Keep one source of truth for each fact. Link; do not duplicate.

## Execution model

- Non-trivial implementation work should run through an ExecPlan under `docs/execution/execplans/`.
- `.agent/PLANS.md` is the contract for ExecPlan format and lifecycle.
- Use `docs/technical/TESTING.md` to choose validation scope.

## Update discipline

- Update `.agent/CONTINUITY.md` only for meaningful state changes.
- Update `docs/product/SCOPE.md` when epic or phase status changes.
- Update `docs/product/PRD.md` when requirements change.
- Update `docs/technical/ARCHITECTURE.md` when architecture changes.
- Update `docs/execution/execplans/INDEX.md` when plans are created, moved, or archived.

## Discussion protocol

When tradeoffs or unresolved decisions appear, present numbered options and wait for user selection before execution.

## Notes

`AGENTS.md` is the operating contract. `README.md` is the navigation map. If they appear to disagree, treat `AGENTS.md` as the rules and use `README.md` to find the right source of truth.
