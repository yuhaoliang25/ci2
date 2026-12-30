# CORE-03 — Sultani et al. (2018): Real-World Anomaly Detection in Surveillance Videos

**Corpus ID:** CORE-03  
**Full identity:** Waqas Sultani, Chen Chen, Mubarak Shah, “Real-World Anomaly Detection in Surveillance Videos,” CVPR 2018.  
**DOI / source:** https://doi.org/10.48550/arXiv.1801.04264  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Sul18`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Figures 1–9 and Tables 1–5 in the supplied PDF.  
**Inspection status:** PDF-backed figure/table inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper introduces a large real-world surveillance anomaly dataset and a weakly supervised multiple-instance learning (MIL) method that learns segment-level anomaly scores from video-level labels. Its visual narrative is:

1. **Method schematic:** positive/negative video bags are split into temporal segments; segment scores are learned with an MIL ranking loss (Fig. 1).
2. **Dataset scale and composition:** compare dataset size to prior datasets; show examples of event classes; give class counts and video-length distributions (Table 1, Fig. 2, Table 2, Figs. 3–5).
3. **Detection performance:** ROC comparison and AUC table (Fig. 6, Table 3).
4. **Qualitative examples and failure analysis:** score traces with ground-truth intervals and thumbnails, including successes, normal clips, and failures (Fig. 7).
5. **Training and false-alarm analysis:** show one example's score evolution during training and false-alarm rates on normal videos (Fig. 8, Table 4).
6. **Separate activity-recognition experiment:** confusion matrices and accuracy table (Fig. 9, Table 5).

The main anomaly-detection evidence is Fig. 6/Table 3 and Fig. 7, supported by Table 4. The dataset figures establish scale and event composition but do not independently establish annotation quality or realism.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 4 | How do video-level labels yield segment-level anomaly scores? | Positive/anomalous and negative/normal videos split into 32 temporal segments; C3D features feed an FC network; top-scoring positive/negative instances highlighted; MIL ranking loss with sparsity and smoothness. | Clear overview of weak supervision and segment scoring. Explanatory only: does not validate localization; the 32-segment diagram is implementation-specific. |
| Table 1 | 6 | How does the new dataset compare with earlier anomaly datasets? | Dataset rows with video counts, average frames, total duration, and example anomaly types. “Ours” reports 1,900 videos and 128 hours. | Easy-to-scan scale comparison. It does not prove “more realistic” anomalies; example categories are selective and not exhaustive. |
| Fig. 2 | 6 | What types of events and footage are represented? | Grid of example surveillance frames across anomaly categories and Normal. | Useful orientation to visual content. Selected frames are not representative of category frequency, annotation quality, or temporal variation. |
| Table 2 | 7 | How many videos belong to each event category, and what is the training allocation? | Counts by event, with training counts in parentheses; Normal has 950 videos. | Makes class imbalance and split counts visible. Counts videos, not event instances/durations; multiple anomalies can occur in a video. |
| Fig. 3 | 7 | How long are the training videos? | Bar chart of duration bins, under 1 minute through over 10 minutes. Short bins are tallest, with a long-duration tail. | Quickly shows duration skew. Does not show exact durations, class-specific length, or testing-set distribution. |
| Fig. 4 | 7 | How variable are testing-video lengths? | Video index vs frame count with logarithmic y-axis, spanning hundreds to around 100,000 frames. | Makes extreme length variation visible. Log scale can be misread as linear; does not show anomaly labels or method behavior. |
| Fig. 5 | 7 | What fraction of each testing video is anomalous? | Anomaly percentage by test-video index; videos 59–208 identified as normal with zero anomaly. | Useful context for sparse anomalies in long videos. X-axis is video index, not time; ordering is unexplained and should not be read as a trend. |
| Fig. 6 | 7 | How do methods trade off true positives and false positives? | ROC plot comparing binary classifier, Lu et al., Hasan et al., and proposed method with/without constraints; proposed constrained curve is generally higher. | Appropriate threshold-dependent performance visualization. Curves are small/close; caption lists an unconstrained curve that is difficult to identify. Table 3 is needed for exact AUC. |
| Table 3 | 8 | What are the exact AUC results? | AUC values: binary 50.0, Hasan 50.6, Lu 65.51, proposed without constraints 74.44, with constraints 75.41. | Provides exact values missing from ROC plot. No confidence intervals or statistical test; “significant” improvement is not established statistically. |
| Fig. 7 | 8 | Do scores align with anomalous intervals, remain low on normal clips, and expose failures? | Eight score-vs-frame panels with ground-truth shaded intervals and small thumbnails: four anomaly examples, two normal videos, two failures. | Stronger than success-only qualitative figures because it includes normal cases and failure modes. Still selected examples; traces use different ranges and do not quantify population-level localization. |
| Fig. 8 | 8 | How does scoring evolve during training? | Four score traces at 1k, 3k, 5k, 8k iterations, with one ground-truth anomalous interval shaded. | Makes the authors' training narrative easy to follow in one example. Single training video cannot establish typical or test-set behavior. |
| Table 4 | 8 | How often do methods alarm on normal test videos? | False-alarm rates at 50% threshold: Hasan 27.2, Lu 3.1, proposed 1.9. | Useful complement to AUC, isolating normal-video false alarms. No uncertainty or detailed cross-method threshold calibration; “robustness” is broader than the table alone shows. |
| Fig. 9 | 9 | Which activity classes are confused by C3D and TCNN? | Two side-by-side confusion matrices across 13 anomaly classes plus Normal, color-coded dark blue to yellow. | Shows class-level confusion beyond one accuracy number. No color scale or printed cell values; exact per-class interpretation is difficult. |
| Table 5 | 9 | What overall activity-recognition accuracies do C3D and TCNN achieve? | Accuracy: C3D 23.0, TCNN 28.4. | Simple baseline comparison. No uncertainty or class-wise breakdown; this is a separate activity-recognition task, not the main anomaly-detection result. |

## 3. Paper-level narrative assessment

### What works

- **Method and task are linked:** Fig. 1 explains how video-level labels can train segment-level scoring, making the weak-supervision logic visible.
- **Dataset figures are sequenced rather than isolated:** Table 1 (scale), Fig. 2 (examples), Table 2 (class counts), and Figs. 3–5 (duration and anomaly sparsity) collectively establish what the benchmark contains.
- **The paper uses complementary evaluation views:** ROC/AUC (Fig. 6/Table 3), qualitative successes/failures (Fig. 7), and false alarms on normal videos (Table 4) answer different questions.
- **Failure cases are included:** Fig. 7 shows dark-scene misses and false alarms, which qualifies the aggregate performance story.
- **A separate recognition task is clearly presented:** Fig. 9/Table 5 provide a second evaluation angle, although it must not be conflated with the primary VAD task.

### What is weak or risky

- **Dataset visual examples can overstate diversity:** Fig. 2 is a selected grid; it does not establish annotation consistency or representativeness.
- **Some plots are hard to read quantitatively:** Figs. 3–5 use indices/bins, and Fig. 4's log scale requires care.
- **ROC legend ambiguity:** The unconstrained proposed curve named in the caption is difficult to distinguish in Fig. 6.
- **Qualitative panels are selected examples:** Fig. 7 and Fig. 8 illustrate, but do not establish typical localization or training behavior.
- **Confusion matrices lack a scale:** Fig. 9 cannot be read precisely without a color bar or numeric cells.
- **The activity-recognition results are a separate task:** Readers could mistakenly treat Fig. 9/Table 5 as evidence for anomaly detection unless the section boundary is noticed.
- **Point estimates lack uncertainty:** The tables show reported values without variation or statistical testing.

## 4. Transferable lessons

1. **Use a method schematic to make weak supervision explicit.** Positive/negative bags, temporal instances, scoring, and ranking loss are visible in one flow.
2. **Establish dataset credibility with multiple complementary graphics:** scale comparison, examples, class counts, duration, and anomaly fraction each answer a different question.
3. **Show anomaly sparsity explicitly when it affects evaluation.** Fig. 5 makes clear that a positive video may contain only a small anomalous fraction.
4. **Pair ROC curves with an exact-value table.** The plot shows threshold behavior; the table supports precise comparisons.
5. **Include normal cases and failures alongside successful detections.** Fig. 7 is more informative because it exposes the method's boundaries.
6. **Separate training illustrations from test performance.** Fig. 8 is a training example; it should not be used to claim generalization.
7. **Label axes and scales so figures can stand alone.** Log scales, video indices, and color-coded matrices need explicit keys and interpretation.
8. **Keep separate tasks visually and rhetorically separate.** Activity-recognition results should not be blended into the anomaly-detection evidence chain.
9. **Avoid broad adjectives without direct evidence.** “Realistic” and “robust” require stronger support than a dataset-size table or one false-alarm comparison.

## 5. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 4 | [REGION: page=4, bbox=70,60,371,915] |
| Table 1 | 6 | [REGION: page=6, bbox=70,61,247,913] |
| Fig. 2 | 6 | [REGION: page=6, bbox=234,69,790,901] |
| Table 2 | 7 | [REGION: page=7, bbox=69,60,266,490] |
| Fig. 3 | 7 | [REGION: page=7, bbox=244,60,428,490] |
| Fig. 4 | 7 | [REGION: page=7, bbox=406,90,578,485] |
| Fig. 5 | 7 | [REGION: page=7, bbox=557,60,740,490] |
| Fig. 6 | 7 | [REGION: page=7, bbox=70,483,334,915] |
| Table 3 | 8 | [REGION: page=8, bbox=281,60,438,482] |
| Fig. 7 | 8 | [REGION: page=8, bbox=71,60,295,911] |
| Fig. 8 | 8 | [REGION: page=8, bbox=0,0,1000,1000] |
| Table 4 | 8 | [REGION: page=8, bbox=0,0,1000,1000] |
| Fig. 9 | 9 | [REGION: page=9, bbox=0,0,1000,1000] |
| Table 5 | 9 | [REGION: page=9, bbox=0,0,1000,1000] |

## 6. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the PDF itself has not been copied into the repository.
- Figures 7–8 are selected examples, not representative statistical evidence.
- ROC curves and tables do not report uncertainty or repeated-run variation.
- Figure 9 lacks a visible color scale and cell values.
- Dataset composition figures describe the collection but do not establish annotation quality or representativeness.
- The activity-recognition experiment is separate from the primary anomaly-detection task.

## 7. Case conclusion

Sultani et al. (2018) is a strong case for learning how to narrate a VAD dataset and weakly supervised detection method. Its strongest visual pattern is the progression from method schematic (Fig. 1) to dataset scale/composition (Table 1, Fig. 2, Table 2, Figs. 3–5), to aggregate performance (Fig. 6/Table 3), and finally to selected successes/failures (Fig. 7). The most reusable lessons are to visualize anomaly sparsity, pair ROC with exact values, include failure cases, and clearly distinguish the main VAD task from auxiliary activity-recognition experiments.
