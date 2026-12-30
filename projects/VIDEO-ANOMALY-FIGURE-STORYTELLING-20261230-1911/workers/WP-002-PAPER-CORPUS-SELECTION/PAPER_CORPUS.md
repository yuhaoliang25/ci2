# Paper Corpus — Version 0.2 (Core v0.1 retained; supplementary contrast added)

**Corpus version:** 0.2  
**Initial selection date:** 2026-12-30  
**Supplementary update:** 2026-12-30 (+08:00)  
**Status:** Ten-paper core set analyzed; two supplementary contrast cases added from existing Consensus-thread leads. No paper is declared to have exemplary figures merely by selection.  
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

At the time of initial selection, **no visual-quality judgment had been made**. WP-003 has since inspected the ten core papers in full-paper context and recorded both effective and weak examples in case notes and VISUAL_QUALITY_ASSESSMENT.md. Selection is not a declaration that any paper has exemplary figures.

## 2. Core set — deep figure and narrative analysis

All ten core PDFs returned `status=available` from Undermind's PDF-link action on 2026-12-30. The actual figure analysis was later performed through the PDF-backed full-text reader and its page-region locators. Signed download URLs are short-lived and are intentionally not stored; raw PDFs and screenshot crops were not archived in GitHub.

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

These papers are retained for selected figure roles or cross-paper comparison. They are not required to receive the same depth of analysis as the core set unless WP-003 finds a specific reason. Two focused contrast cases (SEC-09 and SEC-10) were added in corpus v0.2 after inspection of existing Consensus research threads; the original ten-paper core set is unchanged.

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
| SEC-09 | Hu et al., *Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory* | CVPR 2025 | [10.1109/CVPR52734.2025.01780](https://doi.org/10.1109/CVPR52734.2025.01780) | Recent direct VAD; background-noise problem framing, coupled prediction/reconstruction, dynamic-memory mechanism | Available; PDF-backed figure analysis completed |
| SEC-10 | Li et al., *Towards Visual Discrimination and Reasoning of Real-World Physical Dynamics: Physics-Grounded Anomaly Detection* | CVPR 2025 | [10.1109/CVPR52734.2025.02831](https://doi.org/10.1109/CVPR52734.2025.02831) | Video-based industrial physical-interaction anomaly detection; adjacent contrast for object–interaction–failure narrative and annotation/evaluation design | Available; PDF-backed figure analysis completed; not counted as conventional surveillance VAD |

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

## 7. Figure-access and inspection status

- All ten core papers were analyzed through Undermind's PDF-backed full-text reader; figure/page region locators and relevant captions/body context are recorded in CORE-01–CORE-10 case notes.
- SEC-09 and SEC-10 were also inspected through the PDF-backed full-text reader; focused case notes are stored alongside the core cases.
- The raw PDFs and screenshot crops were not downloaded and archived in GitHub. This is tool-mediated PDF inspection, not a local PDF archive.
- Signed PDF URLs are short-lived and are not stored in the corpus record.
- The visual-quality assessment is descriptive and evidence-based; it is not a universal ranking of paper quality.

## 8. Freeze condition

Version 0.1 froze the original ten-paper core set for WP-003. Version 0.2 preserves that core and adds two bounded secondary contrast cases surfaced by existing Consensus threads. This update does not claim that the expanded set is exhaustive or that selected papers have uniformly strong figures. Reopen only if a core PDF is unusable, a major figure-role/method stratum is missing, a bibliographic error is found, or the user changes scope. Record every change in CORPUS_VERSION.md.
