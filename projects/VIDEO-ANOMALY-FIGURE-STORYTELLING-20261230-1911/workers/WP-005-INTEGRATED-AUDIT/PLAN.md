# WP-005 Plan — Integrated Project Audit

**Role:** Executor / independent reviewer  
**Status:** COMPLETE_PENDING_USER_REVIEW  
**Project authority:** `../PROJECT_CHARTER.md`, `../MASTER_CONTROL.md`, `../REQUIREMENT_LEDGER.md`, `../INTEGRATION_PLAN.md`, `../USER_BRIEF_SOURCE.md`  
**Audit principle:** Audit substance and evidence, not file existence or formatting alone.

## Objective

Determine whether the project has actually fulfilled the user's goal: research how strong video anomaly detection papers design figures and construct visual narratives, and translate the evidence into reusable academic-writing preparation materials.

The audit must test the whole chain:
user intent → account/library reuse → paper selection → actual figure analysis → cross-paper synthesis → operational writing guidance.

## Inputs

- Project-root authority and user-brief files.
- WP-001 account/workspace inventory, candidate pool, search/usage ledger, access gaps.
- WP-002 selection rubric, candidate matrix, corpus v0.2, exclusion log, version record, and handoff.
- WP-003 ten core plus two supplementary case notes, figure index, cross-paper matrix, evidence limitations, and visual-quality band assessment.
- WP-004 visual narrative model, design principles, workflow, checklist, seven worked examples, skill outline, and handoff.

## Path ownership

**Writable paths (WP-005 owns these):**
- `../FINAL_RESEARCH_SYNTHESIS.md`
- `workers/WP-005-INTEGRATED-AUDIT/PLAN.md`
- `workers/WP-005-INTEGRATED-AUDIT/HANDOFF.md`
- `workers/WP-005-INTEGRATED-AUDIT/AUDIT_REPORT.md`
- `workers/WP-005-INTEGRATED-AUDIT/REQUIREMENT_DISPOSITION.md`
- `workers/WP-005-INTEGRATED-AUDIT/REMEDIATION_LOG.md`

**Read-only inputs:** All project-root and WP-001–WP-004 outputs. Do not silently edit another package's source files. If a defect is found, record it and request a bounded correction from the owning package; the same AI may perform that correction only after recording the audit finding and updating the affected source.

## Audit dimensions

### A. User-intent fidelity
- Does the work answer the stated visual-storytelling question rather than drifting into a general VAD method survey?
- Are Undermind and Consensus existing materials used before global searches?
- Is account usage balanced and transparent?
- Is the corpus broader than the sewing/ViTEo context?

### B. Research corpus quality
- Are paper identities, DOIs, venues, years, and publication status accurate?
- Are direct VAD, industrial VAD, dataset/evaluation, adjacent image anomaly, and process-recognition papers classified correctly?
- Is the core/secondary selection defensible under the rubric?
- Are duplicates, exclusions, and access limitations documented?

### C. Figure-analysis depth
- Do all ten core papers and selected supplementary contrast cases have actual PDF-backed figure inspection rather than metadata-only summaries?
- Are the descriptive visual-quality bands applied consistently to inspected main-paper figures/tables and paper-level sequences?
- Are figure numbers/pages, captions, and body references recorded?
- Are direct observations distinguished from author interpretation?
- Are selected examples, synthetic figures, aggregate results, and supplementary evidence distinguished?
- Are weak figures, errors, failures, and counterexamples included?

### D. Cross-paper synthesis quality
- Are principles supported by multiple cases where possible?
- Are counterexamples and boundary conditions preserved?
- Are VAD-specific patterns separated from general scientific communication principles?
- Does the synthesis avoid declaring all selected papers' figures exemplary?
- Does the workflow provide executable decisions rather than generic words such as “make it clear”?

### E. Deliverable usability
- Can a researcher use the workflow, brief, and checklist without this chat?
- Do worked examples show actual design decisions and evidence boundaries?
- Is the proposed skill outline clearly labeled as not installed/adopted?
- Are file paths, handoffs, and authority relationships coherent?

### F. Repository and process hygiene
- Does the PR contain the whole project on the intended branch?
- Are temporary/uncertain claims labeled?
- Are signed URLs or ephemeral credentials absent from repository files?
- Are all required work packages and handoffs present?
- Is the project still unmerged pending the completion gate?

## Procedure

1. Re-read the project-root authority and user brief.
2. Check each requirement in REQUIREMENT_LEDGER.md against actual evidence and output paths.
3. Verify the WP-001 account balance and search ledger; ensure no unrecorded global search or unsupported quota claim.
4. Verify WP-002 selection and corpus version against the candidate inventory and rubric.
5. Read all ten core plus two supplementary WP-003 case notes; cross-check figure/page locators against FIGURE_INDEX.md and VISUAL_QUALITY_ASSESSMENT.md.
6. Check that evidence limitations and figure-analysis provenance are honestly stated.
7. Audit every WP-004 deliverable and FINAL_RESEARCH_SYNTHESIS.md for evidence links, counterexamples, operational specificity, and internal consistency.
8. Check cross-document terminology: VAD vs image anomaly, frame/event/region/track metrics, AUC vs localization, full-text availability vs figure inspection.
9. Record every requirement's disposition: PASS / PARTIAL / FAIL / NOT APPLICABLE, with evidence path and reason.
10. Record defects in REMEDIATION_LOG.md; fix only bounded, evidence-backed issues.
11. Re-run affected checks after remediation and update the handoff.
12. State whether the project is ready for user review, whether any further targeted research is justified, and whether the PR should remain draft or be marked ready for review.

## Required outputs

- `../FINAL_RESEARCH_SYNTHESIS.md`: user-facing synthesis of findings, standout examples, practical workflow, and evidence boundaries.
- `AUDIT_REPORT.md`: integrated assessment, findings, limitations, and completion recommendation.
- `REQUIREMENT_DISPOSITION.md`: one row per requirement with status, evidence, and rationale.
- `REMEDIATION_LOG.md`: defects, owners, corrections, verification, and residual issues.
- `HANDOFF.md`: final state and user-review boundary.

## Acceptance criteria

- Every user requirement has an evidence-backed disposition.
- All ten core papers plus SEC-09/SEC-10 have case notes and traceable figure/page locators.
- Main-paper visual-quality bands and paper-level sequence bands are evidence-backed and bounded.
- Figure-analysis claims distinguish observation, interpretation, and inference.
- The synthesis is operational and evidence-linked.
- Search/account usage and access limitations are explicit.
- The project can be understood and continued without chat history.
- No unresolved critical defect is hidden by an “all files exist” check.
- PR and merge state are accurately reported.

## Current execution boundary

WP-001 and WP-002 are accepted; WP-003 and WP-004 are complete and audit-verified. The final research synthesis has been added at the project root. All nine remediation items and all nine requirement dispositions are closed. The research/audit result is ready for user review; keep PR #1 Draft and unmerged until the user completion gate is satisfied.
