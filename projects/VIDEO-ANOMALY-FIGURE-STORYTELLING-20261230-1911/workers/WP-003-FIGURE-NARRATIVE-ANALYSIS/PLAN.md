# WP-003 Plan — Figure and Visual-Narrative Case Analysis

**Role:** Executor (corpus v0.2: ten-paper core retained, two supplementary contrast cases added)  
**Status:** COMPLETE_PENDING_INTEGRATED_AUDIT  
**Project authority:** `../PROJECT_CHARTER.md`, `../MASTER_CONTROL.md`, `../REQUIREMENT_LEDGER.md`, `../INTEGRATION_PLAN.md`  
**Corpus authority:** `../WP-002-PAPER-CORPUS-SELECTION/PAPER_CORPUS.md` and `CORPUS_VERSION.md` (v0.2; core v0.1 retained)

## Objective

Analyze actual figures in selected video anomaly detection papers, in context, to explain how visual choices communicate research claims and how figures work together across a paper. The output must be evidence-backed figure analysis, not aesthetic impressions or generic design advice.

## Inputs

- Frozen corpus v0.2 from WP-002 (ten core + ten secondary; SEC-09/SEC-10 are the two focused supplementary cases analyzed here).
- Full-text papers, actual figure pages/images, captions, and relevant body text.
- Figure-analysis dimensions in `../PROJECT_CHARTER.md`.
- Selection rationale and limitations in WP-002 `PAPER_CORPUS.md`, `SELECTION_RUBRIC.md`, and `EXCLUSION_LOG.md`.

## Path ownership

**Writable paths (WP-003 owns these):**
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/PLAN.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/HANDOFF.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-01-HASAN16.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-02-LIU17.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-03-SULTANI18.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-04-GONG19.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-05-GEORGESCU20.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-06-LIU21C.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-07-STREET-SCENE.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-08-IPAD.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-09-INFP.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/CORE-10-MULDE.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/SEC-09-HU25.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/cases/SEC-10-PHYSAD25.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/FIGURE_INDEX.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/CROSS_PAPER_MATRIX.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/EVIDENCE_LIMITATIONS.md`
- `workers/WP-003-FIGURE-NARRATIVE-ANALYSIS/VISUAL_QUALITY_ASSESSMENT.md`

**Read-only inputs:** WP-001 and WP-002 outputs and project-root authority files. Do not edit another worker's source files.

## Per-paper procedure

1. Use the Undermind PDF-backed full-text reader for selected references; request focused figure/page-region analysis and retain the returned page and region locators. Use raw PDF download only when it materially improves inspection or is required to resolve a figure-resolution problem; signed URLs are short-lived and must not be stored in GitHub.
2. Record the actual inspection route precisely: PDF-backed reader region inspection, raw PDF opened locally, or caption/text-only fallback. Do not claim a local PDF download or screenshot archive unless those artifacts were actually created and persisted.
3. Read the paper's abstract, introduction, problem formulation, method, experiments, and conclusion sufficiently to reconstruct its argument.
4. Map the paper's main claims and the reader questions that need answering.
5. Inspect every figure in the core paper as an actual image/page, not only a text description. If a figure contains multiple panels, inspect all panels at readable resolution.
6. For each figure, record its role, claim supported, reading order, panel structure, visual encoding, annotations, legend, caption, and references from the body.
7. Examine whether the figure reduces cognitive load, exposes important distinctions, and makes the method/evidence inspectable.
8. Identify ambiguities, misleading visual choices, missing baselines, scale distortions, cherry-picking risks, and unsupported visual implications.
9. Reconstruct the paper-level figure sequence: what each figure establishes, what it presupposes, and how the sequence advances the argument.
10. Record transferable lessons and the conditions under which they do or do not transfer.
11. Write each case note as soon as that paper is inspected; do not wait for all ten papers before saving findings.

## Figure analysis record

Each figure record must include:
- Paper ID and full bibliographic identity.
- Figure number, page, and source locator.
- Inspection status: actual image inspected / PDF page inspected / caption only / metadata only.
- Narrative role and reader question.
- Main claim and evidence represented.
- Panel sequence and visual hierarchy.
- Visual encodings and their semantics.
- Caption/body-text relationship.
- Strengths, weaknesses, and possible misleading effects.
- Transferable principle, counterexample, and context boundary.

## Required outputs

- One case-study note per core paper under `cases/`.
- `FIGURE_INDEX.md`: figure-level index with paper and figure locators.
- `CROSS_PAPER_MATRIX.md`: comparison of figure roles, narrative structures, and visual techniques.
- `EVIDENCE_LIMITATIONS.md`: unavailable figures, incomplete context, resolution problems, and inference boundaries.
- `VISUAL_QUALITY_ASSESSMENT.md`: descriptive bands for inspected main-paper figures/tables and paper-level sequences, with evidence-based rationale and explicit boundaries.
- `HANDOFF.md`: current inspected papers, completed figures, pending work, and next action.

## Acceptance criteria

- Every core case has actual-figure evidence and paper context.
- Claims about a figure are traceable to a figure number/page and source.
- Figure-level analysis and paper-level narrative are both present.
- Cross-paper comparisons distinguish repeated conventions from effective design principles.
- Descriptive visual-communication bands are applied to inspected main-paper figures/tables and each paper-level sequence; ratings cite figure/page evidence and do not become a blanket paper score.
- Unavailable figures and partial inspections are labeled honestly.
- The analysis includes counterexamples and design trade-offs, not only praise.
- A new executor can continue from the case notes and handoff without relying on chat history.

## Current execution boundary

All ten core papers (frozen in v0.1 and retained in corpus v0.2) and two selected secondary contrast cases (SEC-09 and SEC-10) have been inspected through the PDF-backed full-text reader and have durable case notes. Figure index, cross-paper matrix, evidence limitations, and visual-quality assessment cover all twelve analyzed cases. Supplementary materials were summarized by role where extensive. Raw PDFs and screenshot crops are not archived in the repository. WP-005 has verified the package; it is ready for user review. Reopen only if a specific unsupported claim, missing locator, or user-directed scope change is raised.
