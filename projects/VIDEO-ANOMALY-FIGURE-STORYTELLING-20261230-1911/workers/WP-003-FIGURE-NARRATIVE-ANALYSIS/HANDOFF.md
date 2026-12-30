# WP-003 Handoff

**Status:** IN_PROGRESS  
**Last updated:** 2026-12-30 19:48 +08:00  
**Parent project:** `projects/VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911/`  
**Branch:** `research/video-anomaly-figure-storytelling-20261230-1911`  
**PR:** https://github.com/yuhaoliang25/ci2/pull/1 (draft)  
**Corpus:** WP-002 version 0.1

## Objective and boundary

Inspect actual figures in selected VAD papers in the context of the full paper. Analyze the reader question, claim, evidence, visual hierarchy, encoding, caption/body integration, and paper-level figure sequence. Do not infer figure quality from search metadata, abstracts, or connector full-text flags.

## Completed

- Read WP-003 Plan and current project authority files.
- Updated the WP-003 execution plan with exact output paths, per-paper workflow, signed-PDF-link handling, and evidence standards.
- Confirmed the WP-002 corpus v0.1 includes ten core papers and eight secondary papers; all ten core PDFs have returned available download links.
- No PDF has yet been downloaded/opened and no figure has yet been inspected.

## Current batch

Batch 1 is CORE-01 to CORE-03:
1. Hasan et al. (2016), *Learning Temporal Regularity in Video Sequences*.
2. Liu et al. (2017/2018), *Future Frame Prediction for Anomaly Detection — A New Baseline*.
3. Sultani et al. (2018), *Real-World Anomaly Detection in Surveillance Videos*.

## Durable outputs to create

- `cases/CORE-01-HASAN16.md` through `cases/CORE-10-MULDE.md`
- `FIGURE_INDEX.md`
- `CROSS_PAPER_MATRIX.md`
- `EVIDENCE_LIMITATIONS.md`

## Next authorized action

Request fresh PDF links for CORE-01 to CORE-03, download the PDFs, open them, and inspect the complete figure sequence plus captions and body-text references. Write each case note immediately after its paper is analyzed.

## Evidence discipline

- Record actual PDF filename, page count, figure number, page, and inspection status.
- Distinguish direct visual observation from inference about the author's intent.
- Include exact body-text/caption context for each interpretation.
- Note unreadable panels, low-resolution exports, missing figures, and inaccessible supplements.
- Never store expiring signed URLs in the repository.

## Stop / escalation conditions

- If the actual PDF differs from the bibliographic record, stop and resolve identity before analysis.
- If a core paper's figures are inaccessible or illegible, record the problem and ask WP-002 for a bounded corpus replacement only if necessary.
- Do not generalize from three papers; the first batch establishes the analysis format, not the final cross-paper conclusions.
