# Figure Design Principles for VAD Academic Papers

**WP:** WP-004  
**Status:** Draft v0.2  
**Evidence base:** Ten core VAD paper case notes (WP-003 CORE-01–CORE-10), plus supplementary contrast cases SEC-09/SEC-10  
**Use:** Apply these principles when planning, drawing, captioning, and reviewing figures. They are evidence-backed heuristics, not universal aesthetic laws.

## 1. Start from the scientific claim, not the drawing tool

**Do:** Write the claim and reader question before choosing a plot type or diagram style.

For every figure, state:
- one primary claim;
- the reader's question;
- the evidence that supports the claim;
- the inference the reader should make;
- what the figure cannot prove.

**Evidence:** Hasan Fig. 1 turns a score into a concrete event; Liu18 Fig. 1 makes prediction error visible; Street Scene Figs. 7–8 show why evaluation criteria differ.

**Anti-pattern:** Start with a visually attractive diagram and retrofit a scientific purpose afterward.

## 2. Give each figure one primary argumentative job

A figure may have several panels, but they should cooperate to answer one main question.

**Do:** Use panel sequences such as:
- input → prediction → ground truth;
- input → reconstruction → error map;
- dataset scene → anomaly taxonomy → distribution;
- method configuration → measured outcome.

**Evidence:** Liu18 Fig. 1; Gong Fig. 4; Street Scene Fig. 7; IPAD Fig. 2.

**Counterexample:** Georgescu Table 4 combines task count, model capacity, proxy-task metrics, and anomaly AUC. It is informative, but its density makes it harder to isolate one causal claim.

## 3. Draw information dependencies, not just module inventories

**Do:** Arrows should show what information enters a module, what it produces, and where that output is used.

Include:
- inputs and temporal window;
- intermediate representations;
- train-time vs test-time paths;
- shared and task-specific components;
- loss pathways;
- final anomaly-score computation or a clear equation reference.

**Evidence:** Liu21 Fig. 2 is strong because reconstructed flow conditions the CVAE predictor. Georgescu Fig. 1 shows a shared 3D CNN feeding four task heads. Gong Fig. 2 shows the memory read path.

**Anti-pattern:** A row of boxes with arrows that show sequence but not the actual data dependency.

**Boundary:** A conceptual overview is not a complete implementation diagram. If the figure is simplified, say so and provide architecture/algorithm detail separately.

## 4. Keep overview and implementation detail at different levels

**Do:** First orient the reader with a compact system overview; then use a separate figure, table, or algorithm for internal details.

**Evidence:** Liu18 Fig. 2 explains the prediction/flow/adversarial pipeline, while Fig. 3 details U-Net. Liu21 Fig. 2 is expanded by Appendix Figs. 8–9. MULDE Fig. 1 is complemented by Algorithm 1.

**Anti-pattern:** Put every layer, tensor size, loss, hyperparameter, and dataset path into one unreadable architecture diagram.

## 5. Make the task visible before explaining the model

**Do:** Show what counts as normal and abnormal in the actual visual domain.

Useful patterns:
- normal/anomalous paired frames;
- a temporal sequence with the anomalous interval marked;
- input, predicted output, and ground truth;
- representative camera/device view;
- normal nuisance variation alongside anomaly examples.

**Evidence:** Hasan Fig. 1; Liu18 Fig. 1; Sultani Fig. 2; IPAD Figs. 1–2.

**Boundary:** One selected example explains the task; it does not prove dataset representativeness.

## 6. Align temporal scores with frames and ground truth

**Do:** When the claim is temporal, use a shared x-axis for:
- frame index or time;
- anomaly score;
- ground-truth event intervals;
- sampled frames or thumbnails.

Label whether the axis is frame index, seconds, clip number, or concatenated-video index.

**Evidence:** Hasan Figs. 1, 7, 11; Sultani Figs. 5, 7, 8; Liu21 Figs. 1, 5, 7; MULDE Fig. 3.

**Anti-pattern:** Show a score curve without explaining what x-axis position means or where the ground-truth event occurs.

**Boundary:** A per-video trace is a qualitative example, not dataset-level event localization or AUC.

## 7. Use aligned image triplets for reconstruction/prediction claims

**Do:** For frame prediction or reconstruction, align:
1. input frame;
2. predicted/reconstructed frame;
3. ground truth or error map.

Keep crop, scale, and frame identity consistent. Add zoomed regions only when they reveal a specific difference.

**Evidence:** Liu18 Fig. 1; Liu21 Fig. 6; Gong Fig. 4.

**Anti-pattern:** Compare different frames or crop sizes without explaining the alignment; the apparent difference may come from framing rather than the model.

## 8. Treat heatmaps as measurements, not decoration

**Do:**
- include a numeric color bar and units/range;
- keep the color mapping consistent across figures;
- explain whether colors encode anomaly score, reconstruction error, probability, or attention;
- distinguish ground-truth boxes from model-generated localization;
- use the same scale across panels if comparisons depend on intensity.

**Evidence:** Hasan Figs. 8–9/12; Liu21 Fig. 6; INFP Fig. 5; MULDE Fig. 3.

**Counterexamples:** Hasan's color semantics change between figures and maps lack a numeric scale; Liu18 Fig. 7 lacks a visible flow-color key; Sultani Fig. 9's confusion matrices lack a scale.

**Boundary:** A heatmap is not a calibrated localization result unless its scale and localization metric are defined.

## 9. Make dataset evidence multi-dimensional

A dataset paper should distinguish:
- scene/camera/device diversity;
- number of videos/sequences;
- total frames and duration;
- anomaly-event count;
- anomaly-class taxonomy;
- class imbalance;
- train/test split;
- spatial and temporal annotation;
- normal variation and nuisance conditions.

**Evidence:** Sultani Table 1/Fig. 2/Table 2/Figs. 3–5; Street Scene Fig. 1/Tables 1–2; IPAD Figs. 2–3/Table 1.

**Anti-pattern:** Use a large frame count as a proxy for broad scene or device diversity.

**Boundary:** A class-count table does not show event duration, spatial location, overlap, or annotation reliability.

## 10. Visualize normal variation when the method claims invariance

**Do:** Show the nuisance condition the model should ignore (lighting, camera jitter, viewpoint, background, sensor variation) alongside true anomalies. If possible, show the resulting scores or outputs.

**Evidence:** IPAD Fig. 2 explicitly labels light change and camera jitter as normal; Fig. 6 compares score behavior. INFP Fig. 7 evaluates low-light disturbance across four real scenarios.

**Anti-pattern:** Claim robustness to lighting or camera motion but show only clean inputs and anomaly examples.

**Boundary:** A few nuisance examples do not prove robustness across all operating conditions.

## 11. Make the evaluation unit explicit

VAD can be evaluated at frame, event, region, pixel, or track level. The figure/table must make the unit visible.

**Do:**
- define what counts as a positive detection;
- specify temporal/spatial matching rules;
- separate frame AUC from event/region/track metrics;
- show counterexamples if the paper argues that an old metric is misleading.

**Evidence:** Street Scene Figs. 4–8; Georgescu Table 3; MULDE Supplement Table S5.

**Anti-pattern:** Report a single AUC while claiming event localization or spatial accuracy.

## 12. Pair plots with tables when both trend and exact values matter

**Do:** Use a plot to show curve shape/trade-off and a table to show exact values, dataset context, and protocol.

**Evidence:** Liu18 ROC/ablation plots plus Tables 1–3; Sultani Fig. 6 + Table 3; Street Scene Figs. 4–5 plus dataset tables.

**Anti-pattern:** Make readers estimate exact values from a small plot, or include a dense table without showing the shape of threshold-dependent behavior.

## 13. Preserve per-scenario results alongside averages

**Do:** If the dataset contains distinct scenes, devices, event types, or operating regimes, show the per-scenario variation as well as the mean.

**Evidence:** IPAD Table 2 reveals categories where the proposed method loses despite the best mean. INFP Table 1 shows several category-level exceptions. MULDE Tables 1–3 reveal dataset- and metric-dependent behavior.

**Anti-pattern:** Report only the mean and imply uniform superiority.

**Boundary:** A mean is a valid summary, but it must not conceal important exceptions that affect the scientific claim.

## 14. Design ablations to isolate one factor

**Do:**
- vary one component or design choice at a time where feasible;
- place configuration and outcome adjacent;
- report dataset/scenario scope;
- state when factors are confounded;
- distinguish validation metrics for proxy tasks from final anomaly metrics.

**Evidence:** Liu18 Fig. 5 and Table 3; Gong Table 4; Liu21 Table 2; IPAD Table 4; INFP Table 2; MULDE Tables 3–4.

**Counterexample:** Georgescu Table 4 varies task count and backbone capacity together, so the visual comparison is broad but not fully causal.

**Anti-pattern:** Call a multi-factor comparison a clean ablation without explaining the confounding.

## 15. Make robustness protocols inspectable

**Do:** Show the disturbance/condition range, how it is generated, the datasets/scenarios used, and the metric under each condition. Include uncertainty when available.

**Evidence:** INFP Fig. 7; IPAD Fig. 6; MULDE Tables 1–2 across feature regimes.

**Anti-pattern:** Use a qualitative low-light example to claim robust performance, or show robustness curves without specifying the perturbation protocol.

## 16. Include failures, normal cases, and counterexamples

**Do:** Include examples of:
- false positives;
- false negatives;
- normal nuisance variation;
- metric disagreement;
- scenarios where the method loses;
- score/annotation boundary mismatch.

**Evidence:** Sultani Fig. 7; Liu21 Fig. 7; Street Scene Figs. 7–8; IPAD Table 2; MULDE Fig. 3.

**Why:** A figure system that shows only successes makes the method's operating boundary invisible.

**Boundary:** A failure example does not establish failure frequency or root cause. Label causal explanations as hypotheses unless experimentally isolated.

## 17. Keep captions, axes, legends, and body text semantically consistent

Before finalizing a figure, check:
- caption describes the quantity actually plotted;
- axis labels and units are explicit;
- legend labels match the plotted series;
- colors mean the same thing across panels;
- scales are comparable when comparisons depend on them;
- body text does not claim a metric that the figure does not show.

**Evidence:** IPAD Fig. 3's caption says percentage while axes show frame counts; MULDE Fig. 4's axis says percentage while ticks are decimals. Hasan's heatmap color semantics vary. Sultani Fig. 6 has a difficult-to-distinguish ROC curve.

**This is a correctness criterion, not a cosmetic preference.**

## 18. Use supplementary material to extend, not repair, the main story

**Do:** Put secondary examples, exhaustive per-video traces, and implementation details in supplements after the main paper has already communicated its core argument.

**Evidence:** Hasan's extensive supplementary figure families; Georgescu's TP/FP/FN and per-video score plots; Liu21's detailed architecture and extra score examples; MULDE's feature-extractor and localization tables.

**Anti-pattern:** Put the only localization metric, critical ablation, or essential method detail in the supplement while making a central claim in the main text.

## 19. Use consistent visual grammar across the paper

**Do:** Reuse:
- stable color semantics;
- consistent time axes;
- consistent anomaly/normal labels;
- panel ordering;
- font/line/marker hierarchy;
- legend conventions.

**Evidence:** Many papers use score traces with ground-truth intervals; Hasan's color changes and the flow-map key omissions in Liu18 show why consistency matters.

**Boundary:** Consistency should not override semantic accuracy. If a new figure needs a different encoding, define it clearly.

## 20. Do not confuse visual polish with evidential strength

A figure can be visually polished but scientifically weak if:
- it shows one selected clip as if representative;
- it omits uncertainty or baseline context;
- it uses an uncalibrated heatmap;
- it hides the evaluation unit;
- it mixes incomparable results;
- it shows a synthetic example as if it validated real video;
- it does not expose failures or exceptions.

The paper's visual story is strong only when the reader can inspect the evidence and its limits.

## 21. Principle-to-case evidence map

| Principle cluster | Strong supporting cases | Counterexamples / boundary cases |
|---|---|---|
| Task framing | Hasan Fig. 1; Liu18 Fig. 1; IPAD Fig. 1 | Single examples are not dataset representativeness |
| Method dependency | Gong Fig. 2; Georgescu Fig. 1; Liu21 Fig. 2 | Simplified schematics can omit real implementation details |
| Temporal evidence | Hasan Figs. 1/7/11; Sultani Fig. 7; Liu21 Fig. 5 | Per-video traces are not dataset-level metrics |
| Dataset storytelling | Sultani Table 1/Figs. 2–5; Street Scene Tables 1–2; IPAD Fig. 2/Table 1 | Frame count is not scene diversity |
| Evaluation units | Street Scene Figs. 4–8; Georgescu Table 3; MULDE Table S5 | AUC alone does not prove localization |
| Ablation | Liu18 Fig. 5; Liu21 Table 2; IPAD Table 4 | Georgescu Table 4 has factor confounding |
| Robustness | IPAD Fig. 6; INFP Fig. 7 | No uncertainty/limited perturbation details |
| Failure/counterexamples | Sultani Fig. 7; Liu21 Fig. 7; Street Scene Figs. 7–8 | Many papers have no dedicated failure figures |
| Semantic consistency | IPAD Fig. 3; MULDE Fig. 4; Hasan Figs. 8–11; Phys-AD Fig. 4 | Axis/legend/caption mismatches alter scientific interpretation |
| Nuisance-driven problem framing | IPAD Fig. 2; Hu25 Fig. 1 | Show the normal nuisance condition and its effect on model outputs before claiming robustness |
| Physical interaction and temporal failure | Phys-AD Figs. 1 and 4 | For process video, show object → interaction → outcome and distinguish persistent from intermittent failure; keep this as an adjacent-domain lesson where task definitions differ |


## 22. Supplementary case evidence (corpus v0.2)

- **Hu et al. (2025), SEC-09:** Fig. 1 supports Principle 5 and Principle 10 by showing how normal background noise can produce large reconstruction errors; Fig. 2 supports Principle 3 by making the prediction-to-reconstruction dependency explicit; Fig. 3 supports the recommendation to expose intermediate memory weights. Boundary: the columns show different datasets/scenes, so raw error totals are not directly comparable across columns.
- **Li et al. (2025), SEC-10 / Phys-AD:** Fig. 1 supports task-first visual framing for physical-interaction video; Fig. 4 supports explicit temporal failure taxonomy. Boundary: this is video-based industrial physical-interaction anomaly detection, not a conventional surveillance-VAD benchmark. Fig. 4 also contains a caption/panel-label mismatch, reinforcing Principle 17.

The additional cases extend the evidence base; they do not justify a universal VAD figure template.
