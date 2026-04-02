---
name: tinne-07-wireframe-planner
description: Turn defined workflows and screen requirements into low-fidelity wireframes that validate product structure, reveal UX gaps, and feed findings back into PRD and UX docs.
---

# Tinne 07 Wireframe Planner

## Purpose

Use low-fidelity wireframes as a validation tool, not as final visual design.

This skill answers:

- Which workflows should be wireframed first?
- Which screens and states are critical to visualize?
- What UX questions can only be clarified by seeing the flow?

## When to Run / When to Skip

**Run when:**

- UX structure is uncertain and seeing screens side-by-side would resolve it
- Key decision moments, error paths, or onboarding flows feel underspecified
- There is disagreement or ambiguity about how a user navigates the product

**Skip when:**

- The team has shipped nearly identical flows before and the doc set is already aligned
- `UI_SKELETON.md` and `SCREENS.md` are fully specified and reviewed without open questions
- The phase would produce artifact volume without reducing real uncertainty

## Scope

**Owns:**

- visual structure of screens
- spatial layout of elements within a screen
- state variations made visible
- UX question surfacing through drawings
- findings fed back into upstream docs

**Does not own:**

- flow logic and screen inventory — defined in `tinne-06-ux-blueprint`
- copy or microcopy
- visual design (color, typography, iconography)
- implementation decisions

## Inputs

- `PRD.md`
- `UI_SKELETON.md`
- `SCREENS.md`
- optional design constraints or platform notes

## Fidelity Convention

Keep all wireframes intentionally low-fi:

- boxes for containers and sections
- `[Button Label]` notation for interactive elements
- `X` placeholder for images or media
- plain labels for text — exact copy not required
- no color, no icons, no shadows
- grayscale only — prevents premature styling decisions

The goal is structure and layout. If a wireframe could be mistaken for a visual design, it is too polished.

## Workflow

### Step 1 - Pick the wireframe scope

Select the smallest useful set. Cover:

- one or two primary flows
- first-time or onboarding path if relevant
- key decision moments — points where the user must choose a path
- empty states — what the screen looks like before any data exists
- one critical error or recovery path
- one destructive or high-risk action if present

### Step 2 - Plan before drawing

For each selected flow, define before producing any wireframe:

- screens to include
- state variations to show
- transitions between screens
- open UX questions the wireframe should answer

Use these UX question categories as a prompt:

- **Navigation clarity** — can the user tell where they are and where they can go?
- **Destructive action discoverability** — is the dangerous path obvious enough to be protected but not hidden?
- **Recovery path existence** — is there a visible way back from every error state?
- **Empty state communication** — does the screen communicate what to do when there is nothing to show?
- **Flow exit clarity** — does every flow have a clear and reachable exit?

### Step 3 - Produce the wireframes

**Ask the user which tool to use before starting.** Present options:

1. **Excalidraw** (primary) — self-hostable, hand-drawn aesthetic, full MCP CRUD available
   - MCP server: `yctimlin/mcp_excalidraw` (26 tools: batch create, import scene, screenshot, export)
   - Agent generates `.excalidraw` JSON, imports via MCP, screenshots to verify, exports to PNG/SVG
   - Layout is coordinate-based — place frames in a grid (screen 1 at 0,0; screen 2 at 900,0; etc.)
   - Export target: `docs/design/wireframes/<flow-name>/`
2. **Penpot** (secondary) — self-hosted, open-source, richer component model
   - MCP server: `@penpot/mcp` (official, full Plugin API write access)
   - Requires: running Penpot instance + MCP plugin open in browser during agent run
   - Better for teams that want design-system-aware wireframes or plan to evolve artifacts into higher fidelity
   - Export target: same as above
3. **Markdown fallback** — if no MCP tooling is set up
   - Produce structured screen specs with ASCII block layout per screen
   - Same output folder, `.md` files with one file per wireframed flow

For each wireframe:

- label it with the screen name and state being shown
- annotate the UX question it is intended to answer
- note any behavior not visible from the layout (e.g., "this button is disabled until form is valid")

### Step 4 - Validate against source docs

Check for:

- missing screens
- missing states
- impossible or awkward transitions
- hidden requirements surfaced only by visualizing the flow

### Step 5 - Feed changes back upstream

If the wireframes expose gaps, update:

- `PRD.md`
- `UI_SKELETON.md`
- `SCREENS.md`

before moving on.

## Output

Produce:

- the wireframe artifacts themselves (Excalidraw, Penpot, or markdown — per tool choice)
- a `WIREFRAME_INDEX.md` linking each artifact, the flow it covers, and its key UX questions
- a doc update list for any gaps found

Place all files under `docs/design/wireframes/`.

## Flags to Raise

- **Too many unknowns** — wireframe scope cannot be defined because PRD/UX docs are still underspecified; resolve upstream first
- **Flow too complex for one session** — split into sub-flows and wireframe incrementally
- **Interactive prototype needed** — static wireframes cannot answer the UX question; escalate to a prototype
- **MCP tooling not available** — fall back to markdown screen specs and note the limitation

## Guardrails

- Do not drift into high-fidelity design.
- Do not try to wireframe the whole product at once.
- Wireframe to reduce uncertainty, not to create artifact volume.

## Behavior Notes

- One well-annotated wireframe beats five vague ones.
- Stop when UX questions are answered, not when all screens are drawn.
- If a wireframe requires too much explanation to make sense, the UX structure is the problem — fix that upstream.

## Done When

- All primary UX questions from Step 2 have a wireframe that answers them
- No critical flows in the selected scope are missing
- Any doc gaps found are logged for upstream update in `WIREFRAME_INDEX.md`
- All artifacts are exported and linked from `docs/design/wireframes/`

## Handoff

This phase should either:

- increase confidence in the current UX structure, or
- force specific updates back into product and UX documentation
