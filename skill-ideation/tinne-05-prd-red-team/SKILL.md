---
name: tinne-05-prd-red-team
description: Stress-test a PRD from multiple viewpoints, exposing ambiguity, risks, edge cases, misuse cases, support burden, UX gaps, and weak assumptions before design and decomposition continue.
---

# Tinne 05 PRD Red Team

## Purpose

Attack the PRD before later phases inherit avoidable ambiguity.

This skill answers:

- What is underspecified?
- What breaks under edge cases or misuse?
- What would design, engineering, QA, support, growth, or security challenge?
- Where do perspectives conflict — and what does the PRD do about it?
- Which requirements should be adjusted, dropped, or added?

## Inputs

- current `PRD.md` (required)
- `PRODUCT_OVERVIEW.md` (required — strategic constraints and product promise live here)
- `MARKET_RESEARCH.md` (optional)

## Review Lenses

Run the PRD through each perspective independently before reconciling. Represent every role charitably — each concern reflects a real constraint, not obstruction.

Required lenses:

- **product** — coherence, scope, value proposition, strategic fit
- **design / UX** — flows, states, friction, clarity of interaction model
- **engineering** — feasibility, hidden complexity, ambiguous contracts, dependencies
- **QA** — testability, missing acceptance criteria, undefined failure conditions
- **support / operations** — ticket burden, error messaging, recovery paths, operator tooling
- **rollout / launch** — phasing, feature flag strategy, reversibility, migration burden, GTM readiness
- **growth / adoption** — first-time experience, activation friction, retention hooks, measurement gaps

Optional lenses (add when scope warrants):

- **security / privacy** — attack surface, data handling, permission model, misuse potential
- **analytics / measurement** — instrumentation coverage, success metric validity, data quality risks

## Workflow

### Step 1 — Identify attack surfaces

Before engaging lenses, map the weak spots:

- ambiguous requirements (soft verbs: "easy", "simple", "smart", "seamless")
- requirements that can be interpreted in more than one meaningful way
- missing states: empty, error, loading, degraded, partial completion
- unclear system boundaries or ownership
- assumptions stated as facts but never validated
- scope with no explicit non-goal counterpart

### Step 2 — Challenge by perspective

For each lens, apply the following flag types (from ba-ideation):

- **misalignment** — requirement conflicts with technical feasibility, product direction, or user reality
- **ambiguity** — requirement can be interpreted multiple ways with meaningfully different outcomes
- **missing scope** — adjacent requirement absent that would block delivery or cause rework
- **assumption risk** — decision rests on an unstated or unvalidated assumption
- **scope creep** — requirement implicitly expands agreed MVP scope

For each flag, name the specific requirement, explain the risk, and propose a resolution path.

Do not caricature roles. Distinguish underlying interests from stated positions — an engineer's complexity concern is a constraint; a support agent's worry about a flow is a leading indicator of ticket volume.

### Step 3 — Stress the scenarios

Probe systematically:

**State coverage**
- empty state — what does the user see with no data, no history, no connections?
- error states — what happens when each operation fails?
- loading and degraded states — what is the experience under latency or partial service?
- partial completion — can a user abandon mid-flow and return?

**Misuse and abuse**
- who could misuse this feature, and how?
- what is the attack surface (data, permissions, rate limits, trust boundaries)?
- what is the blast radius of misuse (data loss, financial impact, reputational harm)?
- does the PRD address any of this, explicitly or implicitly?

**Rollout and adoption**
- first-time user friction — what is confusing or blocked on day one?
- permission and role edge cases — who can do what, and what happens at the boundary?
- phasing — which parts of MVP depend on features not shipping with it?
- reversibility — which decisions are hard to undo after launch?

### Step 4 — Synthesize cross-role tensions

After all lenses have filed findings, surface conflicts between perspectives:

- List pairs or groups of findings that pull in opposite directions (e.g., engineering wants to simplify X; UX needs X to be rich; support knows X generates tickets).
- For each tension, force a resolution: add, refine, drop, defer, or log as open question — and state which role's interest was prioritized and why.
- Do not leave conflicting findings unreconciled in the output. A conflict logged but unresolved is a deferred failure.

### Step 5 — Classify findings

For each finding (including resolved tensions), assign:

**Action:**
- add a requirement
- refine a requirement
- drop a weak or conflicting requirement
- defer to a later phase
- log as open question

**Severity:**
- **must fix** — blocks UX structure from starting without rework risk
- **carry as tracked risk** — acceptable to proceed, but explicitly acknowledged
- **post-MVP** — out of scope for current phase; log and move on

### Step 6 — Produce outputs

**Primary: updated `PRD.md`**

Apply all "must fix" and "add/refine/drop" actions directly to the PRD. Mark changed requirements with a `[REV]` tag inline so reviewers can locate changes without diffing the full document.

**Required: `PRD_REVIEW_NOTES.md`**

This is the hardening gate. The review notes are not optional — they preserve the audit trail for phases 6–9. Structure each entry as:

```
Finding: <specific requirement or gap>
Lens: <which perspective raised it>
Flag type: <misalignment | ambiguity | missing scope | assumption risk | scope creep | misuse | tension>
Severity: <must fix | tracked risk | post-MVP>
Action: <add | refine | drop | defer | open question>
Rationale: <why this decision was made>
```

## Guardrails

- Attack assumptions, not the idea for its own sake.
- Calibrate depth to MVP scope. Do not stress-test post-MVP features as if they ship tomorrow — mark them for later review instead.
- Represent each perspective charitably. Caricaturing a role produces strawman findings that inflate the issue list without improving the PRD.
- Do not invent speculative complexity without explaining why it matters to the current phase.
- Never silently resolve a gap — make your reasoning visible in PRD_REVIEW_NOTES.md.
- Keep decisions visible when requirements are changed or removed.

## Handoff

The PRD is ready for tinne-06-ux-blueprint when:

- all MVP requirements are specific enough to derive flows from (no soft verbs unresolved)
- all error, empty, and degraded states are either defined or explicitly deferred with a reason
- all "must fix" findings are resolved in the PRD
- all open questions are logged in PRD_REVIEW_NOTES.md with an owner or decision target
- cross-role tensions are reconciled, not just listed

If these conditions are not met, the red-team is incomplete. Do not advance.
