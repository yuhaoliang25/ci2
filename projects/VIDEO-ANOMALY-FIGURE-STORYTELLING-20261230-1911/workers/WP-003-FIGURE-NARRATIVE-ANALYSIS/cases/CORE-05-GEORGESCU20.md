# CORE-05 — Georgescu et al. (2021): Anomaly Detection in Video via Self-Supervised and Multi-Task Learning

**Corpus ID:** CORE-05  
**Full identity:** Mariana-Iuliana Georgescu, Antonio Barbalau, Radu Tudor Ionescu, Fahad Shahbaz Khan, Marius Popescu, Mubarak Shah, “Anomaly Detection in Video via Self-Supervised and Multi-Task Learning,” CVPR 2021.  
**DOI:** https://doi.org/10.1109/CVPR46437.2021.01255  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Geo20`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Main-paper Figure 1, Tables 1–4, Figures 2–3; supplementary Figures 4–11 summarized by role.  
**Inspection status:** PDF-backed visual inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper proposes object-centric self-supervised video anomaly detection using four proxy tasks and a shared 3D CNN. Its visual story:

1. **Framework:** video frames and YOLO detections feed four proxy tasks (arrow of time, motion irregularity, middle-box reconstruction, model distillation) with a shared 3D CNN and task-specific heads (Fig. 1).
2. **Architecture variants:** shallow/deep and narrow/wide 3D CNN configurations (Table 1).
3. **Qualitative behavior:** score traces with frame examples and anomaly intervals on Avenue and ShanghaiTech (Figs. 2–3).
4. **Headline results:** benchmark comparison across Avenue, ShanghaiTech, and UCSD Ped2 (Table 2).
5. **Localization evaluation:** AUC, RBDC, and TBDC comparison on Ped2 (Table 3).
6. **Ablation:** proxy-task count and model capacity (Table 4).
7. **Supplement:** selected true/false positives and false negatives, additional per-video plots, runtime, detector dependence, and proxy-task rationale.

The central visual evidence is Fig. 1, Table 2, and Table 4. Tables 2 and 3 are important because they distinguish frame-level ranking from localization metrics. Figs. 2–3 are illustrative examples, not aggregate evidence.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 2 | What are the inputs, proxy tasks, shared model, and teacher models? | Video frames and YOLO detections branch into four object-level tasks: arrow-of-time, motion-irregularity, middle-box reconstruction, model distillation. Shared 3D CNN feeds four task heads; ResNet-50/YOLOv3 appear as teachers. | Strong overview of multi-task logic and object-centric inputs. It is schematic, not evidence; temporal window shown is five frames (i−2…i+2), while experiments use seven frames (t=3). Score combination/calibration is not shown. |
| Table 1 | 4 | Which 3D CNN backbone sizes were considered? | Four configurations by depth and width (shallow/deep, narrow/wide), with convolution/pooling blocks and temporal pooling. | Compact comparison of architecture variants. It is an architecture diagram, not a performance table; notation requires caption/prose. Model size and task count are not fully isolated in later comparisons. |
| Table 2 | 7 | How does the method compare across benchmark datasets? | Prior methods with frame-level AUC columns for Avenue, ShanghaiTech, UCSD Ped2; proposed object-level, frame-level, and late-fusion rows. | Broad headline comparison. Results combine methods from different papers/protocols; dashes mean unreported. No uncertainty or per-video variation. Late fusion is best on Avenue/ShanghaiTech, while UCSD Ped2 99.8 is the object-level result. |
| Fig. 2 | 7 | Do scores align with anomalies in an Avenue example? | Three video frames above a frame-number score plot; blue score curve, red ground-truth intervals, arrows linking frames to score regions; example AUC 99.35%. | Good score/time/frame linkage. One selected video, not aggregate evidence; example AUC must not be confused with dataset AUC. |
| Fig. 3 | 7 | Does the score follow anomalies in a ShanghaiTech example? | Similar score plot and three frames, red ground-truth intervals, arrows; example AUC 97.90%. | Provides a second dataset example. Still selected, not representative; does not explain exact score computation. |
| Table 3 | 7 | How does object-level localization compare under RBDC/TBDC as well as AUC? | Ped2 comparison of AUC, RBDC, TBDC; proposed row 99.8/72.8/91.2. | Adds localization-sensitive metrics beyond frame AUC. Only two comparators; proposed method does not lead on RBDC (74.0 comparator vs 72.8). |
| Table 4 | 8 | Do proxy tasks help individually and jointly, and what is the effect of backbone capacity? | Wide table of one-to-four-task configurations, CNN variants, object/frame settings; task validation metrics (accuracy/MAE) and anomaly AUC. | Main ablation evidence. It varies task count and architecture together in many rows; results are not strictly monotonic. Proxy-task metrics must not be confused with anomaly-detection metrics. |

## 3. Supplementary visual families

The supplement adds Figures 4–11 and supports the main paper with selected examples and system evidence:

- **Fig. 4 (p. 12):** Grid of true positives, false positives, and false negatives across Avenue, ShanghaiTech, and Ped2. This is especially useful because it exposes different error types and dataset differences. The text attributes some false negatives to object-detector misses.
- **Figs. 5–6 (p. 12):** Avenue score traces with sampled frames and ground-truth intervals; examples include throwing and bike-related events.
- **Figs. 7–8 (p. 13):** ShanghaiTech score traces with car-related and running-behind-group examples.
- **Figs. 9–11 (pp. 13–14):** Ped2 score traces and localization examples, including near-perfect per-video AUC cases.
- Supplementary text reports runtime (6 ms/object for the model, 26 ms/frame for YOLOv3, 23 FPS at five objects/frame on GTX 1080Ti; 21 FPS with frame-level inference) and discusses detector misses, object/frame fusion, and proxy-task rationale.

These supplement examples extend the same score-trace-plus-frame grammar. Their value is error analysis and per-video illustration, not a new visual narrative structure.

## 4. Paper-level narrative assessment

### What works

- **The overview makes the multi-task novelty visible:** Fig. 1 shows four proxy tasks, their shared backbone, and task heads in one coherent diagram.
- **The paper distinguishes model structure from model capacity:** Table 1 shows architecture alternatives before Table 4 compares task/architecture combinations.
- **Score plots are linked to actual frames:** Figs. 2–3 connect temporal scores, ground-truth intervals, and object examples.
- **The benchmark table separates output variants:** Table 2 distinguishes object-level, frame-level, and late-fusion results rather than collapsing them.
- **Localization is not reduced to AUC:** Table 3 includes RBDC and TBDC, exposing a mixed comparison rather than hiding it.
- **Ablation includes task-specific validation metrics:** Table 4 lets the reader see both proxy-task performance and anomaly AUC.

### What is weak or risky

- **Figure 1 does not exactly match the experimental temporal window:** the schematic shows five frames while experiments use seven; this discrepancy may confuse readers.
- **Table 2 aggregates results across different papers and protocols:** the visual comparison is broad, but not necessarily a controlled head-to-head benchmark.
- **Qualitative figures are single-video examples:** their high example AUCs should not be read as dataset-wide evidence.
- **Table 3 exposes a limitation:** the method's RBDC is lower than one comparator, despite higher AUC/TBDC.
- **Table 4 changes multiple factors together:** task count and backbone capacity are not fully disentangled; some rows do not improve monotonically.
- **Supplementary examples are numerous:** the repeated per-video plots add breadth but largely repeat the same visual grammar.

## 5. Transferable lessons

1. **Show the multi-task structure as a shared backbone with distinct task heads.** This makes both commonality and task specialization visible.
2. **Draw proxy tasks using concrete input/output transformations.** Reversed frame order, missing center frame, or teacher outputs are easier to understand than task names alone.
3. **Make diagram parameters match experimental settings.** A schematic temporal window should not contradict the actual input length.
4. **Separate frame-level and object-level results in tables.** Late fusion and distinct output variants should remain explicit.
5. **Report localization metrics beside AUC when localization is claimed.** AUC alone does not show whether anomaly regions are well localized.
6. **Use supplementary grids for error taxonomy.** A true-positive/false-positive/false-negative grid can reveal detector and scene failure modes.
7. **Design ablations to isolate one factor at a time.** If task count and capacity vary together, explain the confounding and avoid simple causal conclusions.
8. **Distinguish example-video AUC from dataset-level AUC.** Include labels that prevent a selected trace from being mistaken for aggregate performance.

## 6. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 2 | [REGION: page=2, bbox=71,60,610,914] |
| Table 1 | 4 | [REGION: page=4, bbox=71,61,410,489] |
| Table 2 | 7 | [REGION: page=7, bbox=70,60,801,494] |
| Fig. 2 | 7 | [REGION: page=7, bbox=70,483,272,912] |
| Fig. 3 | 7 | [REGION: page=7, bbox=241,483,443,912] |
| Table 3 | 7 | [REGION: page=7, bbox=415,483,557,913] |
| Table 4 | 8 | [REGION: page=8, bbox=70,60,436,915] |
| Supplement Fig. 4 | 12 | [REGION: page=12, bbox=71,61,381,912] |
| Supplement Figs. 5–6 | 12 | [REGION: page=12, bbox=353,122,611,861]; [REGION: page=12, bbox=585,123,844,888] |
| Supplement Figs. 7–8 | 13 | [REGION: page=13, bbox=0,0,1000,1000] |
| Supplement Figs. 9–11 | 13–14 | [REGION: page=13–14, bbox=0,0,1000,1000] |

## 7. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the source PDF is not stored in the repository.
- Supplementary figures are summarized by role rather than analyzed panel-by-panel at the same depth as main-paper graphics.
- Table 2 combines literature results; protocol differences may exist.
- Table 4 varies task count and backbone capacity together in several comparisons.
- Qualitative score plots are selected video examples and should not be generalized to the full benchmark.
- The main-paper figure schematic and experiment temporal window differ.

## 8. Case conclusion

Georgescu et al. (2021) is a valuable case for explaining multi-task self-supervised VAD. Its strongest visual elements are Fig. 1 (four-task framework), Table 2 (separated output variants across benchmarks), and Table 4 (task/architecture ablation). The main design lesson is to make task-specific transformations concrete while preserving the distinction between shared model structure, proxy-task validation, and anomaly-detection evaluation. Its main caution is that a visually comprehensive ablation table can still confound multiple factors.
