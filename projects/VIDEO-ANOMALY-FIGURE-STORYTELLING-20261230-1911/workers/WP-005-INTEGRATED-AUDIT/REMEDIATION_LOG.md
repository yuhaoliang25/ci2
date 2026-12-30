# Remediation Log — Integrated Audit

**Status:** IN_PROGRESS  
**Owner:** WP-005 auditor, coordinating bounded corrections with WP-001–WP-004  
**Rule:** Every issue is recorded before source files are changed. A correction is complete only after the changed source is re-read and its dependent records are reconciled.

| ID | Finding | Owner | Planned correction | Verification | Status |
|---|---|---|---|---|---|
| F-01 | WP-002 Handoff says no paper selected/no corpus frozen, contradicting its Plan, Paper Corpus, and Corpus Version Record. Candidate Matrix also says no corpus is frozen. | WP-002 | Update Handoff to accepted v0.1 state and correct Candidate Matrix status. Preserve the fact that visual quality was unknown at selection time. | Re-read both files and compare with Corpus Version Record. | OPEN |
| F-02 | WP-003 Figure Index, Cross-Paper Matrix, and Evidence Limitations headers still describe Batch 1 / three-paper state although their bodies cover all ten core cases. | WP-003 | Correct status headers and explicitly state ten-paper coverage plus supplement-depth limitations. | Re-read all three files; compare IDs and counts with ten case notes. | OPEN |
| F-03 | WP-001 Consensus inventory is stale: current connected accounts contain five existing threads (2/2/1), not 1/0/0. Root libraries are still empty. | WP-001 | Record all five thread links, titles, topical scope, candidate-lead value, and the fact that none directly studies figure storytelling. Add relevant VAD leads to the candidate inventory without promoting them automatically. | Re-run current account thread/library inventory; compare with updated files. | OPEN |
| F-04 | Consensus usage snapshot is stale (old 55% / 5% / 0%). Current usage is 83% / 31% / 22%. | WP-001 | Update account usage and allocation policy; prefer accounts B/C for any future justified search. | Re-read ledger and confirm values match current usage results. | OPEN |
| F-05 | WP-002 rubric defines descriptive visual-quality bands, but the ten case notes do not apply them consistently. | WP-003 / WP-004 | Add a bounded assessment of selected figure anchors and paper-level visual sequences. Use evidence-backed descriptive bands; do not force a top-tier rating. Update synthesis with the added contrast evidence. | Every rating points to a figure/page and states the reason/boundary. | OPEN |
| F-06 | WP-003 Plan wording says to download/open actual PDFs, but the recorded workflow used Undermind's PDF-backed full-text reader; no local PDF or screenshot archive exists. | WP-003 | Clarify the actual tool-mediated PDF inspection provenance and explicitly distinguish it from local raw-PDF archival. | Re-read Plan, Handoff, Evidence Limitations, and case notes for consistent wording. | OPEN |
| F-07 | Existing Consensus threads surfaced recent CVPR 2025 VAD/industrial-video anomaly papers absent from the original candidate pool. | WP-001 / WP-002 / WP-003 | Add two bounded secondary contrast cases: Hu et al. (2025) direct VAD and Li et al. (2025) physical-interaction industrial video anomaly detection, explicitly classified. Do not alter the ten-paper core set. | Check source identity, full-text status, figure/page evidence, and corpus version record. | OPEN |
| F-08 | PR body and project root statuses lag behind later WP-003/WP-004 work. | WP-005 | Update PR body and Master Control only after remediation; keep PR Draft and unmerged. | Compare PR metadata, Master Control, work-package handoffs, and GitHub branch state. | OPEN |
| F-09 | Final integrated audit has not yet checked all corrected files and evidence links together. | WP-005 | Run a final cross-document consistency pass and update Requirement Disposition. | All partial requirements resolved or explicitly bounded; no stale status remains. | OPEN |

## Completed corrections

None at audit start. Record commit references and re-read evidence here as corrections are completed.
