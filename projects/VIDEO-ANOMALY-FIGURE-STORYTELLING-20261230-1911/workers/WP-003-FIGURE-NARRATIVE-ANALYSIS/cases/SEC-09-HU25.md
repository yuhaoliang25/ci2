# SEC-09 — Hu et al. (2025): Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory

**Corpus ID:** SEC-09  
**Classification:** Direct video anomaly detection; supplementary contrast case, not part of the ten-paper core set.  
**Full identity:** Han Hu, Wen-Li Du, Peng Liao, Bing Wang, Si-Yuan Fan, “Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory,” CVPR 2025.  
**DOI:** https://doi.org/10.1109/CVPR52734.2025.01780  
**Corpus version:** 0.2  
**Inspection source:** Undermind PDF-backed full-text reader, cite key [Hu25], Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Main-paper Figures 1–5, including captions and relevant method/experiment text.  
**Inspection status:** PDF-backed figure/page-region analysis; raw PDF and screenshot crops are not archived in the repository.

## 1. Argument reconstructed from the visual sequence

The paper argues that background noise can cause normal regions to receive large reconstruction errors, while insufficient diversity in normal patterns can contribute to false detections and misses. It combines next-frame prediction with predicted-frame reconstruction: RGB-error-guided multiscale predictive coding (EG-MPC) handles background noise during prediction, while dynamic memory modules (DMMs) represent diverse normal patterns during reconstruction.

The main visual sequence is:

1. **Problem and claimed effect:** compare ground-truth frames and reconstruction-error maps from HSC, MGSTRL, and the proposed method (Fig. 1).
2. **Method overview:** show the RGB-error-guided prediction stage feeding a DMM-augmented reconstruction stage (Fig. 2).
3. **Mechanism detail:** expose similarity, aggregation, and memory-update weights in a small worked example (Fig. 3).
4. **Aggregate score separation:** compare normal/abnormal score gaps across Avenue and ShanghaiTech (Fig. 4).
5. **Temporal case study:** align sampled burglary frames, anomaly scores, and ground-truth intervals (Fig. 5).

This is a useful recent direct-VAD contrast to the earlier prediction, memory, and hybrid papers because it combines two tasks and explicitly makes background noise a central visual problem.

## 2. Figure-by-figure analysis

| Graphic | PDF page (printed page) | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 (19109) | Do existing methods confuse normal background error with abnormal events, and does the proposed method reduce that confusion? | Four columns show one normal ShanghaiTech example and abnormal examples from Avenue, ShanghaiTech, and UCF-Crime. Rows show ground-truth frames and RGB reconstruction-error maps for HSC, MGSTRL, and Ours. Orange outlines mark high-error normal background; green dashed outlines mark abnormal regions. Per-example sum-squared errors are printed. | Strong problem-framing figure: the visual contrast makes the background-noise failure legible. It is qualitative with per-example totals, not a population statistic. Different columns are different scenes/datasets, so raw error totals must not be compared across columns as if calibrated. |
| Fig. 2 | 3 (19111) | What are the two stages, and how do RGB-error prediction and dynamic-memory reconstruction connect? | Left path: video frames → pixel-level RGB subtraction/error maps → encoders → stacked spatio-temporal feature refinement modules (STFRMs) → decoder predicting the next frame. Expanded STFRM shows channel/spatial attention, ConvLSTM, and dilated convolution. Lower-right path: predicted-frame reconstruction through a U-Net with DMMs at feature levels U2/U3, then comparison with ground truth to produce anomaly score. | Strongest method overview. It separates the prediction and reconstruction tasks and makes the main data flow visible. It remains a conceptual architecture figure; equations/prose specify details. |
| Fig. 3 | 5 (19113) | How does the DMM use query–memory similarity for aggregation and selective updating? | Three heatmaps: cosine similarity between five queries and three memory items; base aggregation weights; base update weights. A toy update highlights queries f3/f4 as candidates for memory item m0, followed by renormalized update weights. | Useful mechanism-level visual because it exposes intermediate matrices rather than only drawing a memory box. It is a toy illustration, not evidence of detection performance. The test-phase safeguard that restricts updates based on anomaly-score conditions is not fully conveyed by the small example. |
| Fig. 4 | 7 (19115) | How much do methods separate normal and abnormal scores? | Grouped bars show score gap ΔS for Avenue and ShanghaiTech across methods. Pink/blue encode the two datasets; values are printed above bars. Ours and Ours* denote frame-level and object-level versions. Ours* has the largest displayed gaps: 0.431 on Avenue and 0.349 on ShanghaiTech. | Quantitative comparison of the score-gap metric, not AUC. No uncertainty or repeated-run variation is shown. The paper defines ΔS in Sec. 4.1 as the difference between average abnormal and normal frame scores. |
| Fig. 5 | 7 (19115) | How do scores behave over time in a challenging video, including normal portions around the event? | Sampled UCF-Crime burglary frames above three score traces for HSC, MGSTRL, and Ours*. X-axis is frame index (roughly 0–1500); blue shaded spans mark ground-truth anomalies. Per-example AUC and ΔS are annotated. | Good temporal score-to-video linkage. This is one selected video and its per-video metrics must not be confused with dataset-level performance. |

## 3. Paper-level narrative assessment

### What works

- **The opening figure visualizes the actual problem, not merely a generic anomaly frame:** it shows how normal background can dominate error maps and contrasts this with anomalous regions.
- **The method overview links two tasks rather than showing them as unrelated branches:** prediction and reconstruction form one pipeline.
- **The memory mechanism is made inspectable:** Fig. 3 exposes similarity, aggregation, and update matrices.
- **The quantitative and qualitative roles are separated:** Fig. 4 shows aggregate score-gap values; Fig. 5 gives one temporal case.
- **The paper's central claim is visible before the reader parses the architecture:** Fig. 1 establishes why background-noise resistance matters.

### What is weak or risky

- **Heterogeneous examples:** Fig. 1 uses different datasets/scenes across columns; raw sum-squared error values are not directly comparable across them.
- **No uncertainty in the score-gap chart:** Fig. 4 reports point values without run variation.
- **Selected video only:** Fig. 5 cannot establish typical temporal behavior or event localization performance.
- **Mechanism detail is selective:** Fig. 3 explains the update weights but does not fully show the test-time update safeguard.

## 4. Transferable lessons

1. **Show the failure mode the method is designed to fix before showing the architecture.** A normal-background error map can explain why a noise-robust method is needed.
2. **Use the same visual object to compare baseline and proposed error behavior, but avoid cross-scene numeric comparisons.** When different datasets are shown in one grid, make the within-column comparison the primary inference.
3. **For memory mechanisms, show the intermediate weights or selection matrices.** This is more informative than an unlabeled memory block.
4. **Separate score-gap evidence from AUC evidence.** Name the metric and avoid implying that a score-gap bar is an ROC/AUC result.
5. **Pair aggregate comparison with a temporal example, while labeling the latter as selected.**
6. **Make update safeguards visible when they materially affect the method's behavior.**

## 5. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=292,496,683,929] |
| Fig. 2 | 3 | [REGION: page=3, bbox=72,74,461,930] |
| Fig. 3 | 5 | [REGION: page=5, bbox=72,496,421,928] |
| Fig. 4 | 7 | [REGION: page=7, bbox=358,496,516,926] |
| Fig. 5 | 7 | [REGION: page=7, bbox=489,496,771,928] |

## 6. Evidence limitations

- Inspection is based on the PDF-backed full-text reader; the raw PDF is not stored in the repository.
- Figure 1's cross-dataset examples are illustrative and do not support cross-scene comparison of raw error totals.
- Figures 1 and 5 use selected examples.
- Figure 4 reports score-gap point estimates without uncertainty.
- Figure 3 illustrates the memory update mechanism but does not fully depict the test-time update safeguard.
- The figure analysis does not independently rerun experiments or validate reported values.

## 7. Case conclusion

Hu et al. (2025) is a useful recent direct-VAD case for showing how a paper can make a specific nuisance condition visually concrete, then connect it to a two-stage method, an inspectable memory mechanism, aggregate score separation, and a temporal example. Its strongest figures are Fig. 1 (problem framing) and Fig. 2 (method overview). Its main cautions are heterogeneous cross-dataset error values, missing uncertainty, and the limited scope of selected examples.
