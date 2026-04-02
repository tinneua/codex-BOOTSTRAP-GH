---
name: tinne-03-jtbd-modeler
description: Turn the product idea and market context into a user-centered jobs-to-be-done model. Produces primary/secondary users, anti-personas, jobs, motivations, triggers, desired outcomes, pain points, and core scenarios for the PRD. Use when anchoring product scope in user outcomes before writing features. Trigger phrases: "who is this for", "JTBD", "users section of PRD", "jobs to be done", "before writing requirements".
---

# JTBD Modeler

Keep product definition anchored in user outcomes, not features.

## Inputs

Read available product context in this order: `PRODUCT_OVERVIEW.md`, `MARKET_RESEARCH.md`, founder notes, user anecdotes, or any equivalent. If inputs are insufficient to identify users or jobs, surface the gaps explicitly before proceeding.

## Workflow

| Step | Action | Key Rule |
|---|---|---|
| 1 | Define the user set | Primary users drive MVP scope; name anti-personas |
| 2 | Model the jobs | Jobs describe outcomes, not features |
| 3 | Capture friction and progress | Ground pains in current workflow behavior |
| 4 | Write core scenarios | Few crisp scenarios over a long catalog |
| 5 | Write PRD output | Fill section 2 and Product Intent of PRD.md |

### Step 1 — Define the user set

- **Primary users** — the hiring agent; whose job the product is primarily designed to fulfill. Determines MVP scope.
- **Secondary users** — interact with outputs or depend on the product but are not the main reason it exists.
- **Supporting stakeholders** — influence adoption or success without directly using the product.
- **Anti-personas** — users who might want the product but should be deliberately excluded to protect focus. Name them and state why they are out.

### Step 2 — Model the jobs

For each primary user, use Job Story format:
> **When** [situation / trigger], **I want to** [motivation], **so I can** [desired outcome].

Also capture:
- **primary job** — core reason they would hire the product
- **secondary jobs** — supporting functional, emotional, or social jobs
- **current workaround** — what they do today instead

### Step 3 — Capture friction and progress

- pains in the current workflow
- obstacles or anxieties
- signs of success from the user's point of view
- why current alternatives are insufficient

### Step 4 — Write core scenarios

- highest-frequency scenario
- highest-value scenario
- failure / breakdown scenario (current workflow breaks down — often the moment the product wins)
- first-time user scenario if onboarding is a known risk

Each scenario: **user | context | trigger | goal | outcome**

### Step 5 — Write PRD output

PRD.md section 2 is intentionally sparse. Populate it fully:

```
Primary users:     [type — primary job — motivation]
Secondary users:   [type — role in system]
Anti-personas:     [type — reason excluded]
User jobs:         [Job Story per primary user; mark primary vs secondary job]
Triggers:          [what causes the job to appear]
Desired outcomes:  [what success looks like to the user]
Pain points:       [friction in current workflow]
Core scenarios:    [brief label per scenario]
Non-users / non-jobs: [explicit exclusions]
```

Also update `## 1) Product Intent` (vision / problem / why now) if the job model sharpens it.

## Boundaries

**Always**: keep jobs outcome-focused; note which jobs are evidenced vs assumed; name anti-personas when scope is at risk; use Job Story format to prevent feature drift.

**Ask First**: when trigger is unclear or too broad; when only one persona is emerging (tunnel vision risk); when primary and secondary jobs are indistinguishable (may mean the user set needs splitting).

**Never**: write feature-shaped jobs ("user needs a dashboard"); invent motivations without a source signal; combine primary and secondary jobs under one user if they belong to different hiring contexts.

## Handoff

Output should make the PRD's feature requirements easier to scope by clarifying:
- which features serve primary jobs
- which scenarios must work in MVP
- which ideas are attractive but misaligned with core user outcomes
