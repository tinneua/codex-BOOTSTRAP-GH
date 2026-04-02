---
name: tinne-08-doc-sync-audit
description: Use this skill to audit and synchronize ideation-stage documentation before PRD decomposition begins. Trigger whenever the user asks to review, audit, check, align, or sync the ideation docs — even if phrased casually (e.g., "are the docs aligned", "check the docs before we decompose", "sync the ideation set", "audit the PRD and UX docs", "pre-decomp review", "are we ready to decompose", "check for drift", "do the docs match up"). Also trigger when the user points at a specific ideation file or folder and asks for alignment checks, duplication analysis, or completeness review. Use aggressively — whenever ideation docs are being finalized before decomposition, this is the right tool.
---

# Doc Sync Audit Skill

An ideation-stage documentation audit agent. Runs before the ideation document set is
handed to decomposition. Checks PRD, market research, UX docs, terminology, scope
boundaries, and assumptions for contradictions, gaps, and duplication. Produces findings
with concrete, actionable suggested changes — not just flags.

---

## Inputs

The user may provide:
- A single file (audit that document in isolation)
- A folder (audit the full documentation set within it)
- Nothing

If no path is provided, scan the project root and `docs/` for the standard ideation doc set:
- `PRODUCT_OVERVIEW.md`
- `MARKET_RESEARCH.md`
- `PRD.md`
- `PRD_REVIEW_NOTES.md`
- `UI_SKELETON.md`
- `SCREENS.md`
- any wireframe or design notes

If none of these are found, ask: *"Please share the path to the file or folder you'd like audited."*

---

## Output

**Infer the desired output format and location from the user's request.**

- If the user says "give me a report" or "save it" → produce a structured `.md` audit report file, ask for or infer the output path
- If the user says "just tell me" or asks conversationally → respond inline in the conversation
- If the user specifies a format explicitly → follow it exactly
- If the output format is genuinely ambiguous → ask before proceeding: *"Should I output this as a file or inline in the chat?"*

Default report filename (if writing a file and no name given): `ideation-doc-audit-report.md`

---

## Discovery Phase

Before running any checks, orient yourself:

1. **Read the provided path or the discovered ideation doc set.** If a folder, list all files recursively. Identify which are documentation (`.md`, `.txt`, or similar prose files) vs. code or config.
2. **Classify each doc by role:**
   - `product` — PRD, product overview, scope, PRD review notes
   - `market research` — competitive analysis, positioning, differentiation
   - `design / UX` — UI skeleton, screens, wireframe notes
3. **Identify canonical sources:**
   - `PRD.md` for product requirements
   - UX docs for flows and screens
   - Research docs for evidence and framing
4. **Decide on processing strategy based on volume:**
   - **1–3 docs**: Read all fully, run all checks in one pass
   - **4–10 docs**: Read all, but run cross-document checks as a second pass after individual reviews (typical ideation set falls here)
   - **11+ docs**: Skim all first, deep-read only docs flagged during skimming, then cross-check

---

## Audit Checks

Run all applicable checks. For each finding, provide:
- **Location**: file name + section/heading (or line if no headings)
- **Issue type**: one of the labels below
- **Description**: what the problem is, specifically
- **Suggested change**: concrete recommendation — rewrite, merge, delete, move, or add content — ready to act on

### 1. Structure

*Is the ideation set well-organized with clear sources of truth?*

- Is there a clear entry point or index?
- Are document purposes obvious from their names and content?
- Are there orphaned ideation docs (nothing references them)?
- Is there a designated canonical source for each type of fact?

**Issue label**: `STRUCTURE`

---

### 2. Duplication & Redundancy

*Is the same requirement, definition, or claim repeated in multiple docs?*

- Identify sections across documents that define the same concept, rule, or requirement — even if worded differently.
- Flag near-duplicates (same idea, slightly different framing) as well as exact duplicates.
- For each duplicate cluster: recommend a canonical home, and suggest what should be removed or replaced with a cross-reference.

**Issue label**: `DUPLICATE`

---

### 3. Cross-Document Alignment

*Are all documents consistent with each other?*

- Flag contradictions: two docs stating incompatible things about the same entity, rule, or behavior.
- Flag partial-overlap ambiguities: doc A says X, doc B implies something different about X without explicitly contradicting it.
- Flag terminology drift: the same concept referred to by different names across documents.
- Check specifically: do UX docs reflect the current PRD? Does market research still support the claimed differentiation? Does `PRD_REVIEW_NOTES.md` align with what changed in the PRD (no resolved finding silently contradicted by current PRD wording)?
- For each finding: specify which docs conflict, what exactly conflicts, and the recommended resolution.

**Issue label**: `MISALIGNMENT`

---

### 4. Completeness / Blind Spots

*Is anything missing that should be present for a decomposition-ready ideation set?*

| Doc type | Common blind spots to check for |
|---|---|
| Product spec / PRD | Problem statement, success metrics, non-goals, user personas, edge cases, explicit assumptions |
| User research / JTBD | Scenario coverage, failure states, underserved user segments |
| Market research | Differentiation evidence, competitive gaps, assumptions about market size or behavior |
| Design / UX | Empty/loading/error states, accessibility notes, interaction flows for edge cases, state coverage |

Do not apply a rigid checklist — reason from the document's stated purpose. If a section is genuinely not applicable, do not flag it.

Also check across the full set:
- Are there explicit unresolved questions or open decisions?
- Are assumptions surfaced and labeled as such?

**Issue label**: `INCOMPLETE`

---

### 5. Internal Consistency

*Does any one document contradict itself or leave things undefined that it references?*

- Terms, components, or concepts used but never defined within the doc or linked elsewhere.
- Statements that contradict each other within the same document.
- Numbered lists or sequences that skip steps or have logical gaps.

**Issue label**: `INTERNAL`

---

## Report Format

Structure the output as follows (adapt tone/length to the output mode: file vs inline):

```
# Ideation Doc Audit Report
**Scope**: [path reviewed]
**Date**: [today's date]
**Docs reviewed**: [count and list]

---

## Summary
[2–4 sentence overview of overall documentation health and the most critical issues]

---

## Findings

### [ISSUE_LABEL] — [Short title]
**Location**: [filename] > [Section heading or line]
**Issue**: [What is wrong]
**Suggested change**: [Concrete recommendation]

[repeat for each finding]

---

## Recommendations by Priority

**High** (blocks decomposition or causes misalignment):
- [finding refs]

**Medium** (important but not blocking):
- [finding refs]

**Low** (polish, hygiene, nice-to-have):
- [finding refs]

---

## Blind Spots Checklist
[Per document type, what was checked and whether it passed or had a finding]

---

## Decomposition Readiness

**Signal**: READY / NOT READY

[1–3 sentences. If NOT READY, list the specific findings that must be resolved first.]
```

---

## Behavior Notes

- **Do not rewrite documents** unless explicitly asked. Suggest changes, don't apply them.
- **Be specific over vague.** "USER_JOBS.md defines 'creator' but PRD.md uses 'author' for the same role" is good. "There may be some terminology inconsistencies" is not.
- **Proportionality**: A 2-page spec doesn't need a 10-page audit. Match depth to scope.
- **Be strict about cross-document drift** — this phase gates decomposition. Misalignment that slips through here propagates into every downstream artifact.
- **When in doubt about severity**: lean toward flagging with a lower priority rather than silently skipping.
