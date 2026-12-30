# CORE-09 — Yu et al. (2025): INFP — Industrial Video Anomaly Detection via Frequency Prioritization

**Corpus ID:** CORE-09  
**Full identity:** Qianzi Yu, Kai Zhu, Yang Cao, Yu Kang, “INFP: INdustrial Video Anomaly Detection via Frequency Prioritization,” IJCAI 2025.  
**DOI:** https://doi.org/10.24963/ijcai.2025/256  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Yu25`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Figures 1–7 and Tables 1–2 in the supplied nine-page main paper.  
**Inspection status:** PDF-backed visual inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper argues that industrial VAD has distinctive visual-temporal properties: sparse product regions, periodic motion, and lighting variation. It proposes frequency-prioritized fusion and trajectory filtering.

The visual sequence:

1. **Problem framing:** conventional vs industrial video, including low-light examples (Fig. 1).
2. **Frequency motivation:** compare high-frequency object/background energy and industrial/conventional magnitude spectra (Fig. 2).
3. **Model architecture:** feature extractor, frequency/spatiotemporal fusion, channel attention, trajectory filter, decoder (Fig. 3).
4. **Benchmark performance and ablation:** category-level AUC (Table 1), component configurations (Table 2), and one-category ROC (Fig. 4).
5. **Qualitative localization/scoring:** error heatmaps for anomaly types and a frame-level anomaly-score trace (Figs. 5–6).
6. **Robustness:** AUC under increasing low-light disturbance across four real scenarios (Fig. 7).

The most central graphics are Fig. 3, Tables 1–2, and Fig. 7. Figures 1–2 motivate the method; Figures 5–6 illustrate selected behavior rather than broad performance.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 | What makes industrial VAD different from conventional VAD? | Frame strips contrast conventional, industrial, and low-light examples; labels mark distribution sparsity, periodicity, and light sensitivity. | Clear problem framing. Illustrative, not measured evidence; no dataset statistics or prevalence. |
| Fig. 2 | 2 | Why use frequency-domain cues for object/background separation and periodicity? | Industrial/conventional frame strips, high-frequency energy plots (object blue/background red), and magnitude spectra. | Makes frequency intuition visible. Axes/units/aggregation details are missing, so it motivates rather than validates the cue. |
| Fig. 3 | 3 | How does INFP combine frequency, spatiotemporal, contextual, and trajectory information? | Left-to-right encoder–decoder with FFT/magnitude/phase branches, temporal-shift branch, feature fusion, channel attention, trajectory filter, and inverse transforms. | Main architecture figure. Dense; exact tensor flow and implementation details require equations/prose. |
| Table 1 | 5 | Does INFP outperform other methods across IPAD categories? | Seven methods by 16 scenarios S01–S12/R01–R04 plus average. INFP average 71.8 vs IPAD VAD 68.6. | Strong category-level comparison; shows nonuniform results, with several categories where IPAD VAD is higher. No uncertainty. |
| Table 2 | 5 | Do fusion and trajectory filter each contribute? | Baseline, +Fusion, +Filter, +Fusion&Filter across 16 categories and average. Means 61.3, 68.5, 67.2, 71.8. | Direct module ablation. Combined configuration is best on average, but no uncertainty or interaction analysis; reported improvements are AUC-point differences. |
| Fig. 4 | 5 | How do the ablations compare over thresholds on S01? | One ROC plot with baseline/Fusion/Filter/Ours and AUC values 0.6988/0.7538/0.7295/0.7721. | Useful threshold-level illustration for one category. Cannot establish the same relationship across all scenarios; Table 2 provides broader coverage. |
| Fig. 5 | 6 | Where do reconstruction errors appear for different anomaly types? | Five columns: normal, speed, color, shape, angle anomalies; each shows product image and 0–1 error heatmap. | Intuitive qualitative localization. Selected examples, no localization metric or threshold; not evidence of typical performance. |
| Fig. 6 | 6 | Do temporal score peaks correspond to abnormal events? | Anomaly score (0–1) vs frame index with example frames and thumbnails around peaks; one R04 test video. | Connects score trace to video content. Single video; no event matching, delay, or false-alarm statistics. |
| Fig. 7 | 7 | Does INFP remain robust under low-light disturbance? | Four AUC-vs-noise-level plots for R01–R04 comparing model and baseline. | Useful multi-scenario robustness view. Curves cross and vary by category; no perturbation-generation detail or uncertainty intervals. |

## 3. Paper-level narrative assessment

### What works

- **The problem framing is domain-specific:** Fig. 1 makes the sparse-product/periodicity/light-variation argument concrete.
- **The frequency motivation precedes the architecture:** Fig. 2 gives the conceptual reason for frequency processing before Fig. 3 shows the implementation.
- **The architecture is linked to two explicit modules:** frequency fusion and trajectory filtering are visible, then separately ablated in Table 2.
- **The benchmark table preserves scenario-level variation:** Table 1 shows where the method wins and loses instead of reporting only an average.
- **The robustness analysis spans four real scenarios:** Fig. 7 is more informative than a single low-light example.
- **Qualitative spatial and temporal views are separated:** Fig. 5 shows where error occurs; Fig. 6 shows when scores rise.

### What is weak or risky

- **Figure 2 is not quantitatively auditable:** missing axes/units and unclear aggregation weaken the frequency claim.
- **Figure 3 is dense:** many signal-processing blocks are present, but the exact data shapes and branch semantics require prose/equations.
- **Table 1's average can hide exceptions:** several categories favor IPAD VAD, so the overall lead is not uniform.
- **Table 2's improvements are AUC-point changes, not relative percentages:** wording must avoid confusing percentage-point and relative gains.
- **Figure 4 covers only S01:** a single ROC plot should not stand in for the 16-scenario table.
- **Figures 5–6 are selected examples:** no localization metric or population-level event analysis is shown.
- **No explicit failure-case figure:** the paper does not visually explain a failed detection or why some categories lag.
- **Figure 7's robustness claim is nuanced:** curves cross and differ by scenario; "robust" should not imply winning at every disturbance level.

## 4. Transferable lessons

1. **Use a problem-framing figure to connect domain properties to method choices.** Make the visual argument explicit: sparse product region → trajectory filtering; periodicity → frequency cues; lighting variation → robustness requirement.
2. **Place a conceptual signal plot before a complex architecture diagram.** Readers need to understand why frequency information matters before parsing FFT branches.
3. **Use category-level tables when a benchmark contains distinct operating scenarios.** A mean alone can hide where a method loses.
4. **Keep ablation configuration and outcome adjacent.** The four columns in Table 2 make module contributions visible.
5. **Separate one-category ROC examples from benchmark-wide comparisons.** State exactly which scenario a plot represents.
6. **Use heatmaps with explicit scales and anomaly categories.** Fig. 5's 0–1 bars help, but a localization metric is still needed.
7. **Show robustness over multiple operating conditions, and describe crossings honestly.**
8. **Include failure examples when a method claims robustness or localization.** The absence of a failure case leaves the reader unable to see the method's boundary.
9. **Make frequency plots reproducible:** axis, units, windowing, aggregation, and object/background definitions should be visible or stated clearly in the caption.

## 5. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=253,494,622,933] |
| Fig. 2 | 2 | [REGION: page=2, bbox=48,66,296,934] |
| Fig. 3 | 3 | [REGION: page=3, bbox=49,67,580,935] |
| Table 1 | 5 | [REGION: page=5, bbox=47,67,240,934] |
| Table 2 | 5 | [REGION: page=5, bbox=221,65,600,510] |
| Fig. 4 | 5 | [REGION: page=5, bbox=225,492,503,934] |
| Fig. 5 | 6 | [REGION: page=6, bbox=49,67,335,934] |
| Fig. 6 | 6 | [REGION: page=6, bbox=313,67,650,933] |
| Fig. 7 | 7 | [REGION: page=7, bbox=49,66,502,935] |

## 6. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the source PDF is not stored in the repository.
- The supplied PDF contains no supplement.
- Figures 1–2 are conceptual/motivating, not quantitative validation of the frequency properties.
- Figure 5 is qualitative and has no localization metric.
- Figure 6 is one test video.
- Table 1/2 and Figure 7 report point estimates without uncertainty.
- The paper does not present a dedicated failure case.

## 7. Case conclusion

INFP is a strong recent industrial VAD case because its visual narrative connects domain properties to signal-processing design: Figure 1 motivates the industrial setting, Figure 2 motivates frequency cues, Figure 3 shows the architecture, and Tables 1–2 test overall performance and component contributions. Figure 7 extends the story to low-light robustness. The key teaching points are to connect domain properties to model design, preserve scenario-level results, and avoid claiming uniform superiority when the table and curves show exceptions.
