# Figure Index — WP-003

**Status:** Partial index; Batch 1 complete (CORE-01 to CORE-03).  
**Corpus:** Version 0.1.  
**Locator convention:** PDF page is 1-indexed. Figures/tables are indexed as printed in the source paper.

## CORE-01 — Hasan et al. (2016), *Learning Temporal Regularity in Video Sequences*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 | Temporal regularity score with embedded event examples |
| Fig. 2 | 3 | Overall training/testing pipeline and feature alternatives |
| Fig. 3 | 3 | Fully connected autoencoder on HOG+HOF features |
| Fig. 4 | 4 | Fully convolutional encoder-decoder |
| Fig. 5 | 4 | Temporal input length vs training loss and score trace |
| Fig. 6 | 5 | Training-loss curves across datasets |
| Fig. 7 | 6 | Cross-dataset generalization score traces |
| Fig. 8 | 7 | Input / synthesized regular frame / pixel-level score map |
| Fig. 9 | 7 | Improved-trajectory patch-level regularity maps |
| Fig. 10 | 7 | Past/future regular-frame prediction |
| Fig. 11 | 8 | Event-level score traces and labeled anomalies |
| Fig. 12 | 8 | Learned convolutional filter responses |
| Table 1 | 8 | Event detection counts, false alarms, AUC/EER |
| Figs. 13–17 | 13–17 | Supplementary accumulated regularity maps by dataset |
| Figs. 18–22 | 18–22 | Supplementary frame-level object-localization maps |
| Figs. 23–27 | 23–27 | Supplementary past/future prediction sequences |
| Figs. 28–32 | 28–32 | Supplementary anomaly/generalization score traces |
| Figs. 33–37 | 33–37 | Supplementary layer/filter response maps |
| Unnumbered filter weights | 38–40 | Learned temporal filter visualizations |

Case note: `cases/CORE-01-HASAN16.md`.

## CORE-02 — Liu et al. (2018), *Future Frame Prediction for Anomaly Detection*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 | Input / prediction / ground-truth motivation examples |
| Fig. 2 | 2 | Prediction, optical-flow, appearance-loss, and discriminator pipeline |
| Fig. 3 | 4 | U-Net predictor architecture |
| Table 1 | 6 | AUC comparison across four datasets |
| Fig. 4 | 6 | Normal/abnormal dataset sample frames |
| Table 2 | 7 | U-Net vs Beyond-MSE architecture comparison |
| Fig. 5 | 7 | Loss-component ablation (bars + loss-presence matrix + AUC) |
| Fig. 6 | 7 | Score-gap comparison with Conv-AE |
| Table 3 | 7 | AUC with/without motion constraint |
| Fig. 7 | 8 | Predicted images and optical-flow maps |
| Fig. 8 | 8 | Toy-data PSNR timelines aligned with frame sequences |

Case note: `cases/CORE-02-LIU17.md`.

## CORE-03 — Sultani et al. (2018), *Real-World Anomaly Detection in Surveillance Videos*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 4 | MIL bag/segment-scoring method schematic |
| Table 1 | 6 | Dataset scale comparison |
| Fig. 2 | 6 | Event-category sample-frame grid |
| Table 2 | 7 | Class counts and training allocation |
| Fig. 3 | 7 | Training-video duration distribution |
| Fig. 4 | 7 | Testing-video frame-count distribution (log scale) |
| Fig. 5 | 7 | Anomaly percentage per test video |
| Fig. 6 | 7 | ROC comparison |
| Table 3 | 8 | AUC comparison |
| Fig. 7 | 8 | Qualitative score traces: successes, normal cases, failures |
| Fig. 8 | 8 | Score evolution during training |
| Table 4 | 8 | False-alarm rate on normal videos |
| Fig. 9 | 9 | Activity-recognition confusion matrices |
| Table 5 | 9 | Activity-recognition accuracy |

Case note: `cases/CORE-03-SULTANI18.md`.

## Indexing rules for remaining cases

- Preserve the paper's printed figure/table numbers; do not renumber figures based on PDF page order.
- Include main-paper figures and tables; supplementary materials should be listed separately and labeled as such.
- Record page number, paper ID, narrative role, and case-note path for every inspected graphic.
- Mark captions-only or metadata-only items separately; they do not count as actual figure inspection.
