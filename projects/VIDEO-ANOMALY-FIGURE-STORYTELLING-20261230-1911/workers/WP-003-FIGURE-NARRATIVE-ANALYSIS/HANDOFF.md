# WP-003 Handoff

**Status:** IN_PROGRESS  
**Last updated:** 2026-12-30 20:10 +08:00  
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

## Completed batch 2

4. CORE-04 Gong et al. (2019): Figures 1–7 and Tables 1–4.
5. CORE-05 Georgescu et al. (2021): Figure 1, Tables 1–4, Figures 2–3; supplementary Figures 4–11 summarized by role.
6. CORE-06 Liu et al. (2021): Figures 1–7 and Tables 1–2; appendix Figure 8, Table 3, Figures 9–11 summarized by role.

## Completed batch 3

7. CORE-07 Ramachandra & Jones (2020): Figure 1, Tables 1–2, Figures 2–8; supplementary Figures 9–17 and Tables 3–5 summarized.
8. CORE-08 Liu et al. (2024) IPAD: Figures 1–6 and Tables 1–4.

## Next batch

Batch 4 is CORE-09 to CORE-10:
9. Yu et al. (2025), *INFP: Industrial Video Anomaly Detection via Frequency Prioritization*.
10. Micorek et al. (2024), *MULDE: Multiscale Log-Density Estimation via Denoising Score Matching for Video Anomaly Detection*.

## Durable outputs

- `cases/CORE-01-HASAN16.md`
- `cases/CORE-02-LIU17.md`
- `cases/CORE-03-SULTANI18.md`
- `cases/CORE-04-GONG19.md`
- `cases/CORE-05-GEORGESCU20.md`
- `cases/CORE-06-LIU21C.md`
- `cases/CORE-07-STREET-SCENE.md`
- `cases/CORE-08-IPAD.md`
- `FIGURE_INDEX.md` (partial, eight papers)
- `CROSS_PAPER_MATRIX.md` (preliminary batches 1–3)
- `EVIDENCE_LIMITATIONS.md` (batches 1–3)

## Next authorized action

Use Undermind's full-text reader to inspect CORE-09 and CORE-10, one paper at a time. Write each case note immediately, then update the figure index, cross-paper matrix, and evidence limitations. These are the final two core papers; after them, conduct a full integrated audit before drafting general principles.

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
