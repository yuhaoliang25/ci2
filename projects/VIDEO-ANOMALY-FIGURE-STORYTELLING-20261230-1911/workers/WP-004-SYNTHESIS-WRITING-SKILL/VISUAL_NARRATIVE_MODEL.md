# Visual Narrative Model for Video Anomaly Detection Papers

**WP:** WP-004  
**Status:** Draft v0.2, grounded in ten core cases plus two supplementary contrasts  
**Evidence base:** WP-003 case notes CORE-01–CORE-10 and SEC-09/SEC-10, cross-paper matrix, figure index, evidence limitations  
**Purpose:** Provide a model for planning the visual argument of a VAD paper. This is not a fixed figure template; the order and number of figures must follow the paper's contribution and evidence.

## 1. Core idea: a paper's figures form an argument

A scientific figure is not decoration and is not merely a compressed version of nearby prose. It should make a specific inference easier for the reader to inspect.

A useful planning unit is:

> **Claim → Reader question → Evidence → Visual encoding → Inference → Boundary**

For every proposed figure, the author should be able to state:
- **Claim:** What scientific claim does this figure support?
- **Reader question:** What is the reader trying to understand at this point?
- **Evidence:** What data, comparison, annotation, or mechanism is shown?
- **Visual encoding:** Why are these particular panels, axes, colors, shapes, and annotations suitable?
- **Inference:** What should the reader be able to conclude without guessing?
- **Boundary:** What does this figure not establish?

The last element is essential. The ten-paper core sample repeatedly shows that a useful-looking plot can still be over-interpreted: a selected score trace is not dataset-wide evidence; an error heatmap is not a localization metric; a mean AUC does not imply every scenario improves.

## 2. The reader's journey

A VAD paper often needs to guide the reader through six broad questions. They are a reasoning sequence, not a mandatory one-figure-per-step rule.

| Reader question | Scientific job | Possible visual evidence | Case anchors |
|---|---|---|---|
| 1. What is the anomaly problem here? | Make the task, scene, event, and normal/anomalous distinction concrete | Input frames, temporal event strip, normal/anomaly contrast, camera/device view | Hasan Fig. 1; Liu18 Fig. 1; Sultani Fig. 2; IPAD Figs. 1–2 |
| 2. Why is the existing framing insufficient? | Expose the missing capability, metric defect, or domain-specific property | Side-by-side old/new criteria, counterexample, frequency/periodicity plot, failure of a prior method | Street Scene Figs. 4–8; INFP Figs. 1–2; MULDE Fig. 2 |
| 3. What is the proposed idea? | Explain the mechanism at the right abstraction level | Conceptual diagram, input-output transformation, data dependency, shared backbone/branches | Gong Figs. 1–2; Georgescu Fig. 1; Liu21 Fig. 2; IPAD Fig. 4 |
| 4. How is the method realized? | Make the mechanism technically inspectable | Architecture detail, algorithm, equations, feature/temporal dimensions, loss path | Liu18 Fig. 3; Gong Fig. 2; Liu21 Appendix Figs. 8–9; MULDE Algorithm 1 |
| 5. Does the claim hold? | Establish performance, mechanism contribution, and generalization | Dataset tables, ROC/AUC, ablation, localization metrics, qualitative examples, robustness curves | Sultani Fig. 6/Table 3; Georgescu Tables 2–4; INFP Tables 1–2/Fig. 7; MULDE Tables 1–4 |
| 6. Where does it fail or stop applying? | Bound the claim and preserve scientific credibility | False positives/negatives, scenario exceptions, metric disagreement, nuisance variation, limitations | Sultani Fig. 7; Liu21 Fig. 7; Street Scene Figs. 7–8; IPAD Table 2; INFP Table 1 |

A paper may open with a dataset rather than a method, or with a counterexample rather than a conventional motivation figure. The governing question is: **what must the reader understand first for the central contribution to make sense?**

## 3. Claim graph before figure order

Do not plan figures only by copying the order of paper sections. First map the logical dependencies among claims.

A common VAD claim graph looks like:

1. **Task claim:** the target abnormal behavior is meaningful and distinguishable from normal variation.
2. **Gap claim:** existing approaches or evaluation rules fail to capture a relevant property.
3. **Mechanism claim:** the proposed representation/model/criterion addresses that gap.
4. **Mechanism evidence:** intermediate outputs behave as expected.
5. **Performance claim:** the method improves the target metric under a stated protocol.
6. **Robustness claim:** the method remains useful across scenes, scenarios, nuisance conditions, or data regimes.
7. **Boundary claim:** failures, trade-offs, and remaining limitations are known.

A figure should be placed only after its prerequisites are established. For example:
- A detailed architecture diagram is hard to understand before the reader knows the problem it solves.
- A localization heatmap needs the reader to know what the score means and how ground truth is defined.
- A metric counterexample is meaningful only after the evaluation unit and matching rule have been defined.
- A transfer table needs the data split and fine-tuning setup explained before the score differences can be interpreted.

## 4. Figure roles and their evidence contracts

These roles recur in the ten-paper core sample. One figure may combine roles, but each panel should have a clear purpose.

### 4.1 Problem / task figure

**Purpose:** Define the visual world and the target distinction.

Good choices:
- show a representative input and identify the relevant region/event;
- align normal and anomalous examples;
- show the temporal interval, not only a single frame, when the anomaly is temporal;
- include normal nuisance variation when the method is expected to ignore it.

Evidence contract:
- label examples as illustrative;
- do not imply that one scene represents the whole dataset;
- state whether the displayed event is a frame, clip, track, or full video.

Case anchors: Hasan Fig. 1, Liu18 Fig. 1, Sultani Fig. 2, IPAD Figs. 1–2.

### 4.2 Gap / motivation figure

**Purpose:** Make a limitation in existing methods, metrics, or assumptions visible.

Good choices:
- side-by-side old/new outputs;
- one counterexample where a metric gives the wrong result;
- a measured plot showing a property that the proposed method exploits;
- an explicit contrast between conventional and target-domain data.

Evidence contract:
- distinguish conceptual illustrations from measured evidence;
- specify data source, axes, units, and aggregation for empirical plots;
- do not let a carefully chosen example stand in for a systematic comparison.

Case anchors: Street Scene Figs. 4–8, INFP Figs. 1–2, MULDE Fig. 2.

### 4.3 Method overview figure

**Purpose:** Explain the central mechanism at system level.

Good choices:
- show the input, key transformations, intermediate representations, and output;
- draw data dependencies explicitly;
- separate training and testing paths;
- identify shared modules and task-specific heads;
- show how intermediate outputs contribute to the final anomaly score.

Evidence contract:
- arrows must represent actual data flow, not conceptual association;
- distinguish train-time losses from test-time inference;
- show or point clearly to score fusion/calibration;
- match the temporal window and tensor semantics used in experiments.

Case anchors: Gong Fig. 2, Georgescu Fig. 1, Liu21 Fig. 2, IPAD Fig. 4, INFP Fig. 3, MULDE Fig. 1.

### 4.4 Architecture detail / algorithm figure

**Purpose:** Allow a technically literate reader to reconstruct the implementation logic.

Good choices:
- split a dense overview into module-level details;
- use a table for dimensions or configuration alternatives;
- use an algorithm block for sequential training/inference steps;
- make feature dimensions, temporal window, and operation semantics legible.

Evidence contract:
- do not omit a critical branch or imply an operation not present in the method;
- conceptual simplifications must be labeled;
- a diagram does not replace equations for losses, normalization, or score fusion.

Case anchors: Liu18 Fig. 3, Gong Fig. 2, Liu21 Appendix Figs. 8–9, MULDE Algorithm 1.

### 4.5 Dataset / benchmark figure

**Purpose:** Establish what is being measured and whether the benchmark supports the paper's claims.

Good choices:
- representative scene/device frames;
- dataset comparison table;
- anomaly taxonomy and counts;
- train/test distribution by scenario;
- video length, anomaly duration, or event density;
- annotation examples showing temporal and spatial labels.

Evidence contract:
- distinguish frame count from number of scenes, cameras, devices, and physical conditions;
- distinguish class count from event count and duration;
- do not imply annotation quality from dataset size;
- state if examples are selected.

Case anchors: Sultani Table 1/Fig. 2/Table 2/Figs. 3–5; Street Scene Fig. 1/Tables 1–2; IPAD Fig. 2/Table 1/Fig. 3.

### 4.6 Quantitative evaluation figure/table

**Purpose:** Support a performance claim with a reproducible comparison.

Good choices:
- ROC/PR curves when threshold trade-offs matter;
- tables when exact values across datasets/scenarios matter;
- per-scenario plots when aggregate averages hide variation;
- separate frame-level, event-level, region-level, and track-level metrics.

Evidence contract:
- state dataset split, metric definition, threshold policy, and evaluation unit;
- report uncertainty or repeated-run variation when available;
- distinguish reproduced prior results from controlled re-runs;
- never infer an unplotted metric from a proxy.

Case anchors: Liu18 Table 1/Fig. 5, Sultani Fig. 6/Table 3, Georgescu Tables 2–3, IPAD Table 2, INFP Table 1, MULDE Tables 1–2.

### 4.7 Qualitative localization / score figure

**Purpose:** Show what the model detects, when it detects it, and where evidence appears.

Good choices:
- score trace aligned to frame thumbnails and ground-truth intervals;
- input/prediction/ground-truth triplet;
- input/error map/annotation comparison;
- object/region/track localization overlay;
- examples of both correct detections and false positives/negatives.

Evidence contract:
- label selected examples as examples;
- keep temporal axes and ground truth visible;
- provide color scales for heatmaps;
- do not call an error map a localization result unless localization is evaluated;
- distinguish per-video AUC from dataset AUC.

Case anchors: Hasan Figs. 7–9/11, Liu18 Figs. 1/7/8, Gong Figs. 5–6, Liu21 Figs. 5–7, INFP Figs. 5–6, MULDE Fig. 3.

### 4.8 Ablation / robustness figure

**Purpose:** Show why components or design choices matter.

Good choices:
- component configuration next to its metric;
- one-factor-at-a-time ablation;
- sensitivity curve with a clearly stated range;
- robustness curves across multiple scenarios and perturbation levels.

Evidence contract:
- do not change multiple factors without stating the confounding;
- show per-dataset/scenario variation;
- report uncertainty;
- distinguish AUC-point changes from relative percentage improvements.

Case anchors: Liu18 Fig. 5/Tables 2–3, Gong Table 4/Fig. 7, Georgescu Table 4, Liu21 Table 2, IPAD Tables 3–4, INFP Table 2/Fig. 7, MULDE Tables 3–4/Fig. 4.

### 4.9 Failure / limitation figure

**Purpose:** Bound the contribution and make failure mechanisms inspectable.

Good choices:
- false positive, false negative, and normal cases;
- metric disagreement example;
- scenario where the method underperforms;
- boundary mismatch between score and annotation;
- nuisance condition where the model breaks.

Evidence contract:
- do not select a failure only to dramatize the paper;
- explain whether the cause is observed, hypothesized, or experimentally isolated;
- preserve the same scale and visual encoding as success cases.

Case anchors: Sultani Fig. 7, Liu21 Fig. 7, Street Scene Figs. 7–8, IPAD Table 2, MULDE Fig. 3.

## 5. Common narrative patterns by contribution type

### Method paper

Typical sequence:
1. task and failure of prior assumption;
2. conceptual mechanism;
3. system overview;
4. architecture/algorithm detail;
5. benchmark comparison;
6. component ablation;
7. qualitative behavior;
8. robustness and limitations.

Do not force every paper into this exact order. If the novelty is an objective or representation, show that idea before a full network schematic.

### Dataset / benchmark paper

Typical sequence:
1. representative scene and camera/device context;
2. dataset scale and collection setup;
3. anomaly taxonomy and annotation rules;
4. train/test/scenario distribution;
5. baseline methods;
6. evaluation criteria and metric definitions;
7. metric counterexamples;
8. baseline performance and failure examples.

Street Scene is the clearest case for showing why a benchmark needs more than a dataset-size table.

### Industrial VAD paper

Typical sequence:
1. show the process and physical cycle;
2. explain normal operation and nuisance variation;
3. show anomaly types and where they occur;
4. explain temporal/periodic assumptions;
5. visualize the method's use of those properties;
6. report scenario-level performance and robustness;
7. show failures in weak scenarios.

IPAD and INFP illustrate the value of showing normal variation; both also show how axis/caption and scenario-level evidence can be improved.

### Evaluation / metric paper

Typical sequence:
1. define what is being counted;
2. show a counterexample where an existing metric misleads;
3. define the new matching/aggregation rule;
4. compare metric behavior on examples;
5. report benchmark-level results;
6. discuss trade-offs and boundary cases.

Street Scene demonstrates this structure particularly well.

## 6. Figure sequence as a dependency graph

A paper's figure sequence should have a readable progression. The dependency graph may look like:

```
Task / scene
    ↓
Problem gap or counterexample
    ↓
Core concept
    ↓
Method overview
    ↓
Implementation detail
    ↓
Dataset / evaluation protocol
    ↓
Aggregate performance
    ↓
Mechanism evidence / ablation
    ↓
Qualitative behavior and failure
    ↓
Limitations and implications
```

This is a conceptual map, not a strict ordering rule. Dataset papers may need dataset design before method; metric papers may place the counterexample before the method; method papers may introduce a conceptual diagram before implementation.

A useful audit question is: **if a figure is removed, what inference becomes harder or impossible?** If the answer is “none,” the figure may be redundant, misplaced, or merely decorative.

## 7. Evidence hierarchy: what different graphics can and cannot prove

| Evidence type | Can support | Cannot establish by itself |
|---|---|---|
| Conceptual schematic | Intended mechanism, data flow, task distinction | Correct implementation, performance, generalization |
| Synthetic toy example | Mathematical intuition, edge-case behavior under controlled assumptions | Real-data validity |
| Selected qualitative frame/clip | Plausibility, visual behavior, a specific success/failure | Population-level accuracy or robustness |
| Score trace | Temporal alignment in a displayed clip | Dataset-wide event localization |
| Error heatmap | Spatial distribution of a displayed error | Calibrated localization without scale/metric |
| ROC/PR curve | Threshold trade-off under a stated protocol | Exact values outside the plotted range or uncertainty |
| AUC table | Aggregate ranking under stated evaluation | Uniform superiority across scenarios |
| Ablation table | Contribution of tested configurations | Causal attribution if multiple factors change together |
| Dataset statistics | Scale and label distribution | Scene diversity, annotation quality, realism |
| Failure example | A concrete limitation | Frequency or root cause unless systematically studied |

## 8. Core quality rule

A good visual narrative does not merely make the paper easier to skim. It lets the reader:
- understand the scientific question;
- inspect the proposed mechanism;
- verify what the experiments actually measure;
- see where evidence supports or fails to support the claim;
- reconstruct the limits of the contribution without guessing.

That is the standard the remaining WP-004 documents operationalize.


## 7. Supplementary evidence from recent cases

Two additional CVPR 2025 papers were added as bounded contrasts from existing Consensus research threads and inspected through the PDF-backed full-text reader.

- **SEC-09 — Hu et al. (2025), direct VAD:** its opening figure makes background-noise-induced reconstruction error visible before the architecture is introduced. The narrative then links RGB-error-guided prediction to dynamic-memory reconstruction, shows memory update matrices, reports score-gap values, and ends with a selected temporal case. This strengthens the general model's *nuisance condition → mechanism → quantitative evidence → temporal example* pathway.
- **SEC-10 — Li et al. (2025), Phys-AD:** this video-based industrial physical-interaction anomaly dataset is an adjacent contrast, not conventional surveillance VAD. Its strongest narrative pattern is *object → interaction → dynamic failure*, followed by temporal failure taxonomy, acquisition setup, and annotation/evaluation workflow. It demonstrates how process-video papers can make the physical task itself visible before introducing evaluation machinery.

These cases add two useful reader journeys without changing the ten-paper core. They do not establish that the entire VAD field follows the same visual grammar.
