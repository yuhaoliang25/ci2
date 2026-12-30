# WP-003 Handoff

**Status:** COMPLETE_PENDING_USER_REVIEW — ten core cases plus two supplementary contrast cases; WP-005 audit verified.  
**Last updated:** 2026-12-30 22:15 +08:00  
**Parent project:** `projects/VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911/`  
**Branch:** `research/video-anomaly-figure-storytelling-20261230-1911`  
**PR:** https://github.com/yuhaoliang25/ci2/pull/1 (draft)  
**Corpus:** WP-002 version 0.2; ten-paper core v0.1 retained.

## Objective and boundary

Inspect figures in selected VAD papers in full-paper context. Analyze reader question, claim, evidence, visual hierarchy, encoding, caption/body integration, and paper-level figure sequence. Do not infer figure quality from search metadata, abstracts, or connector full-text flags. SEC-10 is video-based industrial physical-interaction anomaly detection and must remain labeled as an adjacent contrast, not conventional surveillance VAD.

## Completed core cases

1. CORE-01 Hasan et al. (2016): main-paper Figures 1–12 and Table 1; supplementary Figures 13–37 summarized by family; filter-weight pages noted.
2. CORE-02 Liu et al. (2018): Figures 1–8 and Tables 1–3.
3. CORE-03 Sultani et al. (2018): Figures 1–9 and Tables 1–5.
4. CORE-04 Gong et al. (2019): Figures 1–7 and Tables 1–4.
5. CORE-05 Georgescu et al. (2021): Figure 1, Tables 1–4, Figures 2–3; supplementary Figures 4–11 summarized by role.
6. CORE-06 Liu et al. (2021): Figures 1–7 and Tables 1–2; appendix Figure 8, Table 3, Figures 9–11 summarized by role.
7. CORE-07 Ramachandra & Jones (2020): Figure 1, Tables 1–2, Figures 2–8; supplementary Figures 9–17 and Tables 3–5 summarized.
8. CORE-08 Liu et al. (2024) IPAD: Figures 1–6 and Tables 1–4.
9. CORE-09 Yu et al. (2025) INFP: Figures 1–7 and Tables 1–2.
10. CORE-10 Micorek et al. (2024) MULDE: Figures 1–4, Algorithm 1, Tables 1–4; supplementary Tables S1–S6, Figures S1–S3 summarized.

## Completed supplementary contrast cases (corpus v0.2)

11. SEC-09 Hu et al. (2025), *Noise-Resistant Video Anomaly Detection*: main-paper Figures 1–5; direct VAD.
12. SEC-10 Li et al. (2025), *Physics-Grounded Anomaly Detection (Phys-AD)*: main-paper Figures 1–6 and Tables 3–5; video-based industrial physical-interaction anomaly detection, adjacent contrast.

## Durable outputs

- Ten core case notes: `cases/CORE-01-HASAN16.md` through `cases/CORE-10-MULDE.md`.
- Supplementary case notes: `cases/SEC-09-HU25.md`, `cases/SEC-10-PHYSAD25.md`.
- `FIGURE_INDEX.md`: all ten core and two supplementary cases.
- `CROSS_PAPER_MATRIX.md`: full core comparison and two supplementary contrast updates.
- `EVIDENCE_LIMITATIONS.md`: provenance, case-specific limitations, and scope boundaries.
- `VISUAL_QUALITY_ASSESSMENT.md`: descriptive bands for inspected main-paper visuals and paper-level sequences, with page-linked rationale.

## Inspection provenance

The figures were inspected through Undermind's PDF-backed full-text reader, which returned source-PDF figure/page-region locators and enabled targeted inspection of figures, captions, and body-text context. The raw PDFs and screenshot crops were not downloaded and archived in GitHub. Do not describe this as a local PDF archive or separately archived manual screenshot review.

Targeted checks independently confirmed several correctness issues:
- IPAD Fig. 3 caption says percentages while the axes show frame counts.
- MULDE Fig. 4 labels AUC-ROC (%) while showing decimal ticks.
- Street Scene Fig. 4 extends beyond the FPR 0–1 interval used for legend AUC values; Fig. 5's range matches 0–1.
- Georgescu Fig. 1 shows five frames for illustration while experiments use seven.
- Phys-AD Fig. 4's caption conflicts with persistent/intermittent panel labels.

Supplementary materials were summarized by visual family/role where extensive; they were not always inspected panel-by-panel at the same depth as main-paper figures.

## Next authorized action

WP-004 has incorporated SEC-09 and SEC-10 as bounded supporting/counterexample cases and added two worked examples, without treating SEC-10 as conventional VAD. WP-005 has verified the descriptive visual-quality bands and completed the cross-document consistency audit. No further WP-003 work is required for the current user-review gate; reopen only for a specific evidence defect or user-directed scope change. The assessment is a diagnostic, not a universal ranking.

## Evidence discipline

- Record whether evidence came from PDF-backed reader regions, a raw PDF opened locally, or caption/text-only fallback.
- Distinguish direct visual observation from inference about author intent.
- Include figure/page locator and exact caption/body context for every substantive interpretation.
- Note unreadable panels, low-resolution exports, missing figures, and inaccessible supplements.
- Never store expiring signed URLs in the repository.
- Do not claim raw PDF download, screenshot archival, or experimental reproduction unless those actions actually occurred.

## Stop / escalation conditions

- If a paper's identity or DOI differs from the source PDF, stop and resolve identity before analysis.
- If a selected paper's figures are inaccessible or illegible, record the issue and ask WP-002 for a bounded corpus replacement only if necessary.
- Do not generalize from this twelve-case sample as if it were a systematic census of all VAD literature.
