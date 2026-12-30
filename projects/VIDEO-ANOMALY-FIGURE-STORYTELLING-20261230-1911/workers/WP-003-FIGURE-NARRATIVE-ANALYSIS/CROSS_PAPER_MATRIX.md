# Cross-Paper Matrix — Ten-Paper Core + Two Supplementary Contrast Cases

**Status:** Complete for all ten core cases and two supplementary contrast cases (SEC-09/SEC-10).  
**Corpus:** Version 0.2 (ten-paper core unchanged).  
**Purpose:** Compare visual communication patterns and identify transferable hypotheses. The matrix is a bounded sample, not a field-wide systematic census.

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


---

## 6. Batch 2 update — CORE-04 to CORE-06

### Added paper-level patterns

| Dimension | CORE-04 Gong et al. (2019) | CORE-05 Georgescu et al. (2021) | CORE-06 Liu et al. (2021) |
|---|---|---|---|
| Central mechanism | Memory constrains reconstruction to learned normal patterns | Four object-centric self-supervised proxy tasks share one 3D CNN | Flow reconstruction conditions future-frame prediction |
| Opening visual | Conceptual normal/abnormal reconstruction contrast (Fig. 1) | Full framework with four tasks and teacher/student components (Fig. 1) | Per-video score comparison motivating the hybrid (Fig. 1) |
| Main method diagram | Encoder → memory attention/shrinkage → decoder (Fig. 2) | Object crops → shared 3D CNN → four task heads (Fig. 1) | Flow reconstruction → flow-conditioned CVAE prediction (Fig. 2) |
| Architecture detail | Memory read path and multilevel memory variants | Backbone depth/width configurations | Detailed memory-AE and CVAE in appendix |
| Qualitative evidence | Memory prototypes, input/reconstruction, error maps | Score traces with object examples and GT intervals | Score traces, prediction error maps, flow maps |
| Quantitative evidence | Image/video AUC; KDDCUP metrics; memory-size and component ablations | Three-dataset AUC; localization metrics RBDC/TBDC; task ablation | Three-dataset AUC; flow/prediction ablation |
| Failure / limitation evidence | Table 2 shows Frame-Pred exceeds MemAE on video AUC | Table 3 shows proposed method does not lead on RBDC; supplement shows detector-related false negatives | Figure 7 shows distance-related weakness |
| Visual narrative style | Mechanism explanation plus reconstruction examples and tables | Multi-task architecture + benchmark/localization/ablation | Coupled pipeline + temporal/spatial examples + failure |

### New cross-paper observations

1. **A central mechanism should be drawn as an explicit data dependency.** Gong Fig. 2 shows memory read between encoder and decoder; Georgescu Fig. 1 shows multiple tasks sharing one backbone; Liu21 Fig. 2 shows reconstructed flow conditioning the CVAE. These diagrams are most useful when they show not only modules but also what information flows between them.
2. **Conceptual diagrams can oversimplify the actual mechanism.** Gong Fig. 1 assumes one memory item, while the actual method uses a weighted multi-slot read. Liu21 Fig. 2 shows the main flow but leaves score fusion and loss details to equations. Georgescu Fig. 1 shows a five-frame window while the experiments use seven frames. These discrepancies should be caught in a figure audit.
3. **Architecture variants and empirical ablations should be separate evidence types.** Gong Fig. 3 is a design comparison, while Table 4 tests component contributions. Georgescu Table 1 is a network-configuration diagram, while Table 4 reports task/architecture results. Liu21 Fig. 3 shows memory/skip design alternatives, while Table 2 tests combinations.
4. **Ablation tables can be comprehensive but confounded.** Georgescu Table 4 varies task count and backbone capacity together; Liu21 Table 2 more directly crosses flow-reconstruction and prediction variants but only on Ped2; Gong Table 4 isolates memory sparsity components but also uses one dataset. The table's apparent completeness is not the same as causal isolation.
5. **Localization claims need localization-sensitive evidence.** Georgescu Table 3 reports RBDC/TBDC alongside AUC and reveals a mixed result. Gong Fig. 6 is a qualitative error map but no localization metric. Liu21 Fig. 6 shows spatial error maps but no localization metric.
6. **Failure figures improve the credibility of the story.** Georgescu's supplement includes TP/FP/FN examples, and Liu21 Fig. 7 isolates a distance-related failure. Gong's benchmark table itself provides a quantitative counterexample to blanket superiority over Frame-Pred.

### Updated provisional reusable principles

- Draw the central information dependency, not merely a collection of blocks.
- Keep conceptual simplification and implementation details aligned; if a schematic is simplified, label it as such.
- Pair qualitative spatial evidence with a quantitative localization measure when localization is a core claim.
- Make ablation tables isolate one factor where possible; if factors are coupled, state the confounding.
- Include failure examples and benchmark counterexamples as part of the narrative, not as an afterthought.
- Distinguish an architecture diagram from evidence that the architecture works.

### What remains untested

The corpus still lacks CORE-07 to CORE-10. The dataset/benchmark story is currently represented mainly by Sultani and Georgescu; industrial VAD and recent density estimation remain uninspected. No final field-wide claim should be made until those cases are analyzed.


---

## 7. Batch 3 update — CORE-07 and CORE-08

### Added paper-level patterns

| Dimension | CORE-07 Street Scene (2020) | CORE-08 IPAD (2024) |
|---|---|---|
| Paper type | Dataset + evaluation protocol | Industrial VAD dataset + method |
| Opening visual | Single street-camera frame grounds the scene | Surveillance vs industrial examples motivate domain shift |
| Dataset story | Dataset comparison table, anomaly-class counts, patch and foreground-feature illustrations | Device grid, normal/abnormal examples, dataset comparison, scenario train/test bars |
| Method story | Baseline patch and foreground-mask features | Synthetic pretraining, real fine-tuning, periodic memory, reconstruction decoder |
| Evaluation story | Track/region ROC vs traditional frame/pixel ROC | Scenario-level AUC, transfer configurations, component ablation |
| Qualitative evidence | Correct detection, false positive, and metric-disagreement examples | Score traces for anomalies and normal appearance variations |
| Failure/counterexample | Frame-level criterion can count a spatially wrong detection as correct; shadow false positive | Caption/axis mismatch; scenario-level counterexamples; no explicit failure figure |
| Visual narrative emphasis | Why the benchmark's evaluation unit matters | Why industrial periodicity and synthetic-to-real adaptation matter |

### New cross-paper observations

1. **Dataset papers need a distinct visual argument, not only a dataset-size table.** Street Scene uses scene grounding, dataset comparison, anomaly taxonomy, and evaluation examples. IPAD adds device examples, normal-variation examples, and scenario distribution. These are different but complementary ways to make a benchmark concrete.
2. **A single frame can ground a scene but cannot establish diversity.** Street Scene's Fig. 1 makes the camera view legible, but the paper still uses one fixed camera/scene. IPAD's device grid better communicates equipment variety, but it still has only four real scenarios. Frame count must not be mistaken for scene diversity.
3. **Evaluation-protocol papers benefit from paired metric and counterexample visuals.** Street Scene's Figures 4–5 show different ROC criteria; Figures 7–8 demonstrate why they disagree. This is a strong pattern for papers arguing that a metric is misleading.
4. **Industrial VAD can make normal variation part of the task definition.** IPAD's Fig. 2 explicitly shows lighting change and camera jitter as normal. This visualizes what the method should ignore, rather than only showing anomalies.
5. **Dataset statistics need semantic and operational context.** Street Scene's class counts and IPAD's scenario distribution answer different questions. Neither alone describes event duration, spatial location, annotation quality, or physical diversity.
6. **Caption/axis mismatches are serious scientific-communication defects.** IPAD Fig. 3's caption says percentage while axes encode frame counts. The error is small in appearance but changes what the reader thinks is measured.
7. **Strong means can hide scenario weaknesses.** IPAD Table 2 reports the best mean AUC but not the best result in every scenario; the paper would benefit from a paired failure example for a weak scenario.
8. **A benchmark's evaluation unit must be made explicit.** Street Scene distinguishes track-, region-, frame-, and pixel-level outcomes. This is more informative than reporting a single AUC without showing what counts as a detection.

### Updated provisional reusable principles

- A benchmark paper should visually explain scene, data composition, annotation units, and evaluation logic as separate but connected questions.
- Show normal variation when the method is expected to ignore it; this makes invariance claims testable.
- Use paired ROC/metric plots and concrete counterexamples when arguing that an evaluation criterion is flawed.
- Make the chart's measured quantity identical in the caption, axis, and body text.
- Distinguish dataset scale from physical-scene, device, or event diversity.
- Include scenario-level results and failure examples alongside averages.

### What remains untested

The remaining core papers are INFP (CORE-09) and MULDE (CORE-10). These will test whether the current patterns hold for recent industrial frequency-prioritization and multiscale density-estimation methods. We still need to assess whether the core corpus contains exemplary visual storytelling or mainly functional scientific communication.


---

## 8. Batch 4 update — CORE-09 and CORE-10

### Added paper-level patterns

| Dimension | CORE-09 INFP (2025) | CORE-10 MULDE (2024) |
|---|---|---|
| Main method idea | Frequency prioritization and trajectory filtering for industrial periodic video | Multiscale log-density estimation using denoising score matching |
| Opening visual | Industrial vs conventional video characteristics | Training/testing and object-/frame-centric operating modes |
| Conceptual motivation | High-frequency energy and magnitude-spectrum plots | Toy Gaussian mixture comparing negative log-density with gradient norm |
| Method overview | Dense frequency/spatiotemporal encoder–decoder | Multiscale noise-conditioned density model + GMM aggregation |
| Implementation transparency | Equations and architecture; dense signal-processing diagram | Algorithm 1 makes training steps explicit |
| Quantitative evidence | Scenario-level AUC table and ablation table | Separate object-centric/frame-centric benchmark tables and regularization/architecture ablations |
| Qualitative evidence | Product error heatmaps and score timeline | One video score timeline, plus supplementary multi-video traces |
| Robustness / failure | Low-light curves across four scenarios; no explicit failure case | No dedicated failure-case study; text discusses feature separability/noise-scale limitations |
| Visual risk | Frequency plots lack axes/units; average hides scenario exceptions | Synthetic conceptual plot may overgeneralize; one figure mixes percent label with decimal ticks |

### New cross-paper observations

1. **The best conceptual figures explain why a design choice is needed, not just what the model contains.** INFP Fig. 2 motivates frequency cues; MULDE Fig. 2 motivates log-density over gradient norm. Both are valuable, but both need explicit limits: axes/units for empirical plots and clear labeling of synthetic toy examples.
2. **Architecture diagrams are not enough to explain signal-processing methods.** INFP Fig. 3 is dense and requires equations to reconstruct tensor flow. MULDE Algorithm 1 complements its architecture by showing the actual training sequence.
3. **A method can have strong average performance and still lose in meaningful strata.** INFP Table 1 shows category-level exceptions; MULDE Tables 1–3 show metric/dataset-dependent outcomes. Good tables preserve these exceptions rather than hiding them in a mean.
4. **Qualitative localization should be paired with quantitative localization metrics.** INFP Fig. 5 shows error heatmaps but no localization metric. MULDE's supplementary Table S5 provides RBDC/TBDC, but these metrics are not prominent in the main-paper narrative.
5. **Robustness figures need condition-generation details and uncertainty.** INFP Fig. 7 compares low-light disturbance levels, but the perturbation protocol is not fully visible in the figure and no confidence intervals are shown.
6. **A failure-case figure is still rare in this core sample.** INFP does not show explicit failures; MULDE does not conduct a dedicated visual failure study. This is an important gap in the field's visual communication, not just a paper-specific omission.
7. **Unit/axis consistency is a recurring quality-control issue.** IPAD Fig. 3 and MULDE Fig. 4 both have mismatches between the quantity named and the scale/values shown. These are concrete, teachable scientific-figure errors.

### Updated provisional reusable principles

- Conceptual plots should state whether they are synthetic, illustrative, or measured from real data.
- Empirical plots must define axes, units, aggregation, and perturbation protocol.
- A method diagram should be paired with algorithmic or mathematical detail when signal processing is central.
- Tables should preserve per-dataset/per-scenario exceptions alongside aggregate results.
- If localization is claimed, include a localization metric in the main narrative rather than leaving it only in supplementary material.
- Robustness and interpretability claims should be accompanied by failure cases or counterexamples.
- Treat caption/axis/scale consistency as a correctness criterion, not cosmetic polish.

## 9. Full core-corpus coverage check

| Coverage dimension | Core cases providing evidence | Status |
|---|---|---|
| Foundational temporal regularity / prediction | CORE-01, CORE-02 | Covered |
| Weakly supervised VAD and large-scale surveillance data | CORE-03 | Covered |
| Memory-augmented reconstruction | CORE-04 | Covered |
| Self-supervised / multi-task VAD | CORE-05 | Covered |
| Hybrid motion/appearance-temporal modeling | CORE-06 | Covered |
| Dataset and evaluation-protocol design | CORE-03, CORE-07 | Covered |
| Industrial periodic video and process VAD | CORE-08, CORE-09 | Covered |
| Probabilistic density estimation | CORE-10 | Covered |
| Temporal score plots and event alignment | CORE-01–03, CORE-05–10 | Strong coverage |
| Spatial heatmaps / localization | CORE-01, CORE-02, CORE-04, CORE-06, CORE-09 | Covered, but often qualitative |
| Quantitative localization metrics | CORE-05, CORE-10 supplement, CORE-07 protocol | Partially covered |
| Robustness / nuisance variation | CORE-08, CORE-09 | Covered in two industrial papers |
| Explicit failure visualization | CORE-03, CORE-06, CORE-07 | Present but uncommon |
| Interpretability / human-readable explanations | CORE-04, CORE-10 conceptual density, deferred Doshi & Yılmaz | Partial; dedicated interpretable VAD paper remains access-limited |
| Paper-level figure sequence and narrative | All ten core cases | Covered |

### Cross-corpus finding

The ten-paper corpus contains several useful visual communication patterns, but it does **not** support the claim that VAD papers generally have exemplary figures. Most papers use functional, conventional scientific graphics: architecture diagrams, AUC tables, score traces, and selected qualitative examples. Stronger storytelling appears when the figures are sequenced to answer distinct reader questions and when the paper exposes the limits of its own metrics or model.

The most distinctive cases are:
- **Street Scene:** evaluation-protocol argument through paired metrics and counterexamples.
- **Sultani et al.:** dataset storytelling through scale, taxonomy, temporal distribution, and failure examples.
- **IPAD:** industrial-domain motivation and normal-variation framing.
- **Liu et al. (2021):** explicit information dependency between flow reconstruction and future-frame prediction.
- **INFP / MULDE:** conceptual mathematical motivation, with concrete axis/scale and synthetic-vs-empirical pitfalls.

The corpus is sufficient for a first synthesis, but the interpretability/visual-explanation stratum remains thinner than desired because the direct VAD interpretability paper is inaccessible in the current Undermind library.


---

## 10. Supplementary contrast update — SEC-09 and SEC-10

### Added paper-level patterns

| Dimension | SEC-09 Hu et al. (2025), direct VAD | SEC-10 Li et al. (2025), Phys-AD (adjacent video-based industrial AD) |
|---|---|---|
| Paper/task boundary | Noise-resistant video anomaly detection using prediction plus reconstruction and dynamic memory | Physics-grounded industrial video anomaly detection; object–interaction–outcome reasoning |
| Opening visual | Fig. 1 compares ground-truth frames and reconstruction-error maps across normal/abnormal examples | Fig. 1 sequences object → interaction → dynamic failure |
| Method explanation | Fig. 2 links RGB-error-guided prediction to DMM-augmented reconstruction; Fig. 3 exposes memory weights | Fig. 2 gives a conceptual Perceive → Interact → Reason sequence; Fig. 6 shows annotation/evaluation workflow |
| Temporal / qualitative evidence | Fig. 5 aligns a selected burglary video with score traces and ground-truth intervals | Fig. 4 distinguishes persistent and intermittent failure modes |
| Dataset / acquisition story | Uses existing VAD benchmarks; figures emphasize noise/error behavior | Fig. 5 exposes robot-arm/motor collection setups; Tables 3–5 supply dataset and evaluation statistics |
| Quantitative evidence | Fig. 4 shows score-gap values; tables carry benchmark results | Tables 4–5 carry video-level AUROC and PAEval results; diagrams do not prove performance |
| Visual strengths | Problem-specific error maps; explicit two-stage data flow; inspectable memory mechanism | Strong object–interaction–failure framing; explicit temporal failure taxonomy; acquisition and annotation pipelines visible |
| Visual risks | Heterogeneous scenes make raw error totals incomparable across columns; no uncertainty; selected video | Fig. 4 caption conflicts with panel labels; small interaction catalogue; conceptual reasoning diagram may be mistaken for implemented capability |

### New cross-case observations

1. **A nuisance condition can be the opening visual argument.** Hu25 Fig. 1 does not begin with an architecture; it shows how background error can obscure the anomaly signal. This is a useful complement to IPAD's normal-variation framing.
2. **Mechanism-level matrices can make memory updates more inspectable.** Hu25 Fig. 3 shows similarity, aggregation, and update weights, extending the general lesson from memory architecture diagrams that hide intermediate operations.
3. **Object–interaction–outcome is a powerful task-framing sequence for process video.** Phys-AD Fig. 1 gives a concrete reader journey from a static object to an interaction and its abnormal physical consequence. This is useful for industrial/process VAD, but must remain a labeled adjacent task context.
4. **Persistent versus intermittent failure deserves explicit temporal visualization.** Phys-AD Fig. 4 demonstrates that failure duration/type can be a core task distinction, not a detail left to prose.
5. **Caption consistency remains a correctness issue across domains.** Phys-AD Fig. 4's caption/panel mismatch shows that a clear visual taxonomy can still be undermined by text that contradicts it.
6. **Acquisition and evaluation workflows are not outcome evidence.** Phys-AD Fig. 5 and Fig. 6 explain how videos and annotations/evaluations are produced; Tables 4–5 are needed for actual performance.

### Updated bounded corpus finding

The two secondary cases strengthen the sample's recent-method and industrial physical-interaction coverage. They do not justify claiming that VAD papers generally have exemplary figures. The stronger visual examples remain role-specific: Street Scene for evaluation counterexamples; Sultani for dataset storytelling; IPAD and Phys-AD for domain/task framing; Liu21 and Hu25 for explicit method dependencies; and INFP/MULDE for conceptual signal/statistical explanation with unit/scale pitfalls.

The direct VAD core remains ten papers. Phys-AD is a video-based industrial anomaly-detection contrast, not a conventional surveillance-VAD core case.
