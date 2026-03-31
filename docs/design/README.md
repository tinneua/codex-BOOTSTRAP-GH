Meta:
- Kind: design
- Status: SCAFFOLD
- Source of truth for: navigation of the design documentation set and read order for design-related work
- Read when: starting UI work or validating design handoff readiness
- Related: `docs/design/UI_SKELETON.md`, `docs/design/SCREENS.md`, `docs/design/DESIGN_SYSTEM.md`

# Design Docs Map

Purpose: provide a clear entry point into `docs/design/` so an agent can quickly find the right design artifact without rereading the whole folder.

## Read order

1. `UI_SKELETON.md`
   Use for information architecture, navigation model, major flows, and global state rules.

2. `SCREENS.md`
   Use for accepted per-screen behavior, states, validation, edge cases, and accessibility expectations.

3. `DESIGN_SYSTEM.md`
   Use for reusable visual rules, tokens, content rules, accessibility baselines, and component guidance.

## Source-of-truth hierarchy

When design artifacts disagree, use this order:

1. `docs/product/PRD.md`
2. `docs/design/UI_SKELETON.md`
3. `docs/design/SCREENS.md`
4. `docs/design/DESIGN_SYSTEM.md`

## Growth path

As a project grows, this folder may also gain files such as:

- `FLOWS.md` for journey-level behavior
- `COMPONENT_PATTERNS.md` for reusable component families
- `illustrations/` for asset rules and delivery specs
- `references/` for benchmark inspiration

Those additions should supplement the canonical set above, not bypass it.
