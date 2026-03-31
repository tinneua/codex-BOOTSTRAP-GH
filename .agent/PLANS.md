# Codex Execution Plans (ExecPlans)

This document defines the requirements for an execution plan, or `ExecPlan`: a design document that a coding agent can follow to deliver a working feature or system change. Treat the reader as a complete beginner to this repository. They have only the current working tree and the single ExecPlan file you provide. There is no memory of prior plans and no external context.

## How to use ExecPlans and PLANS.md

When authoring an executable specification, follow this file to the letter. If it is not already in context, reread the entire file before you write the plan. Start from the skeleton, then flesh it out as you research.

When implementing an ExecPlan, do not stop to ask for generic "next steps." Proceed milestone by milestone. Keep all sections accurate as progress is made, discoveries happen, and design decisions are finalized.

When discussing an ExecPlan, record decisions in a log so the reasoning remains visible. ExecPlans are living documents, and it should always be possible to restart from only the ExecPlan and no other work.

ExecPlans provide detail on implementation of one or more Epics from `docs/product/SCOPE.md`. Every ExecPlan must reference at least one Epic ID from `docs/product/SCOPE.md`. The Epic entry in scope must link back to the ExecPlan path. If a plan spans multiple Epics, link all relevant IDs.

ExecPlans are the primary developer-facing implementation artifact for a scoped delivery slice. Product and design docs remain canonical for product intent, constraints, interaction behavior, and reusable UI rules. An ExecPlan must narrow broader source material into an execution-ready contract without silently overriding upstream decisions. If the plan intentionally clarifies, narrows, or deviates from `docs/product/PRD.md` or canonical design docs, it must record that explicitly in its authority section and explain why.

Active plans belong in `docs/execution/execplans/active/`. Archived plans belong in `docs/execution/execplans/archive/`. All ExecPlans, their status, and their paths must be reflected in `docs/execution/execplans/INDEX.md`.

When complete:
1. Ensure `Progress` reflects reality and outcomes are filled.
2. Set `Status: DONE`.
3. Move the file to `docs/execution/execplans/archive/`.
4. Set `Status: ARCHIVED`.
5. Update `docs/execution/execplans/INDEX.md` with archive date and short outcome.
6. Add a receipt pointer in `.agent/CONTINUITY.md` and update the relevant Epic in `docs/product/SCOPE.md` if needed.

## Requirements

Non-negotiable requirements:

- Every ExecPlan must be fully self-contained. It must contain all knowledge and instructions needed for a novice to succeed.
- Every ExecPlan is a living document. Revisions must keep the document self-contained.
- Every ExecPlan must enable a novice to implement the slice end to end without prior repo knowledge.
- Every ExecPlan must produce demonstrably working behavior, not merely code changes that "meet a definition."
- Every ExecPlan must define every term of art in plain language or avoid using it.

Purpose and intent come first. Start by explaining what someone gains after the change and how they can see it working. Then guide the reader through the exact edits, commands, and observations needed to reach that outcome.

The agent executing the plan can list files, read files, search, run the project, and run tests. It cannot infer missing context from earlier milestones. Repeat any assumption you rely on. Do not point to outside docs when the knowledge can be stated directly in the plan.

Self-contained does not mean repeating the same fact in five sections. State each important repo-specific fact once in the section where it belongs, then keep the rest of the plan consistent with it. The standard is that a lower-context, stateless agent can execute the slice correctly without repo archaeology.

Blocked or approval-gated work does not get a weaker standard. If a plan is not executable yet, it must still say exactly what files would be edited, what commands would be run, what must not be touched, and what evidence would prove the slice is done once the blocker is removed.

## Formatting

Write in plain prose. Prefer sentences over lists. Avoid checklists, tables, and long enumerations unless brevity would obscure meaning. Checklists are permitted only in the `Progress` section, where they are mandatory. Narrative sections should remain prose-first.

Filenames should follow this format: `EP###-DDMMYY__slug.md`. The slug should be short, stable, and kebab-case.

All links to repo documents should be written so the next agent can follow them directly.

## Guidelines

Self-containment and plain language are paramount. If you introduce a phrase that is not ordinary English, define it immediately and remind the reader how it appears in this repository by naming files, modules, commands, or interfaces.

Avoid common failure modes. Do not rely on undefined jargon. Do not describe the letter of a feature so narrowly that the result compiles but does not do anything useful. Do not outsource key decisions to the reader. When ambiguity exists, resolve it in the plan and explain why.

Anchor the plan with observable outcomes. State what the user can do after implementation, the commands to run, and the outputs they should see. Acceptance should be phrased as behavior a human can verify rather than internal implementation detail alone.

Specify repository context explicitly. Name files with full repository-relative paths, name functions and modules precisely, and describe where new files should be created. If the slice touches multiple areas, include a short orientation paragraph that explains how those parts fit together.

Be idempotent and safe. Write the steps so they can be run multiple times without causing damage or drift. If a step can fail halfway, include how to retry or adapt. Prefer additive, testable changes that can be validated as you go.

Validation is not optional. Include instructions to run tests, to start the system if applicable, and to observe it doing something useful. Include expected outputs or success signals so a novice can tell success from failure.

Test scope must follow `docs/technical/TESTING.md`. During implementation loops, default to `L1` targeted validation. Broader scopes such as `L2` or `L3` must be explicitly authorized by the user or explicitly declared in the active ExecPlan phase.

ExecPlans must follow `docs/technical/TECHNICAL_GUIDANCE.md` and related canonical technical policy docs.

## Required and Optional Sections

Every ExecPlan must include these core sections:

- `Purpose / Big Picture`
- `Implementation Authority`
- `Progress`
- `Decision Log`
- `Context and Orientation`
- `Plan of Work`
- `Validation and Acceptance`

Every ExecPlan may include these conditional sections only when they materially help execution:

- `Source Links`
- `Approved Deviations / Reconciliations`
- `Surprises & Discoveries`
- `Outcomes & Retrospective`
- `Concrete Steps`
- `Test Scope Declaration`
- `Idempotence and Recovery`
- `Artifacts and Notes`
- `Interfaces and Dependencies`

If an optional section is omitted, the remaining sections must still answer what should change, where, in what order, and how success will be verified.

## Living plans and design decisions

- ExecPlans are living documents. As key design decisions are made, update the plan to record both the decision and the reasoning behind it.
- `Progress` and `Decision Log` are always mandatory. `Surprises & Discoveries` and `Outcomes & Retrospective` are mandatory only when there is real content to record.
- When unexpected behavior, performance tradeoffs, environment limits, or other non-obvious findings shape execution, capture them in `Surprises & Discoveries` with short evidence snippets.
- If you change course mid-implementation, document why in `Decision Log` and reflect the implications in `Progress`.
- `Progress` should record meaningful execution state, not admin noise.
- `Decision Log` should record only decisions that changed scope, implementation, validation, sequencing, or interpretation of upstream docs.
- Keep receipts concise. Do not repeat the same fact in every living section.

## Skeleton of a Good ExecPlan

    Plan ID: `EP###-DDMMYY__slug`
    Status: `DRAFT | ACTIVE | BLOCKED | DONE | ARCHIVED`  Created: `DD-MM-YYYY`  Last Updated: `DD-MM-YYYY`
    Epic IDs: `EPIC-XXXX[, EPIC-YYYY]`

    # <Short, action-oriented description>

    This ExecPlan is a living document. `Progress` and `Decision Log` are always required and must stay current. Any optional living sections included in the plan must also stay current.

    If `.agent/PLANS.md` is checked into the repo, reference it from the repository root and state that this document must be maintained in accordance with it.

    ## Purpose / Big Picture

    Explain in a few sentences what someone gains after this change and how they can see it working. State the user-visible behavior you will enable.

    ## Implementation Authority

    State that this ExecPlan is the primary implementation contract for the slice defined in the document.

    Define the authority order for the slice:

    1. Approved decisions recorded inside this ExecPlan
    2. `docs/product/PRD.md`
    3. Relevant canonical design and technical docs

    Explain how the reader should use that order. The guidance should say that:

    - this ExecPlan is the default working document during implementation
    - PRD and canonical docs are used to validate intent, constraints, and edge cases
    - any approved deviation from upstream docs must be listed explicitly below
    - if the ExecPlan conflicts with upstream docs and no approved deviation is recorded, implementation must stop until the conflict is resolved

    ### Source Links

    Optional. Link the exact upstream sections that matter when those links materially reduce ambiguity.

    ### Approved Deviations / Reconciliations

    Optional. List every approved narrowing, clarification, or divergence from upstream docs. If none exist, say so explicitly.

    ## Progress

    Use a list with checkboxes to summarize granular steps. Every stopping point must be documented here, even if it requires splitting a partially completed task into done and remaining parts. This section must always reflect the actual current state of work.

    - [x] (2026-03-30 18:00Z) Example completed step.
    - [ ] Example incomplete step.
    - [ ] Example partially completed step (completed: X; remaining: Y).

    ## Surprises & Discoveries

    Optional unless the work uncovered non-obvious findings that affect execution. Document unexpected behavior, environment limits, or insights with concise evidence.

    ## Decision Log

    Record every decision made while working on the plan in this format:

    - Decision: ...
      Rationale: ...
      Date/Author: ...

    ## Outcomes & Retrospective

    Optional until there is a meaningful outcome to summarize. When present, compare the result against the original purpose and note remaining gaps.

    ## Context and Orientation

    Describe the current state relevant to the task as if the reader knows nothing. Name key files and modules by full path. Define any non-obvious term you will use.

    ## Plan of Work

    Describe, in prose, the sequence of edits and additions. For each edit, name the file and location and what should change.

    ## Concrete Steps

    Optional when there are no executable commands yet, but required once command-level execution matters. State exact commands, working directory, and short expected output.

    ## Test Scope Declaration

    Required for code or behavior changes. Declare the intended testing level for the current phase (`L1`, `L2`, or `L3`) and list the exact commands that will be used.

    ## Validation and Acceptance

    Describe how to exercise the system and what to observe. Phrase acceptance as behavior with specific inputs and outputs.

    ## Idempotence and Recovery

    Include when steps can fail halfway, require retries, or carry risk. If the slice is trivially safe, this section may be omitted.

    ## Artifacts and Notes

    Optional. Include only the highest-signal transcripts, diffs, or snippets.

    ## Interfaces and Dependencies

    Include when the slice changes or depends on non-trivial interfaces, services, file boundaries, or external capabilities. Name the libraries, modules, and services to use and why. Specify the types or interfaces that must exist at the end of the slice.

If you follow the guidance above, a single stateless agent, including a lower-context model, or a human novice should be able to read the ExecPlan from top to bottom and produce a working, observable result. That is the bar: self-contained, self-sufficient, novice-guiding, and outcome-focused.

When you revise a plan, ensure the changes are reflected across all relevant sections, especially the living sections. Write a short note at the bottom of the plan describing what changed and why.
