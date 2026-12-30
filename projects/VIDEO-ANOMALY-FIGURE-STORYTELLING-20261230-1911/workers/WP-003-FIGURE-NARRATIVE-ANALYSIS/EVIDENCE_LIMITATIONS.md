# Evidence Limitations — WP-003

**Status:** Updated after Batch 1 (CORE-01 to CORE-03).  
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
7. **Cross-paper generalization:** Three papers are not enough to define the whole VAD field's visual conventions. The current matrix is explicitly preliminary.

## 4. Required checks in the next batch

- Continue using the same record schema so case notes remain comparable.
- Verify that figure numbers and PDF page locators match the paper version identified in WP-002.
- Capture at least one weak/ambiguous visual choice per paper when present; do not write only praise.
- Separate main VAD evidence from auxiliary recognition, dataset, or system claims.
- Revisit any core paper if the full-text reader cannot resolve a figure's actual panel layout or body-text relationship.
