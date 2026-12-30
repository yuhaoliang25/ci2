# Paper Corpus — Version 0.1 (Pre-Figure-Inspection)

**Corpus version:** 0.1  
**Selection date:** 2026-12-30  
**Status:** CORE SET SELECTED FOR FIGURE ANALYSIS; actual figure quality remains unassessed.  
**Authority:** WP-002 SELECTION_RUBRIC.md and CANDIDATE_MATRIX.md; WP-001 accepted inventory.  
**Source workspace:** Undermind Industrial Video Anomaly Detection, workspace `5613cb92-d47d-4756-b571-a90a56ae44c7`.

## 1. Selection statement

The core set contains ten papers chosen to provide a manageable but diverse first-pass sample across the history and method families of video anomaly detection, plus dataset/benchmark work and industrial video anomaly detection.

Selection is based on:
- direct VAD relevance;
- identifiable contribution and field significance;
- method/domain/figure-role coverage;
- peer-reviewed publication status;
- connector-confirmed PDF download availability.

**No visual-quality judgment has been made.** The ten core papers are selected for inspection, not declared to have exemplary figures. WP-003 must inspect actual figures in full-paper context and include both effective and weak examples.

## 2. Core set — deep figure and narrative analysis

All ten core PDFs returned `status=available` from Undermind's PDF-link action on 2026-12-30. Signed download URLs are short-lived and are intentionally not stored in this file. WP-003 should request fresh links at the time of download.

| ID | Paper | Venue / year | DOI | Primary role in corpus | Reason for core selection |
|---|---|---|---|---|---|
| CORE-01 | Hasan et al., *Learning Temporal Regularity in Video Sequences* | CVPR 2016 | [10.1109/CVPR.2016.86](https://doi.org/10.1109/CVPR.2016.86) | Foundational temporal regularity | Early influential VAD paper; historical method/problem framing |
| CORE-02 | Liu et al., *Future Frame Prediction for Anomaly Detection — A New Baseline* | CVPR 2018 | [10.48550/arXiv.1712.09867](https://doi.org/10.48550/arXiv.1712.09867) | Future-frame prediction | Influential prediction-based VAD; clear temporal inference story |
| CORE-03 | Sultani et al., *Real-World Anomaly Detection in Surveillance Videos* | CVPR 2018 | [10.48550/arXiv.1801.04264](https://doi.org/10.48550/arXiv.1801.04264) | Weakly supervised VAD / large-scale data | Influential problem/dataset/learning formulation; contrasts with normal-only methods |
| CORE-04 | Gong et al., *Memorizing Normality to Detect Anomaly: Memory-Augmented Deep Autoencoder for Unsupervised Anomaly Detection* | ICCV 2019 | [10.1109/ICCV.2019.00179](https://doi.org/10.1109/ICCV.2019.00179) | Memory-augmented reconstruction | Influential architecture and conceptual normality mechanism |
| CORE-05 | Georgescu et al., *Anomaly Detection in Video via Self-Supervised and Multi-Task Learning* | CVPR 2021 | [10.1109/CVPR46437.2021.01255](https://doi.org/10.1109/CVPR46437.2021.01255) | Self-supervised / multi-task VAD | Distinct multi-objective architecture and proxy-task explanation |
| CORE-06 | Liu et al., *A Hybrid Video Anomaly Detection Framework via Memory-Augmented Flow Reconstruction and Flow-Guided Frame Prediction* | ICCV 2021 | [10.1109/ICCV48922.2021.01333](https://doi.org/10.1109/ICCV48922.2021.01333) | Hybrid appearance/motion-temporal modeling | Rich multi-component design; useful for testing whether complex diagrams clarify or overload |
| CORE-07 | Ramachandra & Jones, *Street Scene: A New Dataset and Evaluation Protocol for Video Anomaly Detection* | WACV 2020 | [10.1109/WACV45572.2020.9093457](https://doi.org/10.1109/WACV45572.2020.9093457) | Dataset / benchmark | Dataset and evaluation storytelling distinct from model architecture |
| CORE-08 | Liu et al., *IPAD: Industrial Process Anomaly Detection Dataset* | IEEE TCSVT 2024 | [10.1109/TCSVT.2024.3465517](https://doi.org/10.1109/TCSVT.2024.3465517) | Industrial VAD dataset and periodicity-aware method | Adds real industrial-process video and dataset/method co-presentation |
| CORE-09 | Yu et al., *INFP: INdustrial Video Anomaly Detection via Frequency Prioritization* | IJCAI 2025 | [10.24963/ijcai.2025/256](https://doi.org/10.24963/ijcai.2025/256) | Industrial VAD / frequency-temporal modeling | Recent industrial method with distinct frequency and trajectory-filter concepts |
| CORE-10 | Micorek et al., *MULDE: Multiscale Log-Density Estimation via Denoising Score Matching for Video Anomaly Detection* | CVPR 2024 | [10.1109/CVPR52733.2024.01785](https://doi.org/10.1109/CVPR52733.2024.01785) | Probabilistic density estimation | Recent VAD method with a distinct multiscale probabilistic narrative |

## 3. Secondary set — targeted contrast

These papers are retained for selected figure roles or cross-paper comparison. They are not required to receive the same depth of analysis as the core set unless WP-003 finds a specific reason.

| ID | Paper | Venue / year | DOI | Intended contrast / role | PDF status |
|---|---|---|---|---|---|
| SEC-01 | Zhang et al., *Online Video Anomaly Detection* | Sensors 2023 | [10.3390/s23177442](https://doi.org/10.3390/s23177442) | Streaming/online pipeline and causal inference | Available |
| SEC-02 | Liu et al., *Rethinking Metrics and Benchmarks of Video Anomaly Detection* | arXiv 2025 | [10.48550/arXiv.2505.19022](https://doi.org/10.48550/arXiv.2505.19022) | Metric and benchmark critique | Available |
| SEC-03 | Rashvand et al., *From Frames to Events: Rethinking Evaluation in Human-Centric Video Anomaly Detection* | arXiv 2026 | [10.48550/arXiv.2604.09327](https://doi.org/10.48550/arXiv.2604.09327) | Event-level localization and evaluation | Available |
| SEC-04 | Yuan et al., *O-VAD: Industrial Video Anomaly Detection through Object-Centric Tracking and Reasoning* | arXiv 2026 | [10.48550/arXiv.2607.18142](https://doi.org/10.48550/arXiv.2607.18142) | Recent object-centric industrial VAD and reasoning | Available |
| SEC-05 | Park et al., *Learning Memory-Guided Normality for Anomaly Detection* | CVPR 2020 | [10.48550/arXiv.2003.13228](https://doi.org/10.48550/arXiv.2003.13228) | Memory-guided normality; contrast with MemAE | Available |
| SEC-06 | Nguyen & Meunier, *Anomaly Detection in Video Sequence With Appearance-Motion Correspondence* | ICCV 2019 | [10.1109/ICCV.2019.00136](https://doi.org/10.1109/ICCV.2019.00136) | Appearance-motion correspondence; useful alternative visual decomposition | Available |
| SEC-07 | Cai et al., *Appearance-Motion Memory Consistency Network for Video Anomaly Detection* | AAAI 2021 | [10.1609/aaai.v35i2.16177](https://doi.org/10.1609/aaai.v35i2.16177) | Dual appearance/motion memory and consistency | Available |
| SEC-08 | Cho et al., *Unsupervised Video Anomaly Detection via Normalizing Flows with Implicit Latent Features* | Pattern Recognition 2022 | [10.1016/j.patcog.2022.108703](https://doi.org/10.1016/j.patcog.2022.108703) | Probabilistic normalizing-flow method; distinct family | Available |

## 4. Deferred high-value candidates — access dependent

| Paper | Why it matters | Current access state | Decision |
|---|---|---|---|
| Doshi & Yılmaz, *Towards Interpretable Video Anomaly Detection* (WACV 2023), DOI [10.1109/WACV56688.2023.00268](https://doi.org/10.1109/WACV56688.2023.00268) | Directly relevant to interpretability and visual explanation | Undermind reports no full text | Deferred; try authoritative/open access retrieval before dropping |
| Okazaki et al., *A spatio-temporal anomaly detection system to support understanding of abnormal phenomena in automated manufacturing lines* (Computers & Industrial Engineering 2026), DOI [10.1016/j.compind.2026.104481](https://doi.org/10.1016/j.compind.2026.104481) | Strong real-manufacturing cycle-comparison and localization case | Undermind reports no full text | Deferred; retrieve if possible |
| Wang et al., *HFR-Video-Based Machinery Surveillance for High-Speed Periodic Operations* (2011), DOI [10.1299/JSDD.5.1310](https://doi.org/10.1299/JSDD.5.1310) | Historic direct sewing-machine video anomaly monitoring | Undermind reports no full text | Deferred; use only if figure access can be obtained |

## 5. Context-only references — not counted as VAD core

- **Image anomaly detection:** PaDiM (Defard et al. 2020), GLAD (Artola et al. 2023), and the sewing PatchCore paper (Kim et al. 2026). They may help contrast image-level anomaly localization with video/event reasoning, but must not be described as core VAD papers.
- **Procedural / assembly error recognition:** IndustReal (Schoonbeek et al. 2024) and BRIO-TA (Moriwaki et al. 2022). They may support discussion of temporal error taxonomies or annotation design, but their task definitions differ from VAD.
- **Surveys:** Kiran et al. (2018) and Choudhry et al. (2023) are navigation aids for field coverage; they are not primary cases for figure-quality judgments.

## 6. Coverage rationale and known imbalance

The core set deliberately includes:
- early temporal modeling (CORE-01, CORE-02);
- weakly supervised and normal-only paradigms (CORE-03 to CORE-06);
- dataset/benchmark storytelling (CORE-07, CORE-08);
- real industrial video (CORE-08, CORE-09);
- a recent probabilistic method (CORE-10).

The core set is still weighted toward general surveillance VAD because it has a mature, inspectable primary-paper literature. Industrial VAD has two core papers, one recent secondary paper, and several access-dependent leads. This imbalance is explicit rather than hidden. WP-003 should test whether it prevents useful cross-domain conclusions; if it does, WP-001 may be reopened for a bounded industrial-VAD search.

## 7. Figure-access status

- PDF download action returned **available** for all ten core papers.
- PDF download action returned **available** for all four secondary papers.
- Signed URLs expire; WP-003 must request fresh links rather than reusing old ones.
- No PDF has yet been opened by WP-003.
- No figure, caption, or body-text figure reference has yet been inspected.
- No visual-quality score or paper-level narrative judgment has been assigned.

## 8. Freeze condition

Version 0.1 is a **selection freeze for starting WP-003**, not a finding that these papers contain good figures. Reopen only if WP-003 finds inaccessible/illegible figures, a major missing figure role or method stratum, a bibliographic error, or a user-directed scope change. Record any change in CORPUS_VERSION.md.
