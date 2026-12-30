# WP-003 Handoff

**Status:** IN_PROGRESS  
**Last updated:** 2026-12-30 19:55 +08:00  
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
- Completed PDF-backed visual inspection of CORE-01, CORE-02, and CORE-03 through Undermind's full-text reader, including figures, captions, and body-text references.
- Created three case notes, a partial figure index, a preliminary cross-paper matrix, and an evidence-limitation log.

## Completed batch 1

1. CORE-01 Hasan et al. (2016): main-paper Figures 1–12 and Table 1; supplementary Figures 13–37 summarized by family; filter-weight pages noted.
2. CORE-02 Liu et al. (2018): Figures 1–8 and Tables 1–3.
3. CORE-03 Sultani et al. (2018): Figures 1–9 and Tables 1–5.

## Next batch

Batch 2 is CORE-04 to CORE-06:
4. Gong et al. (2019), *Memorizing Normality to Detect Anomaly*.
5. Georgescu et al. (2021), *Anomaly Detection in Video via Self-Supervised and Multi-Task Learning*.
6. Liu et al. (2021), *Hybrid Video Anomaly Detection via Memory-Augmented Flow Reconstruction and Flow-Guided Frame Prediction*.

## Durable outputs

- `cases/CORE-01-HASAN16.md`
- `cases/CORE-02-LIU17.md`
- `cases/CORE-03-SULTANI18.md`
- `FIGURE_INDEX.md` (partial)
- `CROSS_PAPER_MATRIX.md` (preliminary batch 1)
- `EVIDENCE_LIMITATIONS.md`

## Next authorized action

Use Undermind's full-text reader to inspect CORE-04 to CORE-06, one paper at a time to avoid output truncation. Write each case note immediately, then update the figure index, cross-paper matrix, and evidence limitations. Do not draw final field-wide conclusions until all core papers have been examined.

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
