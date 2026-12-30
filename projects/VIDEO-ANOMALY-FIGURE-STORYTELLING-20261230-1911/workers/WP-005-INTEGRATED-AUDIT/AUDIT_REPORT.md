# Integrated Audit Report — Video Anomaly Detection Figure Storytelling

**Audit status:** COMPLETE — integrated audit and remediation verified; ready for user review  
**Audit date:** 2026-12-30 (+08:00)  
**Auditor role:** WP-005 independent reviewer / executor  
**Project branch:** `research/video-anomaly-figure-storytelling-20261230-1911`  
**PR:** [#1 — Video Anomaly Detection Figure Storytelling Research](https://github.com/yuhaoliang25/ci2/pull/1)  
**Authority:** Project Charter, Master Control, Requirement Ledger, Integration Plan, User Brief Source, and WP-005 Plan.

## 1. Executive finding

The project has produced substantial, relevant research rather than merely scaffolding:

- WP-001 inventoried existing Undermind material and five Consensus threads, refreshed the account-usage snapshot, and appended additional VAD candidate leads.
- WP-002 selected ten core papers and ten secondary papers in corpus v0.2, with explicit task classes and access limitations. The ten-paper core remains unchanged.
- WP-003 created twelve paper-level case notes with PDF-backed figure/page locators, figure index, cross-paper matrix, evidence limitations, and a descriptive visual-quality band assessment.
- WP-004 produced a visual-narrative model, twenty design principles, an executable figure-planning workflow, a review checklist, seven worked examples, and a proposed skill outline.
- WP-005 created the project-root FINAL_RESEARCH_SYNTHESIS.md as the concise user-facing integration of findings, standout cases, workflow, and evidence limits.

The ten core cases span foundational temporal regularity and prediction, weak supervision, memory reconstruction, multi-task learning, hybrid motion/appearance, dataset/evaluation design, industrial VAD, frequency prioritization, and probabilistic density estimation. The evidence repeatedly supports a central conclusion: most sampled VAD papers use functional conventional graphics; stronger visual storytelling comes from figures that answer distinct reader questions in sequence, expose actual information dependencies, connect temporal/spatial evidence to ground truth, and preserve counterexamples and limitations.

**The research substance and integrated project are ready for user review.** The audit found stale and contradictory handoffs/status headers, an incomplete Consensus inventory, an outdated account-usage snapshot, and inconsistent use of the rubric's visual-quality bands. All nine remediation items have now been closed through source corrections, rereads, dependent-file reconciliation, and a final PR-state check. The remaining caveats are explicit research-scope and inspection-provenance limits, not unresolved defects.

## 2. Audit scope and evidence inspected

Read the complete project-root authority files and the WP-005 Plan/Handoff. Inspected:

- WP-001 account/workspace inventory, access gaps, paper candidates, and search/usage ledger.
- WP-002 selection rubric, candidate matrix, paper corpus v0.1, corpus version record, exclusion log, Plan, and Handoff.
- WP-003 Plan, Handoff, figure index, cross-paper matrix, evidence-limitations log, and all ten core case notes.
- WP-004 Plan, Handoff, visual-narrative model, figure-design principles, planning workflow, review checklist, worked examples, and skill-module outline.
- Current GitHub PR #1 state and changed-file list.
- Current Consensus account usage, root libraries, and research-thread inventories across all three connected accounts.
- Targeted PDF-backed Undermind full-text checks for IPAD Fig. 3, MULDE Fig. 4, Street Scene Figs. 4–5, and Georgescu Fig. 1.

No broad global literature search was launched. The targeted PDF checks used existing references in the Industrial Video Anomaly Detection workspace.

## 3. Findings by audit dimension

### A. User-intent fidelity — PASS WITH BOUNDED EXTENSION

The work remains focused on how VAD papers communicate scientific claims through figures and paper-level sequencing. It has not drifted into a generic VAD method survey or ViTEo method-design task. The synthesis consistently distinguishes figure design from scientific validity and avoids treating visual polish as proof.

The ten-paper core corpus is broad enough for a first synthesis, but its recent-paper coverage was thinner than the available connected research material justified. Two high-value CVPR 2025 papers surfaced in previously existing Consensus research threads and were absent from the original candidate inventory. They are being added as bounded secondary contrast cases, not silently replacing the frozen core.

### B. Existing research-material reuse and account balance — PARTIAL, CORRECTION REQUIRED

Undermind was used substantially: three deep-search reports were opened, four semantic searches were run against existing workspace libraries, candidate references were deduplicated, and full-text figure analysis was performed. No global Undermind search was launched.

The original Consensus inventory was incomplete. A fresh inventory found five existing research threads across the three accounts, not one thread on the primary account and none on the others. The five threads are sewing/process-specific and do not directly analyze figure storytelling, so they must not be treated as direct evidence for this project's conclusions. They do, however, contain additional VAD candidate leads, including two recent CVPR 2025 papers now selected for bounded secondary analysis.

The current Consensus root libraries remain empty (zero saved papers in each account). Usage has changed since the earlier snapshot:
- Primary: 83% used; usage remains.
- Consensus account B: 31% used; usage remains.
- Consensus account C: 22% used; usage remains.

The earlier 55% / 5% / 0% snapshot is stale and must be replaced. If a future search becomes necessary, account B and account C are the preferred starting points; do not spend the primary account by default.

### C. Corpus quality — PASS FOR CORE v0.1; SECONDARY UPDATE IN PROGRESS

The core corpus is not selected solely by citation count or venue. It has clear classification boundaries between direct VAD, dataset/evaluation work, industrial VAD, and adjacent image/process tasks. All ten core papers have PDF availability and paper-level case notes.

The core corpus is intentionally surveillance-heavy relative to industrial VAD, and the limitation is disclosed. The selected papers include a useful mix of methods and figure roles. The secondary corpus also preserves recent evaluation and object-centric industrial leads.

The additional Consensus leads included two peer-reviewed CVPR 2025 papers with accessible PDF-backed full text; both have now been added as supplementary cases:
- Hu et al., *Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory* — direct VAD (SEC-09).
- Li et al., *Towards Visual Discrimination and Reasoning of Real-World Physical Dynamics: Physics-Grounded Anomaly Detection* — video-based industrial physical-interaction anomaly detection (SEC-10); explicitly retained as an adjacent contrast rather than conventional surveillance VAD.

### D. Figure-analysis depth — PASS WITH PROVENANCE QUALIFICATION

All ten core case notes include figure/page locators, narrative roles, visible encodings, strengths, weaknesses, and transferable lessons. The figure index and evidence-limitations log cover all ten cases. Several case notes also record explicit counterexamples, caption/axis mismatches, and task-boundary issues.

Targeted full-text checks independently confirmed:
- IPAD Fig. 3's caption says percentages while the axes show frame counts.
- MULDE Fig. 4 labels the y-axis as AUC-ROC (%) while showing decimal ticks.
- Street Scene Fig. 4's plotted FPR range extends beyond the 0–1 interval used for its legend AUC; Fig. 5's range matches 0–1.
- Georgescu Fig. 1 depicts five frames for illustration while the experiments use seven.

**Provenance qualification:** the actual paper figures were inspected through Undermind's PDF-backed full-text reader and its page-region locators. The raw PDFs and screenshot crops were not downloaded and archived in GitHub. The current evidence is tool-mediated PDF inspection, not a separately archived local-PDF inspection. Update the WP-003 Plan wording so it does not imply a local download occurred when it did not. Keep this limitation explicit; do not downgrade it to metadata-only inspection.

### E. Visual-quality assessment and cross-paper synthesis — PARTIAL, REMEDIATION REQUIRED

The case notes contain strong qualitative judgments and counterexamples, and WP-004 links recommendations to traceable cases. However, WP-002's rubric defines descriptive visual-communication bands (Exemplary / Effective / Functional / Problematic / Not assessable) but the case corpus does not apply those bands consistently to selected figures or paper-level sequences.

A bounded assessment is now recorded in VISUAL_QUALITY_ASSESSMENT.md for inspected main-paper figures/tables and each paper-level sequence. The bands are descriptive, evidence-based labels, not a numerical ranking. No figure in this sample is forced into the Exemplary band.

### F. Deliverable usability — PASS WITH STATUS CLEANUP

WP-004 outputs are operational and suitable for future academic-writing skill development. The workflow starts with claims and evidence, not software; it includes decision gates, figure briefs, caption/body integration, and both figure-level and paper-level audits. The checklist is usable, and worked examples show concrete figure redesign decisions.

The skill outline is explicitly a proposal only. No skill has been installed or adopted, and no upstream framework integration has been performed.

### G. Repository and process hygiene — PARTIAL, CORRECTION REQUIRED

The project is correctly held on the dedicated branch and open Draft PR #1; no work has been merged into `main`. The PR must remain Draft through this audit and user review.

Several durable files contradict later accepted work:
- WP-002 Handoff still says no paper was selected and no corpus was frozen, while the Plan, Corpus, and Version Record show ten core and eight secondary papers frozen as v0.1.
- WP-002 Candidate Matrix still says no corpus is frozen.
- WP-003 Figure Index still says only Batch 1 / three papers are complete.
- WP-003 Cross-Paper Matrix still labels itself a three-paper preliminary matrix despite containing all ten cases.
- WP-003 Evidence Limitations still labels its status as Batch 1 despite containing ten-paper coverage.
- WP-001 inventory status headers and the account-usage ledger do not reflect the latest inspection state.

These were status-hygiene failures, not evidence that the underlying work did not occur. WP-001–WP-004 handoffs, status headers, corpus records, and project-root authority files have now been reconciled. The PR body has also been updated to reflect the current work and limitations.

## 4. Overall completion decision

**Current decision: READY FOR USER REVIEW — integrated audit complete.**

Verified outcomes:
1. Consensus inventory and account-usage ledger reflect the current connected-account state.
2. WP-001–WP-004 handoffs, plans, corpus records, figure indexes, matrices, and evidence limitations are reconciled.
3. SEC-09/SEC-10 and visual-quality bands are recorded with figure/page evidence.
4. All nine requirements have evidence-backed dispositions; R-06 and R-08 carry explicit, non-blocking boundaries/limitations.
5. All nine remediation items are closed.
6. PR #1 body is current; a fresh GitHub check confirmed the PR remains Open, Draft, unmerged, and based on main. Its changed-file list contains only this project folder and its work-package outputs.

**Completion boundary:** The research/audit work is ready for user review. Do not merge or mark the user-review gate satisfied until the user has reviewed the integrated result.

Even after those conditions pass, keep PR #1 Draft and unmerged until the user has reviewed the integrated result and the completion gate is explicitly satisfied.


## 5. Final verification record

- Re-read the current project-root authority files and the corrected WP-001–WP-005 Plans/Handoffs.
- Re-read the updated corpus v0.2, Corpus Version Record, WP-003 Figure Index, Cross-Paper Matrix, Evidence Limitations, and Visual Quality Assessment.
- Verified the WP-004 synthesis headers and additions for SEC-09/SEC-10; seven worked examples and the project-root FINAL_RESEARCH_SYNTHESIS.md are present.
- Verified Requirement Disposition contains one outcome for each R-01 through R-09 and that the remediation log closes F-01 through F-09.
- Re-fetched PR #1 and confirmed it is Open, Draft, unmerged, on the intended branch with base main. The changed-file list contains only project-root and WP-001–WP-005 files within this project.
- No broad global literature search was launched; no raw PDF or screenshot archive was claimed.
