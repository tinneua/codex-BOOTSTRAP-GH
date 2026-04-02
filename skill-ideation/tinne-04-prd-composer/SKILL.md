---
name: tinne-04-prd-composer
description: Convert product overview, market analysis, and JTBD inputs into an initial PRD with phased scope, clear requirements, non-goals, success metrics, and explicit open questions.
---

# Tinne 04 PRD Composer

## Purpose

Create the first solid `PRD.md` from the earlier ideation work.

This skill answers:

- What is in the product and why?
- What is intentionally out of scope?
- Which features belong to MVP versus later phases?
- How will success be judged?

## Depth Modes

Select before starting:

- **quick** — problem statement + users + top 5 MVP requirements + phased scope outline. Explicitly labeled as draft. Use when inputs are early or the PRD is exploratory.
- **standard** — full 11-section PRD. Default.

If the user does not specify, ask once: "Quick draft or full PRD?"

## Inputs

- `PRODUCT_OVERVIEW.md`
- `MARKET_RESEARCH.md`
- `PRD.md` sections 2–4 (users, jobs, scenarios) if already populated by the JTBD phase
- Optional constraints, priorities, or strategic decisions from the user

## Workflow

### Step 0 — Readiness gate

Before writing anything, assess the available inputs:

**Required to proceed:**
- `PRODUCT_OVERVIEW.md` is present and contains a problem statement and target user
- `MARKET_RESEARCH.md` is present and contains at least one competitive or market finding

**JTBD check (do not invoke a separate skill — read existing content only):**
- If `PRD.md` sections 2–4 are already populated (primary users, job stories, core scenarios), carry them forward as-is.
- If they are absent or sparse, flag the specific gaps explicitly: list which fields are missing (e.g., no anti-personas, no job stories, no core scenarios). Do not invent substitutes. Note that these gaps will weaken the resulting requirements.

**If required inputs are missing:** stop. State exactly what is absent and which earlier phase produces it. Do not proceed to Step 1.

**If inputs are present but gaps exist in JTBD:** proceed with a visible warning noting which sections will be weaker. Invite the user to fill the gaps or to accept the limitation.

If inputs conflict, flag the conflict before drafting.

### Step 1 — Consolidate the inputs

Summarize:

- target user and job (from JTBD section if available, otherwise inferred)
- problem and product promise
- market expectations
- strategic constraints
- unresolved tensions or tradeoffs

### Step 2 — Define scope shape

Propose:

- MVP features
- next-phase features
- later or speculative features
- explicit non-goals

Each feature must map back to a user job, scenario, or market necessity. Features that cannot be traced to a named source should be flagged rather than silently included.

### Step 3 — Write the PRD

**Write one section at a time for standard mode.** Confirm the problem statement and users sections with the user before writing requirements. This surfaces misalignment early.

Draft:

- problem statement
- users
- jobs to be done
- core scenarios
- goals and success metrics
- requirements
- non-goals
- phased scope
- assumptions
- open questions

**Requirement IDs:** Assign a unique `FR-XXX` identifier to every functional requirement (e.g., `FR-001`, `FR-002`). IDs must be stable — do not renumber when requirements are added or removed. These IDs are used by downstream decomposition to trace epics back to PRD requirements.

### Step 4 — Tighten requirement quality

Check each requirement against all of the following:

**Scope and relevance**
- Is it user-relevant — does it serve a named job or scenario?
- Is it clearly in or out of MVP?

**Specificity**
- Is it specific enough to survive later review without reinterpretation?
- Does it contain ambiguous language with more than one valid interpretation? If so, resolve it or flag it as an open question.

**Soft verb check**
- Flag any requirement using soft verbs: "easy", "simple", "smart", "seamless", "intuitive", "fast", "good". These are not requirements. Replace with a measurable or behavioral description, or move to open questions.

**Hidden states**
- Does the requirement imply edge cases that should be called out: error states, empty states, permission or role variations, performance expectations?
- If yes, surface them explicitly as sub-requirements or open questions.

### Step 5 — Prepare for red-team review

End with a list of soft areas likely to be attacked next:

- assumptions
- ambiguous wording
- missing edge cases
- risky dependencies

## Adaptive Gap-Filling

If inputs are incomplete but partially present, do not halt silently. Assess what signal is available and ask 2–5 targeted questions about the specific missing pieces only. Do not run a full questionnaire. Proceed once gaps are addressed or the user accepts the limitation.

## Output

Write or update `PRD.md`.

Recommended sections:

1. Problem
2. Users
3. Jobs to be done
4. Core scenarios
5. Product goals
6. Success metrics
7. Requirements
8. Phased scope
9. Non-goals
10. Assumptions and dependencies
11. Open questions

## Guardrails

- Do not let research findings dominate the product point of view.
- Do not allow phased scope to become a dumping ground for unresolved thinking.
- Keep non-goals explicit.
- Requirements should reflect user outcomes, not implementation details.
- Do not invent user data or job stories if JTBD inputs are absent — flag the gap instead.

## Handoff

The next phase (red-team review) should be able to attack this PRD from multiple perspectives without asking what the product is supposed to be.

Pre-handoff check:
- All requirements pass the soft-verb check
- Each requirement is traceable to a user job, scenario, or market source
- Open questions are listed (not left embedded in requirement text)
- Phased scope has at least one explicit non-goal
