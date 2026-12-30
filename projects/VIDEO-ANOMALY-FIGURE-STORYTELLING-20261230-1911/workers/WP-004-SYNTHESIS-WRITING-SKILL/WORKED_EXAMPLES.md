# Worked Examples — Planning Better VAD Figures and Visual Sequences

**WP:** WP-004  
**Status:** Draft v0.1  
**Purpose:** Demonstrate how to turn a scientific claim into a figure brief and a paper-level visual sequence. These are original design plans inspired by the lessons of the ten core cases and two supplementary contrast cases; they do not reproduce copyrighted figure assets.

## Example 1 — Future-frame prediction: make the prediction error inspectable

**Case inspiration:** Liu et al. (2018), Fig. 1, Fig. 7, Fig. 8; Liu et al. (2021), Figs. 5–6.

### Scientific claim

The model predicts the next frame from a normal temporal context; abnormal motion or appearance produces a larger prediction discrepancy.

### Reader question

What does the model see, what does it predict, and where/when does the prediction fail?

### Proposed composition

A four-column panel grid:

| Column | Content | Purpose |
|---|---|---|
| A | Input context: 3–5 consecutive frames | Establish temporal context |
| B | Predicted next frame | Show model output |
| C | Ground-truth next frame | Provide reference |
| D | Error map with numeric color bar | Show where the prediction differs |

Use two rows:
- **Normal event:** a representative normal motion segment.
- **Anomalous event:** a representative abnormal event with a clear temporal onset.

Below the grid, add a shared time axis with:
- anomaly score;
- ground-truth interval;
- vertical markers for the sampled frame triplets.

If the paper claims a motion-specific improvement, add a second aligned error map or flow panel rather than merely adding a new color to the same heatmap.

### Visual encoding

- Keep the same crop, resolution, and frame identity across columns.
- Use one fixed error-map scale across normal and anomalous rows.
- Distinguish model prediction from ground truth with explicit column labels, not color alone.
- Use a restrained annotation box to identify the event region; state whether the box is ground truth or a model output.

### Caption brief

State the frame indices, temporal context length, dataset/split, anomaly label, error-map definition, and whether the example is selected. Do not call the error map a localization result unless a localization metric is reported.

### What this design improves

Liu18 Fig. 1 is a strong input/prediction/ground-truth pattern, but selected examples do not establish generality. The proposed version makes the error map's scale explicit and links the sampled frames to the temporal score. It makes the evidence easier to inspect without implying more than a qualitative example can prove.

### Required evidence

- The exact input window and target frame.
- Ground-truth next frame.
- Model prediction.
- Defined pixel/feature error.
- Ground-truth anomaly interval and anomaly score.
- A documented selection rule for normal/anomalous examples.

---

## Example 2 — Benchmark paper: show why the evaluation unit matters

**Case inspiration:** Ramachandra & Jones (2020), Street Scene, Figs. 4–8; Sultani et al. (2018), Fig. 7.

### Scientific claim

Frame-level detection can count a spatially misplaced detection as correct; a region-/track-aware criterion may better reflect the intended anomaly-localization task.

### Reader question

How can the same detector output be scored differently by different evaluation criteria?

### Proposed composition

A two-part figure:

**Panel A — One event, four evaluation views**
- Original frame.
- Ground-truth anomaly region/track in blue.
- Model detections in red.
- A small table showing whether the event is counted as TP/FP/FN under frame, pixel, region, and track criteria.

**Panel B — Aggregate behavior**
- ROC curves for the old and proposed criteria, each with a clearly defined x-axis and matching rule.
- AUC values in a small adjacent table, with the exact integration interval stated.

Add a callout on the frame showing the concrete counterexample: a detection outside the ground-truth region that still causes the frame-level criterion to count the frame as positive.

### Visual encoding

- Blue = ground truth; red = model detection; never reuse these colors for a different semantic meaning elsewhere in the paper.
- Use a consistent spatial scale and line width for boxes/masks.
- In the event table, use explicit TP/FP/FN labels rather than colors alone.
- If a threshold such as 40% overlap is part of the metric, show it in the panel or caption.

### Caption brief

Define each evaluation unit, the matching/overlap rule, and the exact example's outcome under each metric. State that the frame is illustrative and that aggregate curves come from the full test set.

### What this design improves

Street Scene Figs. 4–8 make a strong argument by pairing ROC curves with concrete counterexamples. A combined panel could reduce the cognitive jump between a metric definition and its practical consequence, while preserving the aggregate result separately.

### Required evidence

- Ground-truth boxes/tracks and detector outputs.
- Exact matching rule and threshold.
- Frame-level, pixel-level, region-level, and track-level labels for the same example.
- Full test-set metric curves.
- A documented protocol for aggregating detections across frames.

---

## Example 3 — Industrial periodic VAD: connect physical cycle to model representation

**Case inspiration:** IPAD (2024), Figs. 1–6; INFP (2025), Figs. 1–3 and Fig. 7.

### Scientific claim

Industrial video contains periodic process structure; the method uses cycle position or frequency cues to distinguish normal operation from abnormal timing/trajectory.

### Reader question

What does one normal process cycle look like, how is the cycle represented, and what changes under an anomaly?

### Proposed composition

A three-stage sequence across two figures.

**Figure A — Process and cycle**
- Top row: 6–8 consecutive frames from one normal cycle.
- Middle row: same process under a specific anomaly.
- Bottom row: cycle-position timeline with normal and anomalous position estimates.
- A small scene/device inset identifies the camera view and relevant product/part.

**Figure B — Signal and model evidence**
- Left: frequency spectrum or high-frequency energy plot with explicit axes, units, window length, and object/background definition.
- Center: method data-flow diagram showing the actual representation used (e.g., cycle positions, frequency features, trajectory weights).
- Right: scenario-level AUC or robustness plot across multiple operating conditions.

### Visual encoding

- Use a consistent color for cycle phase across all panels.
- Mark predicted cycle position separately from ground truth.
- If the spectrum is a conceptual example, label it as schematic; if empirical, show aggregation and uncertainty.
- Keep normal nuisance changes (lighting/camera jitter) distinct from process anomalies.

### Caption brief

State whether frames are real or synthetic, how a cycle is defined, how phase/position is estimated, what the spectral axis measures, and whether the shown event is a selected example.

### What this design improves

IPAD Fig. 5 uses a simple sequence to explain cycle-position consistency, while INFP Fig. 2 motivates frequency features. Both are useful, but the frequency plots need explicit measurement details and the cycle-position example is schematic. The proposed pair connects physical process, temporal representation, and empirical evidence without pretending that a conceptual sequence is a measured result.

### Required evidence

- A real normal cycle and a real anomalous cycle.
- Ground-truth phase/cycle labels or a reproducible cycle definition.
- Actual signal/spectrum values and their computation.
- Scenario-level metrics and nuisance-condition protocol.
- A failure example if the method claims robustness or reliable periodicity.

---

## Example 4 — Hybrid method: show the dependency between branches

**Case inspiration:** Liu et al. (2021), Fig. 2, Tables 1–2, Figs. 6–7; Georgescu et al. (2021), Fig. 1.

### Scientific claim

A motion representation produced by one module conditions another module's prediction, so the method's benefit depends on the information flow between modules rather than simply having two branches.

### Reader question

What does the first module produce, where does that output go, and how does it change the second module's computation?

### Proposed composition

A single overview with four visually separated zones:

1. **Input zone:** historical frames and derived motion features.
2. **Module A:** motion reconstruction, with its output tensor explicitly labeled.
3. **Dependency arrow:** reconstructed motion enters the conditioning/prior path of Module B. Use a distinct arrow style and label to show that this is a real data dependency.
4. **Module B and output:** future-frame prediction, anomaly score, and score fusion.

Below the overview, use two smaller panels:
- **Ablation matrix:** motion input from original vs reconstructed features; predictor on/off; final metric.
- **Qualitative comparison:** same input sequence, predicted frame, error map, and score trace for the full model and a relevant ablation.

### Visual encoding

- Keep the motion representation's color and name consistent across the overview, ablation, and qualitative figure.
- Label train-time loss paths separately from test-time score paths.
- Do not draw a memory write controller if the memory is actually updated through gradient descent.
- If the final anomaly score fuses component errors, show the fusion operation or cite the equation directly in the figure.

### Caption brief

Explain what each branch receives and outputs, what the dependency arrow means, which path is used at test time, and how the component scores form the final anomaly score.

### What this design improves

Liu21 Fig. 2 is effective because reconstructed flow conditions the CVAE. Its body text still supplies score fusion and loss details. A revised overview should expose the final score path or make the equation reference explicit, while keeping detailed network internals separate.

### Required evidence

- Exact module inputs/outputs.
- Ablations that isolate the dependency.
- A comparison showing the intermediate representation's effect.
- Final score equation and normalization.
- A failure case that tests when the dependency is not helpful.

---

## Example 5 — Density-based VAD: separate mathematical intuition from real-data evidence

**Case inspiration:** Micorek et al. (2024), Figs. 1–4, Algorithm 1, Tables 1–4.

### Scientific claim

A multiscale log-density estimate can provide a more useful anomaly indication than the norm of a score gradient, and aggregation across noise scales can reduce dependence on one selected scale.

### Reader question

Why is log-density the chosen quantity, how is it trained, and does the multiscale design improve real VAD performance?

### Proposed composition

- **Panel A (conceptual):** synthetic mixture with normal/anomalous points and side-by-side negative log-density and gradient-norm maps. Label it “synthetic illustration.”
- **Panel B (algorithm):** short training algorithm with noise-scale sampling and gradient update.
- **Panel C (real-data evidence):** AUC vs noise scale and GMM aggregation on a real VAD dataset.
- **Panel D (benchmark):** object-centric and frame-centric results in separate tables.

### Visual encoding

- Use explicit color scales for density maps.
- Mark synthetic panels clearly.
- Use decimals or percentages consistently in AUC plots.
- Keep the same noise-scale units across panels.

### What this design improves

MULDE Fig. 2 gives a useful mathematical intuition and Algorithm 1 clarifies training. But a synthetic toy distribution cannot establish real-feature separability; the benchmark tables and scale ablation must be visually linked to the conceptual claim. Figure 4's percent/decimal ambiguity is a reminder to audit units.

---

## General rules demonstrated by the examples

1. A design brief should state the claim and evidence before panel layout.
2. A figure should not imply more than the experiment supports.
3. A conceptual schematic, qualitative example, and aggregate metric are different evidence types.
4. The strongest visual narrative often uses multiple complementary figures rather than one overloaded composite.
5. A counterexample or failure panel can be more informative than another selected success example.
6. Every axis, color, threshold, and evaluation unit must have a precise meaning.


---

## Example 6 — Noise-robust VAD: visualize the nuisance before the proposed mechanism

**Case inspiration:** Hu et al. (2025), *Noise-Resistant Video Anomaly Detection*, CVPR 2025, SEC-09 Figs. 1–3.

### Scientific claim

Background noise can create large reconstruction errors in normal regions, making anomaly scoring unreliable. A proposed method should reduce normal-background error while preserving useful error around anomalous regions.

### Reader question

What exactly goes wrong in a normal scene, and how do the proposed prediction and reconstruction stages address it?

### Proposed composition

A three-part figure sequence:

1. **Problem panel:** for one normal clip, align the same ground-truth frame with error maps from baseline methods and the proposed method. Highlight normal background regions where false error is produced.
2. **Mechanism panel:** show RGB-error generation, multiscale prediction, and the subsequent dynamic-memory reconstruction path. Draw the actual dependency between stages.
3. **Mechanism-detail inset:** show a small similarity/aggregation/update matrix example for memory selection, with a clear note that it is illustrative.

Follow this with a separate aggregate comparison table or plot, then a selected temporal score trace with ground-truth intervals.

### Visual encoding

- Use the same frame and crop across method comparisons.
- Keep error-map scales identical when the comparison depends on magnitude.
- Distinguish normal nuisance regions from anomalous regions using labels and more than color alone.
- Do not compare raw error totals across different datasets/scenes unless they are normalized and the normalization is defined.
- State whether a bar represents score gap, AUC, or another quantity.

### What this design improves

Hu25 Fig. 1 is a strong motivation because it shows the failure mode rather than beginning with a network diagram. Its cross-dataset columns also demonstrate a risk: raw sum-squared error totals from different scenes are not directly comparable. Fig. 2 then makes the two-stage dependency visible, while Fig. 3 shows intermediate memory weights.

### Required evidence

- Same-scene ground-truth frames and aligned baseline/proposed error maps.
- A defined error-map quantity and shared scale.
- Exact data dependency between prediction and reconstruction stages.
- Aggregate metrics with dataset/split and uncertainty where available.
- Temporal score traces labeled as selected examples when applicable.

---

## Example 7 — Physical-interaction video: show object, action, outcome, and failure duration

**Case inspiration:** Li et al. (2025), *Physics-Grounded Anomaly Detection (Phys-AD)*, CVPR 2025, SEC-10 Figs. 1 and 4. This is an adjacent video-based industrial anomaly-detection case, not conventional surveillance VAD.

### Scientific claim

For process videos in which anomaly status depends on physical interaction, the reader must understand the object, the applied action, and the resulting behavior. Some failures persist; others emerge only intermittently.

### Reader question

What physical response is expected from the object, and what changes under the abnormal condition?

### Proposed composition

A two-stage visual sequence:

1. **Object–interaction–outcome panel:** one row per object class; columns show the object, the applied interaction, and a short temporal strip of the resulting normal/abnormal behavior.
2. **Failure-duration panel:** align normal and abnormal temporal strips and label persistent versus intermittent failure. If a failure begins after initially normal operation, mark the onset explicitly.

A separate data-collection schematic may follow if camera, robot, lighting, or motor setup affects interpretation. Keep annotation/evaluation workflow diagrams separate from performance results.

### Visual encoding

- Keep object identity, interaction direction, and temporal order explicit.
- Use a common time axis or consistent frame spacing across normal and abnormal sequences.
- Distinguish persistent and intermittent labels with both text and visual duration cues.
- Ensure caption labels match panel labels exactly.
- Label conceptual reasoning diagrams as task framing, not as evidence that the evaluated model performs human-like physical reasoning.

### What this design improves

Phys-AD Fig. 1 makes object → interaction → failure immediately legible, and Fig. 4 shows why failure duration matters. However, Fig. 4's caption conflicts with its panel labels. A figure audit should catch this before publication.

### Required evidence

- A defined interaction protocol.
- Normal and abnormal video sequences with temporal context.
- A precise failure taxonomy and onset/duration annotations.
- Dataset/category context and quantitative results kept separate from conceptual examples.
- Caption and panel labels checked for semantic consistency.
