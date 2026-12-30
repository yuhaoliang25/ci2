# Evidence Limitations — WP-003

**Status:** Current — ten core cases plus two supplementary contrast cases (SEC-09/SEC-10).  
**Purpose:** Preserve what was actually inspected, what remains unavailable, and which inferences must be bounded.

## 1. Inspection provenance

| Paper | Source | Scope inspected | Inspection status |
|---|---|---|---|
| CORE-01 Hasan et al. (2016) | Undermind full-text reader, cite key Has16 | Main-paper Figs. 1–12 and Table 1; supplement Figs. 13–37 summarized by family; filter weights pp. 38–40 noted | PDF-backed visual inspection; supplementary figures not individually analyzed |
| CORE-02 Liu et al. (2018) | Undermind full-text reader, cite key Liu17 | Figs. 1–8 and Tables 1–3 | PDF-backed visual inspection |
| CORE-03 Sultani et al. (2018) | Undermind full-text reader, cite key Sul18 | Figs. 1–9 and Tables 1–5 | PDF-backed visual inspection |

The full-text reader reports source as PDF and supplies figure-region locators. No raw page screenshots or extracted figure image files have been committed to the repository. The source PDFs have not been downloaded into the project repository.

## 2. Paper-specific limitations

### CORE-01 — Hasan et al. (2016)

- Supplementary figures 13–37 were grouped by visual family, not individually analyzed at the same depth as main-paper Figures 1–12.
- The filter-weight tiles on pages 38–40 are noted but not analyzed filter-by-filter.
- Heatmaps have no numeric color scale; the color semantics differ across some figures (blue/red vs green/red).
- Score dips can represent learned irregularity without matching dataset anomaly labels.
- Some plots are selected examples and do not establish aggregate generalization or localization.

### CORE-02 — Liu et al. (2018)

- The supplied PDF contains the 10-page main paper only; no supplementary pages were present.
- Qualitative figures 1, 7, and 8 show selected examples and cannot establish population-level behavior.
- Optical-flow maps in Figure 7 lack a visible color key.
- Tables report point estimates without uncertainty or repeated-run variability.
- The paper's prose describes gains in one place as around 3–5 points, but the displayed Ped1 comparison gives a 7.6 percentage-point gap to the nearest listed comparator; this discrepancy should be checked against the original text and protocol if cited in a final synthesis.

### CORE-03 — Sultani et al. (2018)

- Qualitative Figures 7–8 are selected examples, not a representative sample.
- Figure 6's caption lists a proposed unconstrained curve that is difficult to distinguish in the displayed plot.
- Figure 9's confusion matrices lack a visible color scale and cell values.
- Tables provide point estimates without uncertainty.
- Dataset examples and duration plots do not establish annotation quality or representativeness.
- Figure 9/Table 5 concern a separate activity-recognition task, not the primary anomaly-detection result.

## 3. General evidence boundaries

1. **Direct observation vs author interpretation:** The case notes separate visible encodings from what the authors claim those encodings mean. Do not merge them.
2. **Visual example vs statistical evidence:** Selected frames, score traces, heatmaps, and toy cases explain mechanisms; they do not automatically support population-level claims.
3. **Full-text reader vs repository PDF:** The figures were inspected through the Undermind full-text reader, but no local PDF/image assets are stored in GitHub. Future reviewers can request fresh PDF links from the source workspace.
4. **PDF link availability vs inspection:** A connector returning an available PDF link is not itself figure inspection.
5. **Supplement scope:** Hasan's supplement is summarized by families; the other two supplied PDFs contained no supplement pages.
6. **Color and scale:** Heatmaps/flow maps without explicit numeric keys cannot support quantitative comparisons from color intensity alone.
7. **Cross-paper generalization:** The ten-paper core plus two supplementary contrasts is a bounded sample, not a systematic census. It supports practical, evidence-linked lessons, not universal claims about the whole VAD field.

## 4. Initial Batch 1 follow-up checks (historical; completed in later batches)

- Continue using the same record schema so case notes remain comparable.
- Verify that figure numbers and PDF page locators match the paper version identified in WP-002.
- Capture at least one weak/ambiguous visual choice per paper when present; do not write only praise.
- Separate main VAD evidence from auxiliary recognition, dataset, or system claims.
- Revisit any core paper if the full-text reader cannot resolve a figure's actual panel layout or body-text relationship.


## 5. Batch 2 additions (CORE-04 to CORE-06)

| Paper | Scope inspected | Specific limitations |
|---|---|---|
| CORE-04 Gong et al. (2019) | Main-paper Figures 1–7 and Tables 1–4 | Figure 3 shows one selected memory slot; Figure 6 is a single spatial error example; no supplementary section in supplied PDF; Table 2 contains a benchmark counterexample to broad superiority. |
| CORE-05 Georgescu et al. (2021) | Main-paper Figure 1, Tables 1–4, Figures 2–3; supplementary Figures 4–11 summarized by role | Figure 1's schematic temporal window differs from experimental window; Table 2 compiles results from other papers; Table 4 varies task count and backbone capacity together; supplementary score traces are selected examples. |
| CORE-06 Liu et al. (2021) | Main-paper Figures 1–7 and Tables 1–2; appendix Figure 8, Table 3, Figures 9–11 summarized by role | Figure 1 and Figures 5–7 are selected per-video examples; Table 1 combines literature results; component ablations are Ped2-only; Figure 7's distance explanation is not causally isolated. |

## 6. Updated general evidence boundaries

- **Mechanism diagrams may simplify implementation.** Verify temporal window size, memory addressing, loss paths, and score fusion against the body text and equations.
- **Ablation tables can confound factors.** Read the table structure and accompanying experimental setup before claiming a component caused an improvement.
- **Localization claims require suitable metrics.** AUC, score traces, and error maps are not interchangeable with region/track localization metrics.
- **Cross-paper benchmark tables may combine heterogeneous protocols.** Treat them as reported literature comparisons, not necessarily controlled head-to-head tests.
- **Supplementary figures are summarized by role where extensive.** Main-paper figures receive the detailed per-figure record; supplements may require a bounded second pass if a unique visual lesson appears.


## 7. Batch 3 additions (CORE-07 and CORE-08)

| Paper | Scope inspected | Specific limitations |
|---|---|---|
| CORE-07 Ramachandra & Jones (2020) | Main-paper Fig. 1, Tables 1–2, Figs. 2–8; supplementary Figs. 9–17 and Tables 3–5 summarized | Single fixed camera/scene; large frame count does not imply scene diversity; selected detection examples do not quantify error frequency; ROC legend AUC interval differs from visible axis extent; supplementary examples are not class-level performance evidence. |
| CORE-08 Liu et al. (2024) | Figs. 1–6 and Tables 1–4 | Fig. 3 caption/axis mismatch (percentage vs frame counts); dataset comparison mixes image/video datasets; only four real scenarios; Table 2 has scenario-level counterexamples; Table 3 changes multiple transfer factors; no explicit failure figure. |

## 8. Updated general evidence boundaries

- **Scene count, device count, scenario count, and frame count are different dimensions.** A large frame count does not establish broad physical-scene diversity.
- **Dataset taxonomy is not event geometry.** A class-count table does not show event duration, location, overlap, or annotation quality.
- **Metric arguments need operational examples.** A ROC plot alone may not show why a criterion misclassifies a detection; a paired counterexample can.
- **Industrial normality includes nuisance variation.** When a method claims robustness to lighting or camera jitter, show those normal variations explicitly and compare their scores with anomalies.
- **Caption/axis consistency is an acceptance criterion.** If a figure's caption describes a different quantity from its axes, record the mismatch as a substantive clarity defect.


## 9. Batch 4 additions (CORE-09 and CORE-10)

| Paper | Scope inspected | Specific limitations |
|---|---|---|
| CORE-09 Yu et al. (2025) | Figures 1–7 and Tables 1–2 | Frequency-motivation plots lack explicit axes/units/aggregation; Tables 1–2 report point estimates; several scenario-level exceptions; Figure 5 is qualitative without localization metrics; Figure 6 is one video; low-light perturbation protocol and uncertainty are not fully visible; no dedicated failure case. |
| CORE-10 Micorek et al. (2024) | Figures 1–4, Algorithm 1, Tables 1–4; supplement Tables S1–S6, Figures S1–S3 | Figure 2 is synthetic; Figure 3's early score decline vs GT boundary is interpreted but not independently validated; Figure 4 axis label says percent while ticks are decimals; benchmark comparisons partly reuse prior-paper results; localization metrics are more visible in supplement than main paper; no dedicated failure-case study. |

## 10. Final core-corpus inspection boundary

- All ten core papers have been examined through the PDF-backed Undermind full-text reader.
- Main-paper figures/tables and relevant body-text references were reviewed for each core paper.
- Supplementary material was summarized where present; extensive supplements were not always analyzed panel-by-panel at the same depth as main-paper figures.
- No source PDF or raw figure image files have been committed to GitHub. Reproducibility relies on paper DOI, workspace/cite key, printed figure/page locators, and the full-text reader's region locators.
- The reader's visual inspection is a tool-mediated inspection; it is not a separately archived manual screenshot record.
- The core corpus is intentionally diverse but not exhaustive of all VAD literature.
- The current corpus has only partial coverage of dedicated interpretability/explainability papers because the direct VAD interpretability candidate remains inaccessible.

## 11. Integrated quality-control checks

Before final synthesis, verify:
1. Every case note has the correct paper identity, DOI, corpus ID, and source cite key.
2. Figure numbers and PDF page references are consistent between case notes and FIGURE_INDEX.md.
3. Visual observations are not mixed with authors' interpretations.
4. Per-video examples are not presented as dataset-level evidence.
5. AUC, RBDC/TBDC, frame/pixel/track/region criteria are not conflated.
6. Synthetic conceptual plots are not treated as real-data validation.
7. Caption/axis/scale inconsistencies are recorded as scientific clarity defects.
8. Failure cases and counterexamples are included where available; absence of failure visualization is itself recorded.


## 12. Supplementary contrast inspection boundary (SEC-09 and SEC-10)

| Paper | Scope inspected | Specific limitations |
|---|---|---|
| SEC-09 Hu et al. (2025), *Noise-Resistant VAD* | Main-paper Figures 1–5 with captions and relevant method/experiment text | Fig. 1 compares different datasets/scenes, so raw sum-squared errors across columns are not directly comparable; Fig. 4 reports score-gap point values without uncertainty; Fig. 5 is one selected UCF-Crime video; Fig. 3 does not fully show the test-time update safeguard. |
| SEC-10 Li et al. (2025), *Phys-AD* | Main-paper Figures 1–6 and Tables 3–5 | Fig. 4 caption conflicts with persistent/intermittent panel labels; Fig. 3's interaction catalogue is small and dense; Figs. 2 and 6 are conceptual/workflow diagrams, not model-performance evidence; selected examples do not establish category representativeness. |

### Additional provenance and scope notes

- SEC-09 and SEC-10 were added from existing Consensus-thread candidate leads and inspected through the PDF-backed Undermind full-text reader.
- SEC-10 is video-based industrial physical-interaction anomaly detection. It is an adjacent contrast case, not a conventional surveillance-VAD core paper.
- No raw PDF or screenshot crop was committed for either case.
- The original ten-paper core set remains unchanged; the corpus version is 0.2 because two supplementary contrast cases were added.
