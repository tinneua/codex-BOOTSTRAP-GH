Meta:

- Kind: research
- Status: DRAFT
- Source of truth for: ideation workflow phases, outputs, and driver skill names
- Read when: running or refining the custom product ideation workflow
- Inputs: workflow discussion and draft skill templates
- Related: /skill-ideation/README.md

# Ideation Workflow

## Phase Map

| Phase                              | Main work                                                             | Outcome                                                                      | Driver skill                  | Source    |
| ---------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------- | --------- |
| 1. Raw idea forming                | shape the problem, user, intent, constraints, ambiguities             | `PRODUCT_OVERVIEW.md`                                                        | `tinne-01-idea-explorer`      | new draft |
| 2. Market / solution research      | analyze existing solutions, table stakes, gaps, strengths, weaknesses | `MARKET_RESEARCH.md`                                                         | `tinne-02-market-landscape`   | new draft |
| 3. JTBD / user core                | define users, jobs, triggers, desired outcomes, core scenarios        | PRD.md sections 2–4 (users, jobs, scenarios)                                 | `tinne-03-jtbd-modeler`       | new draft |
| 4. Feature shaping and initial PRD | define phased feature set and write initial PRD                       | `PRD.md`                                                                     | `tinne-04-prd-composer`       | new draft |
| 5. PRD multi-perspective attack    | challenge PRD from multiple viewpoints and tighten requirements       | updated `PRD.md`                                                             | `tinne-05-prd-red-team`       | new draft |
| 6. UX structure and screens        | derive workflows, IA, screens, states                                 | `UI_SKELETON.md`, `SCREENS.md`                                               | `tinne-06-ux-blueprint`       |           |
| 7. Optional wireframes / prototype | turn key flows into low-fi wireframes to expose UX gaps               | wireframes under `docs/design/`                                              | `tinne-07-wireframe-planner`  | new draft |
| 8. Doc sync and audit              | audit cross-doc consistency and blind spots                           | synced docs, optional audit report                                           | `tinne-08-doc-sync-audit`     |           |
| 9a. PRD to epics                   | slice PRD into sequenced epics, write into SCOPE.md                   | epic structure in `SCOPE.md`                                                 | `tinne-09-prd-to-epics`       |           |
| 9b. Epics to ExecPlans             | slice one epic into sequenced ExecPlan stubs, create DRAFT files      | DRAFT ExecPlan files in `docs/execution/execplans/active/`, INDEX.md updated | `tinne-10-epics-to-execplans` | new       |
| 9c. EP Writer                      | promote one DRAFT stub to a complete implementation contract          | ACTIVE ExecPlan file                                                         | `tinne-11-ep-writer`          | new       |

## Phase Gates

- Phase 2 can end with `continue`, `pivot`, or `park`.
- Phase 3 must make user focus concrete before feature shaping starts.
- Phase 5 is the requirements hardening gate before UX structure.
- Phase 6 and Phase 7 can force changes back into `PRD.md`.
- Phase 8 must complete before Phase 9 starts.
