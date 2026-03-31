# Phase Scope Files

Meta:
- Kind: product
- Status: SCAFFOLD
- Source of truth for: optional per-phase scope detail files
- Read when: `docs/product/SCOPE.md` is too dense and a phase needs its own detailed breakdown

## Purpose

Use this folder when a project grows beyond a compact top-level scope map.

`docs/product/SCOPE.md` should remain the concise phase index and epic catalog. Each file here should expand one phase without turning the top-level scope doc into a wall of detail.

## Recommended pattern

- `PHASE-01.md`
- `PHASE-02.md`
- `PHASE-03.md`

Each phase file should own:
- epic outcomes for that phase
- dependencies and sequencing notes
- acceptance signals
- linked ExecPlans

Keep implementation instructions out of these files. They are planning artifacts, not execution plans.
