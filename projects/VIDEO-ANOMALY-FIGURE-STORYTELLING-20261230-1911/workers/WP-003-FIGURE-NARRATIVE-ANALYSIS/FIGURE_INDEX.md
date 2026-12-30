# Figure Index — WP-003

**Status:** Complete for the ten-paper core and two supplementary contrast cases (12 analyzed cases).  
**Corpus:** Version 0.2 (core v0.1 retained).  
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

## Indexing convention

- Preserve the paper's printed figure/table numbers; do not renumber figures based on PDF page order.
- Include main-paper figures and tables; supplementary materials should be listed separately and labeled as such.
- Record page number, paper ID, narrative role, and case-note path for every inspected graphic.
- Mark captions-only or metadata-only items separately; they do not count as actual figure inspection.


## CORE-04 — Gong et al. (2019), *Memorizing Normality to Detect Anomaly*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 | Conceptual normal-pattern memory retrieval vs anomaly reconstruction |
| Fig. 2 | 3 | Encoder–memory–decoder read path and hard shrinkage |
| Table 1 | 6 | Image anomaly-detection AUC |
| Fig. 3 | 6 | Decoded example of one memory slot |
| Fig. 4 | 6 | AE vs MemAE reconstruction examples on anomalous digits |
| Fig. 5 | 6 | Video normality-score traces |
| Table 2 | 7 | Video anomaly-detection AUC |
| Fig. 6 | 7 | Spatial reconstruction-error maps |
| Fig. 7 | 7 | Sensitivity to memory size |
| Table 3 | 8 | KDDCUP precision/recall/F1 |
| Table 4 | 8 | UCSD-Ped2 component ablation |

Case note: `cases/CORE-04-GONG19.md`.

## CORE-05 — Georgescu et al. (2021), *Anomaly Detection in Video via Self-Supervised and Multi-Task Learning*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 2 | Four proxy-task framework with shared 3D CNN |
| Table 1 | 4 | Shallow/deep and narrow/wide backbone configurations |
| Table 2 | 7 | Benchmark AUC comparison across three datasets |
| Fig. 2 | 7 | Avenue score trace and localization example |
| Fig. 3 | 7 | ShanghaiTech score trace and localization example |
| Table 3 | 7 | Ped2 AUC/RBDC/TBDC localization comparison |
| Table 4 | 8 | Proxy-task and architecture ablation |
| Supplement Fig. 4 | 12 | True-positive/false-positive/false-negative example grid |
| Supplement Figs. 5–6 | 12 | Avenue per-video score traces |
| Supplement Figs. 7–8 | 13 | ShanghaiTech per-video score traces |
| Supplement Figs. 9–11 | 13–14 | Ped2 per-video score/localization examples |

Case note: `cases/CORE-05-GEORGESCU20.md`.

## CORE-06 — Liu et al. (2021), *Hybrid Video Anomaly Detection Framework via Memory-Augmented Flow Reconstruction and Flow-Guided Frame Prediction*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 | Motivating per-video comparison of flow, prediction, and hybrid scores |
| Fig. 2 | 3 | Overall flow-reconstruction-guided frame-prediction architecture |
| Fig. 3 | 4 | Multilevel memory / skip-connection design alternatives |
| Fig. 4 | 5 | MNIST toy comparison of memory/skip variants |
| Table 1 | 6 | Three-dataset benchmark AUC comparison |
| Fig. 5 | 7 | Ped2 and Avenue score-trace examples |
| Fig. 6 | 7 | Normal/abnormal prediction and spatial error-map examples |
| Table 2 | 8 | Flow reconstruction / prediction component ablation |
| Fig. 7 | 8 | Distance-related failure example |
| Appendix Fig. 8 | 11 | Detailed ML-MemAE-SC flow-reconstruction network |
| Appendix Table 3 | 11 | Number of reconstructed flows supplied to CVAE |
| Appendix Fig. 9 | 12 | Detailed CVAE network |
| Appendix Fig. 10 | 13–14 | Additional per-video score-trace examples |
| Appendix Fig. 11 | 15 | Ground-truth/reconstructed flow and future-frame comparisons |

Case note: `cases/CORE-06-LIU21C.md`.


## CORE-07 — Ramachandra & Jones (2020), *Street Scene*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 2 | Single-camera street-scene grounding image |
| Table 1 | 3 | Dataset scale/annotation comparison |
| Table 2 | 4 | 17 anomaly classes and counts |
| Fig. 2 | 5 | Spatio-temporal patch representation |
| Fig. 3 | 6 | Foreground-mask feature construction |
| Fig. 4 | 7 | Track-/region-based ROC curves |
| Fig. 5 | 7 | Traditional frame-/pixel-level ROC curves |
| Fig. 6 | 8 | Correct motorcycle detection example |
| Fig. 7 | 8 | Jaywalker detection and false positive under different criteria |
| Fig. 8 | 8 | Frame-level false-positive/missed-localization counterexample |
| Supplement Figs. 9–17 | 10–11 | Additional detections and false-positive examples |
| Supplement Table 3 | 12 | Ped1/Ped2 baseline results |
| Supplement Tables 4–5 | 12–13 | Per-video anomaly inventory |

Case note: `cases/CORE-07-STREET-SCENE.md`.

## CORE-08 — Liu et al. (2024), *IPAD*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 | Surveillance vs industrial VAD motivation |
| Fig. 2 | 2 | Industrial devices and normal/abnormal examples |
| Table 1 | 3 | Dataset comparison and periodic-information coverage |
| Fig. 3 | 4 | Synthetic/real scenario train-test distribution |
| Fig. 4 | 5 | Periodicity-aware reconstruction and synthetic-to-real framework |
| Fig. 5 | 5 | Sliding-window cycle-position consistency schematic |
| Table 2 | 6 | Scenario-level AUC comparison |
| Table 3 | 7 | Synthetic-to-real transfer and PEFT comparison |
| Fig. 6 | 8 | Anomaly scores under abnormal and normal appearance variations |
| Table 4 | 8 | Periodic component, memory, and sliding-window ablation |

Case note: `cases/CORE-08-IPAD.md`.


## CORE-09 — Yu et al. (2025), *INFP*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 | Conventional vs industrial VAD problem framing |
| Fig. 2 | 2 | Frequency-domain motivation: high-frequency energy and magnitude spectra |
| Fig. 3 | 3 | Frequency-prioritized encoder–decoder architecture |
| Table 1 | 5 | 16-scenario IPAD benchmark comparison |
| Table 2 | 5 | Fusion and trajectory-filter ablation |
| Fig. 4 | 5 | S01 ROC curves for ablation variants |
| Fig. 5 | 6 | Product anomaly examples with prediction-error heatmaps |
| Fig. 6 | 6 | Frame-level anomaly-score timeline |
| Fig. 7 | 7 | Low-light robustness curves across four real scenarios |

Case note: `cases/CORE-09-INFP.md`.

## CORE-10 — Micorek et al. (2024), *MULDE*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 2 | Training/testing and object-/frame-centric MULDE overview |
| Fig. 2 | 3 | Negative log-density vs gradient-norm conceptual comparison |
| Algorithm 1 | 5 | Multiscale denoising-score-matching training procedure |
| Table 1 | 6 | Object-centric VAD benchmark comparison |
| Table 2 | 7 | Frame-centric VAD benchmark comparison |
| Table 3 | 7 | Regularization-strength ablation |
| Fig. 3 | 7 | Regularized vs unregularized anomaly-score timeline |
| Fig. 4 | 8 | Single noise scale vs GMM aggregation |
| Table 4 | 8 | Hidden-layer depth/width ablation |
| Supplement Table S1 | 11 | Expanded frame-centric benchmark comparison |
| Supplement Fig. S1 | 12 | Synthetic multiscale density illustration |
| Supplement Table S2 | 12 | Feature-extractor comparison |
| Supplement Figs. S2–S3 | 13 | Multi-video score traces |
| Supplement Tables S3–S4 | 14 | Object-centric feature combinations |
| Supplement Table S5 | 14 | Region-/track-based localization metrics |
| Supplement Table S6 | 15 | Number-of-noise-scales ablation |

Case note: `cases/CORE-10-MULDE.md`.


## SEC-09 — Hu et al. (2025), *Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory*

| ID | PDF page (printed page) | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 (19109) | Ground-truth frames and RGB reconstruction-error maps across normal/abnormal examples |
| Fig. 2 | 3 (19111) | EG-MPC prediction stage and DMM-augmented reconstruction architecture |
| Fig. 3 | 5 (19113) | DMM similarity, aggregation, and selective-update weight matrices |
| Fig. 4 | 7 (19115) | Avenue/ShanghaiTech score-gap comparison |
| Fig. 5 | 7 (19115) | UCF-Crime burglary score traces aligned with sampled frames and ground-truth intervals |

Case note: `cases/SEC-09-HU25.md`.

## SEC-10 — Li et al. (2025), *Physics-Grounded Anomaly Detection (Phys-AD)*

| ID | PDF page | Figure/table role |
|---|---:|---|
| Fig. 1 | 1 | Object → interaction → dynamic anomaly examples |
| Fig. 2 | 2 | Conceptual Perceive → Interact → Reason task model |
| Fig. 3 | 4 | Object-specific interaction catalogue |
| Fig. 4 | 4 | Persistent versus intermittent failure examples |
| Fig. 5 | 5 | Robot-arm and motor-based video collection setup |
| Fig. 6 | 6 | LLM-assisted annotation and VLM/LLM evaluation pipeline |
| Table 3 | 5 | Dataset scale and split |
| Table 4 | 7 | Video-level AUROC by category and method |
| Table 5 | 8 | PAEval classification, description, and explanation components |

Case note: `cases/SEC-10-PHYSAD25.md`. This is video-based industrial physical-interaction anomaly detection, retained as an adjacent contrast case rather than conventional surveillance VAD.
