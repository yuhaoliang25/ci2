# Candidate Matrix — Provisional VAD Figure-Storytelling Corpus

**Status:** Finalized for the ten-paper core in corpus v0.1; corpus v0.2 adds two supplementary contrast cases.  
**Input:** WP-001 `PAPER_CANDIDATES.md` (original 34-DOI pool plus later Consensus-thread leads; see the v0.2 addendum).  
**Rule:** Potential figure roles below are hypotheses inferred from task/method metadata. They are not judgments of actual figure quality.

## 1. General / surveillance video anomaly detection

| Candidate | Primary class / method family | Potential visual-communication role to verify | Full text | Preliminary corpus priority |
|---|---|---|---|---|
| Hasan et al. (2016), *Learning Temporal Regularity in Video Sequences* | Core VAD; temporal regularity | Early conceptual framing of normal temporal dynamics; sequence/prediction mechanism | Yes | High — historical anchor |
| Liu et al. (2017/2018), *Future Frame Prediction for Anomaly Detection* | Core VAD; future-frame prediction | Clear input → prediction → residual/anomaly logic; temporal qualitative examples | Yes | High — foundational method narrative |
| Sultani et al. (2018), *Real-World Anomaly Detection in Surveillance Videos* | Core VAD; weakly supervised MIL | Dataset scale, video-level labels, temporal localization, weak-supervision explanation | Yes | High — influential problem/dataset/method combination |
| Cheng et al. (2015), *Video Anomaly Detection and Localization Using Hierarchical Feature Representation and Gaussian Process Regression* | Core VAD; hierarchical features / localization | Historical localization pipeline and feature hierarchy | No | Medium — access risk |
| Gong et al. (2019), *Memorizing Normality to Detect Anomaly* | Core VAD; memory-augmented reconstruction | Memory mechanism, normality constraint, reconstruction evidence | Yes | High — influential architecture |
| Nguyen & Meunier (2019), *Anomaly Detection in Video Sequence With Appearance-Motion Correspondence* | Core VAD; appearance-motion correspondence | Complementary appearance/motion streams and correspondence | Yes | High — multi-signal explanation |
| Ramachandra & Jones (2019/2020), *Street Scene* | VAD dataset / benchmark | Dataset composition, annotation, evaluation protocol and scene coverage | Yes | High — benchmark visual narrative |
| Park et al. (2020), *Learning Memory-Guided Normality* | Core VAD; memory-guided normality | Memory diversity, normal-pattern retrieval, ablation logic | Yes | High — strong contrast with MemAE |
| Georgescu et al. (2020/2021), *Anomaly Detection in Video via Self-Supervised and Multi-Task Learning* | Core VAD; self-supervised / multi-task | Proxy-task decomposition and task-to-score integration | Yes | High — multi-component method |
| Cho et al. (2020), *Unsupervised Video Anomaly Detection via Normalizing Flows* | Core VAD; normalizing flows | Probabilistic feature-density pipeline | Yes | Medium — distinct method family |
| Ramachandra et al. (2020), *Learning a Distance Function with a Siamese Network to Localize Anomalies in Videos* | Core VAD; metric learning / localization | Pairwise distance learning and localization visualization | Yes | Medium — localization contrast |
| Cai et al. (2021), *Appearance-Motion Memory Consistency Network* | Core VAD; appearance-motion memory | Dual memory branches, cross-modal consistency, fusion/ablation | Yes | High — multi-branch narrative |
| Liu et al. (2021), *Hybrid Video Anomaly Detection via Memory-Augmented Flow Reconstruction and Flow-Guided Frame Prediction* | Core VAD; hybrid flow reconstruction + prediction | Multi-stage architecture, flow and frame evidence, fusion rationale | Yes | High — complex method diagram |
| Luo et al. (2021), *Future Frame Prediction Network for Video Anomaly Detection* | Core VAD; prediction-based journal paper | Extended prediction pipeline and evaluation story | No | Medium — journal extension; check overlap with Liu17 |
| Doshi & Yılmaz (2022), *Rethinking Video Anomaly Detection — A Continual Learning Approach* | Core VAD; continual learning | Evolving normality and update/forgetting narrative | No | Medium — access risk |
| Doshi & Yılmaz (2023), *Towards Interpretable Video Anomaly Detection* | Core VAD; interpretability | Explanatory/interpretability visuals; especially relevant to visual storytelling | No | High lead — access risk |
| Zhang et al. (2023), *Online Video Anomaly Detection* | Core VAD; online/streaming | Causal pipeline, online inference, latency/streaming story | Yes | Medium |
| Micorek et al. (2024), *MULDE* | Core VAD; multiscale density estimation | Multiscale probabilistic modeling and score aggregation | Yes | High — recent distinct method |
| Liu et al. (2025), *Rethinking Metrics and Benchmarks of Video Anomaly Detection* | VAD evaluation / benchmark | Metric critique, benchmark construction, diagnostic plots | Yes | High — evaluation narrative |
| Rashvand et al. (2026), *From Frames to Events* | VAD evaluation / event localization | Frame-to-event transition, temporal localization and event metrics | Yes | High — event-level evaluation |

## 2. Industrial / process video anomaly detection

| Candidate | Primary class / method family | Potential visual-communication role to verify | Full text | Preliminary corpus priority |
|---|---|---|---|---|
| Wang et al. (2011), *HFR-Video-Based Machinery Surveillance for High-Speed Periodic Operations* | Industrial video anomaly detection; phase-synchronized HFR | High-speed temporal sampling, phase encoding, periodic reference comparison | No | Medium — historically and domain-specific |
| Liu et al. (2024), *IPAD: Industrial Process Anomaly Detection Dataset* | Industrial VAD; dataset + periodicity-aware method | Dataset/device taxonomy, periodicity annotation, industrial method diagram, qualitative results | Yes | High — direct industrial VAD |
| Fathizadan et al. (2024), *Deep Spatio-Temporal Anomaly Detection in Laser Powder Bed Fusion* | Industrial process video anomaly detection | Process imaging, spatiotemporal representation, statistical control charts | No | Medium — access risk / domain contrast |
| Yu et al. (2025), *INFP: Industrial Video Anomaly Detection via Frequency Prioritization* | Industrial VAD; frequency / periodic features | Frequency-domain trajectory filter, feature fusion, industrial temporal cues | Yes | High — recent industrial method |
| Liu et al. (2024), *AMP-Net* | Industrial VAD; appearance-motion prototypes | Prototype learning and appearance-motion feature integration | No | Medium — access risk |
| Okazaki et al. (2026), *Spatio-temporal anomaly detection in automated manufacturing lines* | Industrial VAD; cycle comparison / DTW / motion blobs | Cycle alignment, spatial-temporal localization, real manufacturing case studies | No | High lead — access risk |
| Yuan et al. (2026), *O-VAD: Industrial Video Anomaly Detection through Object-Centric Tracking and Reasoning* | Industrial VAD; object-centric reasoning | Object-centric representation, reasoning chain, anomaly explanation | Yes | High lead — recent preprint; publication status to verify |

## 3. Adjacent task / image-anomaly context — not core VAD

| Candidate | Primary class | Potential visual-communication role to verify | Full text | Disposition |
|---|---|---|---|---|
| Schoonbeek et al. (2023/2024), *IndustReal* | Industrial procedure-step recognition / execution errors | Procedure taxonomy, dataset construction, action/step annotations | Yes | Context only unless WP-002 justifies a specific contrast |
| Moriwaki et al. (2022), *BRIO-TA* | Assembly process action segmentation / anomaly sections | Temporal anomaly taxonomy, segment labels, evaluation metric | No | Context only; access risk |
| Defard et al. (2020), *PaDiM* | Industrial image anomaly detection | Patch-level localization and Gaussian modeling | Yes | Image-anomaly contrast only |
| Artola et al. (2023), *GLAD* | Industrial image anomaly detection | Global-to-local probabilistic modeling | No | Image-anomaly contrast only |
| Kim et al. (2026), *PatchCore for industrial sewing process* | Sewing image/stitch-defect anomaly detection | Fine-grained patch localization and deployment comparison | Yes | Sewing-specific image-anomaly boundary case |

## 4. Surveys / field maps

| Candidate | Class | Potential role | Full text | Disposition |
|---|---|---|---|---|
| Kiran et al. (2018), *An Overview of Deep Learning Based Methods for Unsupervised and Semi-Supervised Anomaly Detection in Videos* | Survey | Historical taxonomy and candidate discovery | Yes | Navigation aid; not a primary figure-analysis case by default |
| Choudhry et al. (2023), *A Comprehensive Survey of Machine Learning Methods for Surveillance Videos Anomaly Detection* | Survey | Updated method taxonomy and missing-paper discovery | Yes | Navigation aid; not a primary figure-analysis case by default |

## 5. Coverage assessment

### Existing candidate strengths

- Foundational and influential VAD methods are represented across temporal regularity, prediction, memory, appearance-motion, self-supervision, and probabilistic modeling.
- Dataset and evaluation candidates are represented, including Street Scene, IPAD, VAD benchmark/metric critiques, and event-level evaluation.
- Industrial VAD is represented by IPAD, INFP, manufacturing-line anomaly localization, LPBF monitoring, and object-centric industrial VAD.
- Interpretability is represented by a promising but currently inaccessible VAD paper.

### Current weaknesses / open decisions

1. The candidate pool is seeded by sewing/process-oriented Undermind workspaces; WP-002 must test whether general surveillance VAD is sufficiently represented.
2. Some candidates are preprints or have uncertain publication status; verify before treating them as peer-reviewed exemplars.
3. Some potentially high-value candidates have no connector-reported full text, limiting figure inspection.
4. No candidate has actual figure access confirmed by this project yet.
5. Potential figure roles are inferred from paper tasks/methods, not from inspected figures. Do not convert these hypotheses into final visual-quality claims.

## 6. Corpus v0.2 update and remaining candidate leads

The original ten-paper core set was selected and frozen as v0.1, then inspected by WP-003. The integrated audit found additional VAD leads in five existing Consensus threads. Two were selected for bounded secondary figure analysis in v0.2:

| Candidate | Classification | Verified source/access | Disposition |
|---|---|---|---|
| Hu et al. (2025), *Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory* | Direct VAD; CVPR 2025 | DOI 10.1109/CVPR52734.2025.01780; Undermind PDF full text available | SEC-09; focused figure/narrative case completed |
| Li et al. (2025), *Towards Visual Discrimination and Reasoning of Real-World Physical Dynamics: Physics-Grounded Anomaly Detection* | Video-based industrial physical-interaction anomaly detection; CVPR 2025 | DOI 10.1109/CVPR52734.2025.02831; Undermind PDF full text available | SEC-10; adjacent contrast case completed; not counted as conventional surveillance VAD |

Other Consensus-thread leads remain deferred until they fill a specific visual-storytelling gap and their identity/access are verified. The candidate inventory is not a systematic, coverage-complete census. Do not reopen the core set solely because additional papers are newer or available.
