# Docs Map

Meta:
- Kind: agent
- Status: SCAFFOLD
- Source of truth for: index of the documentation areas under `docs/`
- Read when: you need to find the correct documentation area quickly

`docs/` holds project knowledge, not agent mechanics. Agent mechanics live in `AGENTS.md` and `.agent/`.

## Areas

### `product/`

Requirements, scope slicing, and durable decisions.
Start with `docs/product/README.md` for the local map.

### `technical/`

Engineering policy, testing policy, CI/CD contract, architecture, and debt visibility.
Start with `docs/technical/README.md`.

### `design/`

Information architecture, screen behavior, and reusable design rules.
Start with `docs/design/README.md`.

### `execution/execplans/`

Implementation plans and their history.
Use `docs/execution/execplans/INDEX.md` to find active and archived plans.

### `research/`

Optional background research lane.
Research is not canonical until its conclusions are promoted into PRD, scope, design, or technical docs.

## Editing rule

When a fact belongs to one canonical document, update only that document and link to it from others.
