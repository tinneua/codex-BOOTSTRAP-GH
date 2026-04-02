---
name: tinne-02-market-landscape
description: Research and compare existing solutions for a target problem space, turning internet and user-provided inputs into a market analysis that highlights table stakes, strengths, weaknesses, gaps, and differentiation opportunities.
---

# Tinne 02 Market Landscape

## Purpose

Ground the product idea in reality before feature shaping starts.

This skill answers:

- What products or workflows already solve this problem?
- What patterns users already expect?
- What is table stakes versus truly differentiated?
- What should be copied, avoided, or deliberately improved?

## Inputs

- Product idea or `PRODUCT_OVERVIEW.md`
- Optional list of known competitors from the user
- Optional constraints such as target market, platform, pricing range, or region

## Depth Modes

Read the user's signal at the start and calibrate accordingly. Do not ask which
mode they want — infer it.

- **Quick** — user signals early-stage exploration or a fast sanity check. Scan
  3–5 competitors. Skip analytical frameworks. Produce a rough landscape note
  and label it explicitly as a rough sketch. Skip evidence quality rating.

- **Standard** (default) — full workflow. 5–8 competitors. All output sections.
  Apply at least one analytical lens to organise findings.

- **Deep** — user signals serious validation need ("talking to investors",
  "entering a crowded market", "need to understand positioning before building").
  Full workflow plus source triangulation, positioning map, scenario-level
  competitive threats, and explicit evidence quality rating per finding.

## Interaction

Before starting research, ask up to 3 scoping questions to clarify:

- the target problem space and user segment if not clear from input
- known competitors to include or exclude
- any constraints on market, platform, or geography

If scope is still unclear after 3 questions, state assumptions explicitly and
proceed. Do not ask more questions — just make the assumptions visible.

Once scoping is complete, proceed autonomously through the workflow without
prompting the user at each step.

## Workflow

### Step 1 - Define the research lens

Establish before any searching:

- target problem space
- target user segment
- what counts as a direct competitor versus an adjacent or substitute tool
- what should be excluded from the scan

If scope is too wide, narrow it before starting. State the narrowing decision
explicitly so the user can correct it.

### Step 2 - Build the comparison set

Find and document:

- direct competitors
- adjacent or substitute workflows
- internal or manual alternatives users rely on today

For each entry, tag source quality:

- `primary` — product page, pricing page, changelog, customer reviews (G2,
  Capterra, App Store, Reddit, app store reviews)
- `secondary` — press releases, founder interviews, job postings, funding
  announcements
- `inferred` — positioning language, feature naming patterns, UX flows observed

Do not present inferred findings as confirmed facts. Label them as inferred.

In **deep** mode, aim to triangulate each major finding across at least two
source types before treating it as reliable.

### Step 3 - Extract comparable signals

For each solution, capture:

- core use case
- target user
- main features
- pricing or packaging if visible
- strongest UX or workflow patterns
- major limitations or complaints
- likely positioning and differentiation

Apply analytical lenses to organise findings rather than treating the comparison
as a flat list. Use whichever lenses are most useful for the problem space —
examples include:

- **Positioning axes** — identify 2–3 dimensions where competitors cluster, then
  locate where white space sits (e.g. power vs. simplicity, breadth vs. depth,
  self-serve vs. sales-led)
- **Capability matrix** — feature × player grid showing what exists, what is
  partial, and what is absent across the set
- **Competitive dynamics** — where the market is crowded, where it is fragmented,
  where one player dominates and why
- **Workflow mapping** — how each tool fits into the user's actual workflow, not
  just what features it advertises

In **quick** mode, skip analytical lenses. In **standard** and **deep** modes,
apply at least one. Do not force a framework that does not fit the problem — the
goal is structured thinking, not framework compliance.

### Step 4 - Classify findings

Sort everything into five buckets:

- **Table stakes** — features and patterns users will expect by default. Not
  having these makes the product non-credible.
- **Patterns worth copying** — battle-tested UX, flows, or conventions that work
  well and should be reused rather than reinvented.
- **Weaknesses worth addressing** — known competitor complaints, friction points,
  or limitations that are well-documented and could be improved on.
- **White-space opportunities** — jobs that are genuinely underserved or absent
  across the current landscape.
- **False differentiators** — features that look unique but will quickly
  commoditise, do not map to the core problem, or are interesting but misaligned
  with this product idea.

The false differentiator bucket is as important as the opportunity bucket. It
prevents over-investing in novelty that does not matter to the target user.

### Step 5 - Determine when research is complete

Research is complete when all four are true:

- At least 3 direct competitors are documented with comparable signals
- Table stakes are identified with reasonable confidence
- At least one white-space opportunity or differentiation hypothesis is named
- Open questions that require founder or user judgment are listed explicitly

In **deep** mode, also require: a positioning map or competitive dynamics
summary, and at least one scenario-level competitive threat documented.

If the comparison set is too thin to satisfy these criteria, note the gap
explicitly rather than forcing conclusions from weak data.

### Step 6 - Feed the next phase

End with explicit guidance for feature shaping:

- what must exist in MVP to be credible
- what should be avoided or deprioritised
- what could differentiate in a later phase
- what open questions still need user or founder judgment before the PRD can
  be written

## Output

Write `MARKET_RESEARCH.md` with this structure:

1. Research scope and depth mode used
2. Comparison set with source quality tags
3. Competitor snapshots
4. Analytical lenses applied (skip in quick mode)
5. Table stakes
6. Patterns worth copying
7. Weaknesses to improve on
8. White-space opportunities
9. False differentiators
10. Open questions and evidence gaps
11. Implications for feature shaping

In **quick** mode, label the document explicitly as a rough sketch at the top
and omit sections 4 and 9.

## Guardrails

- Do not confuse feature quantity with product quality.
- Do not over-index on one popular competitor.
- Do not present inferred findings as confirmed facts.
- Do not force an analytical framework that does not fit — use frameworks as
  lenses, not constraints.
- Always separate direct competitors from substitutes and adjacent tools.
- Prefer product-relevant conclusions over generic market commentary.
- The false differentiator bucket is not optional — if it is empty, that is
  itself a finding worth noting.

## Handoff

The output feeds `tinne-03-jtbd-modeler`. It should make the following answerable
without additional research:

- which users matter most and which are out of scope
- what jobs are underserved in the current landscape
- which features are mandatory for credibility
- which features are noise or misaligned with the core problem
- which open questions still need founder or user input before the PRD
