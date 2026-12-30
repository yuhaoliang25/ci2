# Cross-Paper Matrix — Preliminary Batch 1 (CORE-01 to CORE-03)

**Status:** Preliminary comparison only; three of ten core papers inspected.  
**Purpose:** Compare visual communication patterns and identify transferable hypotheses. Do not generalize these findings to the entire VAD field until the remaining core papers are analyzed.

## 1. Paper-level narrative architecture

| Dimension | CORE-01 Hasan et al. (2016) | CORE-02 Liu et al. (2018) | CORE-03 Sultani et al. (2018) |
|---|---|---|---|
| Central research idea | Learn temporal regularity; irregularity lowers reconstruction-based regularity score | Predict future frames; abnormal events produce larger prediction errors | Learn segment anomaly scores from video-level labels using MIL |
| Opening visual | Fig. 1: score trace with embedded frames and event labels | Fig. 1: input / predicted / ground-truth triplets | Fig. 1: positive/negative bags, segments, C3D features, ranking loss |
| Method overview | Fig. 2: two feature routes and downstream analyses | Fig. 2: generator + appearance + flow + adversarial branches | Fig. 1: weakly supervised MIL pipeline |
| Architecture detail | Figs. 3–4 separate FC and convolutional autoencoders | Fig. 3 details U-Net | No separate layer-level architecture figure in the main paper |
| Dataset story | Spread across examples and multiple dataset-specific supplements | Fig. 4 shows four dataset examples | Table 1 + Fig. 2 + Table 2 + Figs. 3–5 provide extensive dataset story |
| Temporal evidence | Score-vs-frame plots, shaded intervals, event labels | Prediction residual logic, score/PSNR timelines | Segment scores, frame-index traces, anomaly fraction per video |
| Spatial evidence | Pixel/patch heatmaps and filter responses | Red-box crops and optical-flow maps | Frame thumbnails and confusion matrices; limited spatial localization |
| Quantitative evidence | Table 1 with event counts, false alarms, AUC/EER | Table 1 AUC across datasets; Tables 2–3 for components | ROC + AUC, false-alarm table |
| Qualitative evidence | Synthesized normal frames, score maps, filter responses | Input/prediction/truth, flow maps, toy examples | Selected success/normal/failure score traces |
| Failure / limitation visualization | Score dips that do not match dataset anomaly labels | Toy uncertainty cases; no broad failure panel in main figure sequence | Explicit failure cases in Fig. 7 (dark scene miss, false alarms) |
| Supplement use | Very extensive, many repeated dataset-specific visual families | No supplement in supplied PDF | No supplement in supplied PDF |
| Figure-sequence style | Broad capability showcase; repeated visual families | Compact method-to-ablation-to-qualitative story | Dataset/benchmark-heavy story followed by performance and failure cases |

## 2. Visual communication patterns observed so far

| Pattern | Evidence in batch 1 | Provisional lesson | Risk / boundary |
|---|---|---|---|
| Open with an interpretable example of the task | Hasan Fig. 1; Liu Fig. 1 | Translate abstract anomaly scores/prediction errors into visible events early | A small selected example is motivation, not proof |
| Use a method overview before architecture details | Hasan Fig. 2; Liu Fig. 2; Sultani Fig. 1 | Give readers the system's logic first, then explain network internals | Overloaded overview diagrams can hide training/evaluation distinctions |
| Separate data context from model evidence | Sultani Table 1/Fig. 2/Table 2/Figs. 3–5; Liu Fig. 4 | Dataset composition deserves its own evidence chain | Dataset sample grids do not prove representativeness or annotation quality |
| Put temporal scores on a frame/time axis | Hasan Figs. 1, 7, 11; Sultani Figs. 5, 7, 8 | Show anomaly timing and ground truth in the same coordinate system | Different frame scales and selected clips make comparisons hard |
| Align prediction and reference images | Liu Fig. 1; Liu Fig. 7 | Input/prediction/ground-truth or prediction/flow/ground-truth panels make errors inspectable | Zoom boxes and selected frames can exaggerate the apparent generality of the result |
| Combine configuration with outcome in ablations | Liu Fig. 5 | Show which components are active next to the corresponding metric | Multi-encoding plots can become dense and difficult to map |
| Include failures and normal cases | Sultani Fig. 7; Hasan Fig. 11 | Visual evidence is stronger when it exposes disagreement and failure modes | Qualitative cases remain selected, not representative |
| Use heatmaps to explain spatial evidence | Hasan Figs. 8–9, 12 | A visual score map can explain what a model considers irregular | Missing color scales and inconsistent colors undermine calibration |
| Pair plots with tables | Liu Table 1 + Fig. 1/5/6; Sultani Fig. 6 + Table 3 | Plot shows shape/trend; table gives exact values | Textual interpretation must not claim more than the plotted quantity |
| Keep separate tasks distinct | Sultani Fig. 9/Table 5 | Auxiliary recognition results need a clear section and task boundary | Readers may conflate them with primary VAD results |

## 3. Early cross-paper contrasts

### A. Three different ways to motivate anomaly detection

- **Hasan:** starts with a temporal score trace and embeds recognizable event thumbnails. The score is the primary visual object.
- **Liu:** starts with a three-column prediction comparison. The prediction error is the primary visual object.
- **Sultani:** starts with the learning formulation. The weak-supervision mechanism is the primary visual object.

These openings are not interchangeable. Each chooses the representation closest to its core scientific claim: score regularity, prediction error, or weakly supervised segment scoring.

### B. Method diagrams should expose different levels of abstraction

- Hasan's Fig. 2 gives a broad pipeline, while Figs. 3–4 provide separate architecture views.
- Liu's Fig. 2 shows multiple loss pathways, and Fig. 3 zooms into U-Net.
- Sultani's Fig. 1 combines dataset bag construction, feature extraction, scoring, and loss in one schematic because the MIL learning logic is the contribution.

A useful design decision is whether the paper's central novelty is a system architecture or a training/learning formulation. The overview should prioritize that novelty, not simply reproduce every module.

### C. Dataset visual narratives can be substantial scientific contributions

Sultani gives dataset scale, event categories, class counts, video duration, test-video lengths, and anomaly fraction. These answer distinct questions. The sequence is useful because the paper introduces a large benchmark, but the figures still do not establish annotation reliability or representativeness.

Liu and Hasan use smaller dataset-context figures, because their paper stories center more on model behavior than dataset construction.

### D. Qualitative examples should be interpreted with aggregate evidence

All three papers use selected examples:
- Hasan uses score traces, heatmaps, and synthesized regular frames.
- Liu uses input/prediction/truth, optical-flow maps, and toy cases.
- Sultani uses score traces with success, normal, and failure examples.

The examples help readers understand mechanisms, but broad claims still require metrics/tables and should be bounded by selection bias.

## 4. Provisional reusable principles

1. The opening figure should answer the reader's first conceptual question, not merely show the network.
2. The method overview should show the paper's central logic; detailed architecture should be a separate view if the overview becomes dense.
3. Dataset evidence should be decomposed by question: what data look like, how much there is, how labels are distributed, and how events occupy time.
4. Temporal plots should show ground-truth intervals and state what the x-axis represents; do not assume frame index is intuitive.
5. If a paper claims localization, show the actual spatial evidence and its scale, not only an aggregate score.
6. Ablation graphics should connect component configuration and outcome without forcing the reader to reconstruct the mapping.
7. Include selected failures and normal cases, but explicitly state they are illustrative.
8. Keep visual encodings consistent across figures, especially heatmap color semantics.
9. A table should provide exact values and protocol context that a plot cannot communicate.
10. Do not let an auxiliary task's figures appear to validate the main VAD claim.

## 5. What remains untested

- Whether recent methods use stronger figure narratives than the 2016–2021 papers.
- Whether industrial VAD papers use different visual grammar from surveillance VAD.
- Whether event-level evaluation and interpretability papers provide more informative explanation figures.
- Whether the current core corpus contains a genuinely exemplary figure system or mainly functional scientific figures.
- Whether the observed principles generalize beyond these three papers.

These questions remain open until the other seven core cases are inspected.
