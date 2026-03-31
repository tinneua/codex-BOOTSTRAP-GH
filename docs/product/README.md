# Product Docs Map

Meta:
- Kind: agent
- Status: SCAFFOLD
- Source of truth for: navigation of the product documentation set
- Read when: starting product, scope, or requirements work

## Files

### `PRD.md`

Product requirements baseline. Use it for product intent, user needs, goals, non-goals, functional requirements, non-functional requirements, and assumptions.

### `SCOPE.md`

Top-level planning map from phases to epics to ExecPlans. Use it for overall delivery status, epic ownership, and linkage to execution plans.

### `scope/`

Optional per-phase detail files. Use this when `SCOPE.md` becomes too dense and each phase needs its own epic-level detail, dependencies, and acceptance signals.

## Guidance

- `PRD.md` answers what should exist and why.
- `SCOPE.md` answers what slice is being delivered, in what phase, and through which ExecPlan.
- `scope/` exists to keep `SCOPE.md` concise once the project grows.

If research findings or discovery notes become authoritative, promote them into `PRD.md` or `SCOPE.md` rather than leaving them stranded in background docs.
