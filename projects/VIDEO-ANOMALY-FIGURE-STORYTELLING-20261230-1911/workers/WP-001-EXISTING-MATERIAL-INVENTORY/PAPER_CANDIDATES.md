# Paper Candidate Inventory

**Project:** VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911  
**Source workspace:** [Undermind — Industrial Video Anomaly Detection](https://app.undermind.ai/projects/5613cb92-d47d-4756-b571-a90a56ae44c7)  
**Inventory status:** Candidate-discovery ledger. The original 34-DOI pool was used by WP-002 to select corpus v0.1; additional leads from five existing Consensus threads are appended below and are not yet a fully deduplicated expansion of that original count.  
**Important boundary:** “Full text ✓” means Undermind reports that full text is available. It does not mean the actual figures, captions, or body-text figure references have been inspected.

## 1. Candidate groups

### A. Core video anomaly detection / temporal modeling

| Candidate | Bibliographic identity | DOI / stable source | Full text | Why retain as candidate |
|---|---|---|---|---|
| Liu et al. (2017/2018), *Future Frame Prediction for Anomaly Detection — A New Baseline* | Wen Liu, Wei-Xin Luo, Dong-Ze Lian, Sheng-Hua Gao; CVPR 2018 | [10.48550/arXiv.1712.09867](https://doi.org/10.48550/arXiv.1712.09867) | Yes | Influential prediction-based VAD; likely useful for method overview, prediction pipeline, and qualitative evidence figures |
| Gong et al. (2019), *Memorizing Normality to Detect Anomaly: Memory-Augmented Deep Autoencoder for Unsupervised Anomaly Detection* | Dong Gong et al.; ICCV 2019 | [10.1109/ICCV.2019.00179](https://doi.org/10.1109/ICCV.2019.00179) | Yes | Influential memory-augmented reconstruction VAD; strong candidate for architecture and conceptual-mechanism visualization |
| Park et al. (2020), *Learning Memory-Guided Normality for Anomaly Detection* | Hyunjong Park, Jongyoun Noh, B. Ham; CVPR 2020 | [10.48550/arXiv.2003.13228](https://doi.org/10.48550/arXiv.2003.13228) | Yes | Memory-guided normality and feature diversity; useful contrast with reconstruction and memory designs |
| Georgescu et al. (2020/2021), *Anomaly Detection in Video via Self-Supervised and Multi-Task Learning* | Mariana-Iuliana Georgescu et al.; CVPR 2021 | [10.1109/CVPR46437.2021.01255](https://doi.org/10.1109/CVPR46437.2021.01255) | Yes | Multi-task / self-supervised VAD; likely rich task-to-architecture visual explanation |
| Micorek et al. (2024), *MULDE: Multiscale Log-Density Estimation via Denoising Score Matching for Video Anomaly Detection* | Jakub Micorek, Horst Possegger, Dominik Narnhofer, H. Bischof, M. Koziński; CVPR 2024 | [10.1109/CVPR52733.2024.01785](https://doi.org/10.1109/CVPR52733.2024.01785) | Yes | Recent density-estimation VAD; useful for visualizing multiscale probabilistic modeling and evaluation |
| Rashvand et al. (2026), *From Frames to Events: Rethinking Evaluation in Human-Centric Video Anomaly Detection* | Narges Rashvand et al.; arXiv 2026 | [10.48550/arXiv.2604.09327](https://doi.org/10.48550/arXiv.2604.09327) | Yes | Event-level evaluation and temporal localization; candidate for visual communication of evaluation critique and metrics |

### B. Industrial / process-video anomaly detection

| Candidate | Bibliographic identity | DOI / stable source | Full text | Why retain as candidate |
|---|---|---|---|---|
| Liu et al. (2024), *IPAD: Industrial Process Anomaly Detection Dataset* | Jin-Fan Liu et al.; IEEE TCSVT 2024 | [10.1109/TCSVT.2024.3465517](https://doi.org/10.1109/TCSVT.2024.3465517) | Yes | Direct industrial VAD benchmark and periodicity-aware method; candidate for dataset, annotation, method, and result figures |
| Yu et al. (2025), *INFP: INdustrial Video Anomaly Detection via Frequency Prioritization* | Qianzi Yu, Kai Zhu, Yang Cao, Yu Kang; IJCAI 2025 | [10.24963/ijcai.2025/256](https://doi.org/10.24963/ijcai.2025/256) | Yes | Recent industrial VAD architecture emphasizing periodic/frequency features and local moving regions |
| Okazaki et al. (2026), *A spatio-temporal anomaly detection system to support understanding of abnormal phenomena in automated manufacturing lines* | Sho Okazaki et al.; Computers & Industrial Engineering 2026 | [10.1016/j.compind.2026.104481](https://doi.org/10.1016/j.compind.2026.104481) | No | Highly relevant manufacturing-cycle anomaly localization; useful candidate if full text/figures can be obtained |
| Fathizadan et al. (2024), *Deep Spatio-Temporal Anomaly Detection in Laser Powder Bed Fusion* | Sepehr Fathizadan, F. Ju, Yan Lu, Zhuo Yang; IEEE TASE 2024 | [10.1109/TASE.2023.3309927](https://doi.org/10.1109/TASE.2023.3309927) | No | Industrial spatiotemporal anomaly detection outside surveillance; useful domain-transfer and process-evidence contrast |
| Schoonbeek et al. (2023/2024), *IndustReal: A Dataset for Procedure Step Recognition Handling Execution Errors in Egocentric Videos in an Industrial-Like Setting* | Tim J. Schoonbeek, T. Houben, Hans Onvlee, P. D. de With, F. W. van der Sommen; WACV 2024 | [10.1109/WACV57701.2024.00431](https://doi.org/10.1109/WACV57701.2024.00431) | Yes | Procedural execution errors and dataset design; candidate for task definition, error taxonomy, and data visualizations |
| Moriwaki et al. (2022), *The BRIO-TA Dataset: Understanding Anomalous Assembly Process in Manufacturing* | Kosuke Moriwaki, Gaku Nakano, Tetsuo Inoshita; ICIP 2022 | [10.1109/ICIP46576.2022.9897369](https://doi.org/10.1109/ICIP46576.2022.9897369) | No | Assembly-process anomaly dataset with omissions and abnormal durations; useful for temporal event framing and annotation figures |

### C. Adjacent industrial image-anomaly papers — contrast only

| Candidate | Bibliographic identity | DOI / stable source | Full text | Why retain as contrast |
|---|---|---|---|---|
| Defard et al. (2020), *PaDiM: a Patch Distribution Modeling Framework for Anomaly Detection and Localization* | Thomas Defard, Aleksandr Setkov, Angélique Loesch, Romaric Audigier; ICPR Workshops 2020 | [10.48550/arXiv.2011.08785](https://doi.org/10.48550/arXiv.2011.08785) | Yes | Image anomaly detection rather than VAD; useful only to contrast image-level localization visual grammar |
| Artola et al. (2023), *GLAD: A Global-to-Local Anomaly Detector* | Aitor Artola, Yannis Kolodziej, J. Morel, T. Ehret; WACV 2023 | [10.1109/WACV56688.2023.00546](https://doi.org/10.1109/WACV56688.2023.00546) | No | Industrial image anomaly detection; potential contrast for global-to-local architecture diagrams |
| Kim et al. (2026), *An efficient anomaly detection method for the industrial sewing process using PatchCore and fine-tuned ResNet* | Jun-Won Kim, Jong-Heon Woo, Woo-Kyun Jung, Hyungjung Kim; Scientific Reports 2026 | [10.1038/s41598-026-73203-5](https://doi.org/10.1038/s41598-026-73203-5) | Yes | Direct sewing inspection but image/stitch-defect oriented, not video anomaly detection; retain only as a boundary case, not a core VAD exemplar |

### D. Additional industrial-cycle prior art

| Candidate | Bibliographic identity | DOI / stable source | Full text | Why retain as candidate |
|---|---|---|---|---|
| Wang et al. (2011), *HFR-Video-Based Machinery Surveillance for High-Speed Periodic Operations* | Yaodong Wang, T. Takaki, I. Ishii; Journal of System Design and Dynamics 2011 | [10.1299/JSDD.5.1310](https://doi.org/10.1299/JSDD.5.1310) | No | Direct sewing-machine periodic-operation video monitoring; useful historical industrial visual exemplar, although not a modern general VAD paper |

## 2. Candidate interpretation

- The first two groups are the primary pool for WP-002.
- The third group must remain explicitly labeled **image anomaly / contrast**, not silently counted as VAD.
- The fourth group is process-specific historical context; its value is domain relevance rather than influence in the general VAD field.
- Citation counts and venue are discovery signals only. No candidate is selected because it is highly cited or visually attractive.
- The corpus should include papers with different visual communication jobs: task/problem framing, dataset construction, method mechanism, temporal modeling, localization, qualitative results, quantitative evaluation, ablation, and limitations.

## 3. Current inspection state

| Inspection dimension | Status |
|---|---|
| Bibliographic identity / DOI | Retrieved for the candidates above from Undermind reference records |
| Abstract / metadata | Retrieved |
| Full-text availability | Recorded as returned by Undermind |
| Actual paper PDF opened by this project | Not yet established for any candidate |
| Actual figure images/pages inspected | None |
| Captions and figure-referenced body text inspected | None |
| Paper-level figure sequence reconstructed | None |
| Figure-quality judgment | None; deferred to WP-003 |

## 4. Provenance

Candidates were surfaced by the Undermind workspace `5613cb92-d47d-4756-b571-a90a56ae44c7`, chiefly:
- `09-sewing-video-anomaly-detection/Sewing execution video anomaly detection methods`
- `01-industrial-temporal-anomalies/Industrial temporal anomalies beyond appearance`
- `04-methods-and-evaluation/Latent-state-conditioned visual anomaly detection`

The same cite keys recur in multiple searches within this workspace; use the cite key together with this workspace ID, not as a global identifier. Cross-workspace duplicates must be reconciled by DOI/title in WP-002.


### E. Additional VAD candidates found by searching the existing workspace library

The following were surfaced by two semantic searches of the already-existing Undermind workspace library (`search_type=library`). These were not global literature searches and did not create new deep searches.

| Candidate | Bibliographic identity | DOI / stable source | Full text | Why retain as candidate |
|---|---|---|---|---|
| Hasan et al. (2016), *Learning Temporal Regularity in Video Sequences* | Mahmudul Hasan et al.; CVPR 2016 | [10.1109/CVPR.2016.86](https://doi.org/10.1109/CVPR.2016.86) | Yes | Foundational temporal-regularity VAD; useful for early problem/method framing and temporal representation |
| Sultani et al. (2018), *Real-World Anomaly Detection in Surveillance Videos* | Waqas Sultani, Chen Chen, M. Shah; CVPR 2018 | [10.48550/arXiv.1801.04264](https://doi.org/10.48550/arXiv.1801.04264) | Yes | Influential weakly supervised large-scale VAD; useful for dataset, MIL formulation, and result storytelling |
| Ramachandra & Jones (2019/2020), *Street Scene: A New Dataset and Evaluation Protocol for Video Anomaly Detection* | B. Ramachandra, Michael J. Jones; WACV 2020 | [10.1109/WACV45572.2020.9093457](https://doi.org/10.1109/WACV45572.2020.9093457) | Yes | Dataset and evaluation-protocol paper; strong candidate for visualizing dataset coverage, annotations, and evaluation design |
| Nguyen & Meunier (2019), *Anomaly Detection in Video Sequence With Appearance-Motion Correspondence* | Trong-Nguyen Nguyen, J. Meunier; ICCV 2019 | [10.1109/ICCV.2019.00136](https://doi.org/10.1109/ICCV.2019.00136) | Yes | Appearance-motion correspondence; useful method-diagram and qualitative-comparison candidate |
| Cai et al. (2021), *Appearance-Motion Memory Consistency Network for Video Anomaly Detection* | Rui-Chu Cai et al.; AAAI 2021 | [10.1609/aaai.v35i2.16177](https://doi.org/10.1609/aaai.v35i2.16177) | Yes | Appearance/motion dual memory and consistency; potential multi-branch visual explanation |
| Liu et al. (2021), *A Hybrid Video Anomaly Detection Framework via Memory-Augmented Flow Reconstruction and Flow-Guided Frame Prediction* | Zhian Liu et al.; ICCV 2021 | [10.1109/ICCV48922.2021.01333](https://doi.org/10.1109/ICCV48922.2021.01333) | Yes | Hybrid flow reconstruction and frame prediction; likely useful for complex architecture and ablation visualizations |
| Cho et al. (2020), *Unsupervised Video Anomaly Detection via Normalizing Flows with Implicit Latent Features* | Myeongah Cho et al.; Pattern Recognition | [10.1016/j.patcog.2022.108703](https://doi.org/10.1016/j.patcog.2022.108703) | Yes | Normalizing-flow approach; adds a distinct probabilistic modeling family |
| Doshi & Yılmaz (2023), *Towards Interpretable Video Anomaly Detection* | Keval Doshi, Yasin Yılmaz; WACV 2023 | [10.1109/WACV56688.2023.00268](https://doi.org/10.1109/WACV56688.2023.00268) | No | Explicit interpretability direction; especially relevant to explanatory visual communication, but full text currently unavailable |
| Doshi & Yılmaz (2022), *Rethinking Video Anomaly Detection — A Continual Learning Approach* | Keval Doshi, Yasin Yılmaz; WACV 2022 | [10.1109/WACV51458.2022.00309](https://doi.org/10.1109/WACV51458.2022.00309) | No | Continual-learning perspective; possible contrasting narrative of evolving normality |
| Cheng et al. (2015), *Video Anomaly Detection and Localization Using Hierarchical Feature Representation and Gaussian Process Regression* | Kai-wen Cheng, Yie-Tarng Chen, Wen-Hsien Fang; CVPR 2015 | [10.1109/CVPR.2015.7298909](https://doi.org/10.1109/CVPR.2015.7298909) | No | Early localization-oriented VAD; useful historical contrast if figure access can be obtained |
| Luo et al. (2021), *Future Frame Prediction Network for Video Anomaly Detection* | Wei-Xin Luo et al.; IEEE TPAMI 2021 | [10.1109/TPAMI.2021.3129349](https://doi.org/10.1109/TPAMI.2021.3129349) | No | Journal extension of prediction-based VAD; potential method/evaluation figures, pending full text |
| Liu et al. (2024), *AMP-Net: Appearance-Motion Prototype Network Assisted Automatic Video Anomaly Detection System* | Y. Liu et al.; IEEE TII 2024 | [10.1109/TII.2023.3298476](https://doi.org/10.1109/TII.2023.3298476) | No | Industrial VAD and appearance-motion prototypes; useful industrial method candidate, pending full text |



### F. Survey, interpretability, and recent industrial VAD leads

| Candidate | Bibliographic identity | DOI / stable source | Full text | Why retain as candidate |
|---|---|---|---|---|
| Kiran et al. (2018), *An Overview of Deep Learning Based Methods for Unsupervised and Semi-Supervised Anomaly Detection in Videos* | B. R. Kiran, Dilip Mathew Thomas, Ranjith Parakkal; arXiv 2018 | [10.48550/arXiv.1801.03149](https://doi.org/10.48550/arXiv.1801.03149) | Yes | Broad review; useful for field taxonomy and historical coverage, but not a substitute for primary-paper figure analysis |
| Choudhry et al. (2023), *A Comprehensive Survey of Machine Learning Methods for Surveillance Videos Anomaly Detection* | Nomica Choudhry et al.; IEEE Access 2023 | [10.1109/ACCESS.2023.3321800](https://doi.org/10.1109/ACCESS.2023.3321800) | Yes | Recent surveillance VAD survey; may reveal missing representative methods and datasets |
| Zhang et al. (2023), *Online Video Anomaly Detection* | Yuxing Zhang et al.; Sensors 2023 | [10.3390/s23177442](https://doi.org/10.3390/s23177442) | Yes | Online/streaming VAD; useful for causal/real-time visual narrative and temporal pipeline design |
| Yuan et al. (2026), *O-VAD: Industrial Video Anomaly Detection through Object-Centric Tracking and Reasoning* | Mei Yuan et al.; arXiv 2026 | [10.48550/arXiv.2607.18142](https://doi.org/10.48550/arXiv.2607.18142) | Yes | Recent object-centric industrial VAD; candidate for reasoning/interpretability and industrial visual explanation |

The library search also surfaced several lower-confidence, weakly indexed, or metadata-incomplete papers. They remain leads only until WP-002 verifies publication identity, venue, and task fit; they are not promoted into the core candidate set on the basis of search rank.


### G. Additional dataset, localization, and online-detection leads

| Candidate | Bibliographic identity | DOI / stable source | Full text | Why retain as candidate |
|---|---|---|---|---|
| Ramachandra et al. (2020), *Learning a Distance Function with a Siamese Network to Localize Anomalies in Videos* | B. Ramachandra, Michael J. Jones, Ranga Raju Vatsavai; WACV 2020 | [10.1109/WACV45572.2020.9093417](https://doi.org/10.1109/WACV45572.2020.9093417) | Yes | Localization-oriented VAD; useful for visualizing distance learning and spatial anomaly evidence |
| Liu et al. (2025), *Rethinking Metrics and Benchmarks of Video Anomaly Detection* | Zi-Hao Liu et al.; arXiv 2025 | [10.48550/arXiv.2505.19022](https://doi.org/10.48550/arXiv.2505.19022) | Yes | Benchmark/metric critique; potential strong example for evaluation plots, annotation design, and methodological argument |

These entries overlap with the survey/interpretability group where appropriate; DOI is the deduplication key. They remain candidates, not selected exemplars.


### H. Additional VAD leads from five existing Consensus research threads

These are existing research-thread references, not results of new searches launched for this project. The five threads are sewing/process-focused and do not directly study figure storytelling. Their VAD citations are useful as supplementary candidate leads only. The original “34 unique DOI entries” count above describes the pre-Consensus-thread inventory; do not treat it as the merged count below without a new DOI deduplication pass.

| Candidate | Bibliographic identity / DOI | Source and access state | Relevance / disposition |
|---|---|---|---|
| Li et al. (2025), *Towards Visual Discrimination and Reasoning of Real-World Physical Dynamics: Physics-Grounded Anomaly Detection* | CVPR 2025; DOI 10.1109/CVPR52734.2025.02831 | Consensus thread Dpsg2; Undermind key Li25d; PDF full text available | Video-based industrial physical-interaction anomaly detection. Useful adjacent contrast for object–interaction–failure framing, dataset construction, and explanation evaluation; not silently counted as conventional surveillance VAD. Selected for focused secondary figure analysis. |
| Hu et al. (2025), *Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory* | CVPR 2025; DOI 10.1109/CVPR52734.2025.01780 | Consensus threads Dpsg2 / 0UB; Undermind key Hu25; PDF full text available | Direct VAD; recent noise-robust prediction/reconstruction and dynamic-memory method. Selected for focused secondary figure analysis. |
| Li et al. (2026), *Mamba-Guided Diffusion for Prediction-Based Industrial Video Anomaly Detection* | ICAC 2026; DOI 10.1109/ICAC70325.2026.11712289 | Consensus thread Dpsg2; Undermind key Li26; full text unavailable | Direct industrial VAD lead; defer until figure/PDF access is available. |
| Shen et al. (2026), *SETJiP: Spatial and Extra Temporal Jigsaw Puzzles for Video Anomaly Detection* | Sensors 2026; DOI 10.3390/s26092889 | Consensus thread Dpsg2; Undermind key She26c; PDF full text available | Direct VAD; possible temporal/spatial proxy-task visual narrative. Not selected for current focused cases. |
| Shen et al. (2025), *Inter-patch spatio-temporal relation prediction for video anomaly detection* | Signal, Image and Video Processing; DOI 10.1007/s11760-025-04156-x | Consensus thread IEdu; Undermind key She25e; PDF full text available | Direct VAD; possible patch-relation and temporal-dependency diagram. Candidate lead only. |
| Cao et al., *Context Recovery and Knowledge Retrieval: A Novel Two-Stream Framework for Video Anomaly Detection* | IEEE Transactions on Image Processing; DOI 10.1109/TIP.2024.3372466 | Consensus threads IEdu / 0UB; Undermind key Cao22; full text available | Direct VAD, two-stream context/knowledge framework. Metadata year is inconsistent across records (2022 vs 2024); verify the canonical publication year before formal citation or corpus promotion. |
| Zhang (2026), *VigilFormer: Deformable Attention for Video Anomaly Detection with Causal Risk Inference* | arXiv 2026; DOI 10.48550/arXiv.2606.14724 | Consensus thread IEdu; Undermind key Zha26ay; full text available | Recent preprint; direct VAD candidate for causal-risk / deformable-attention visual explanation. Keep preprint status explicit. |
| Zhang & Wang (2026), *HSM-MAE: Hilbert-SSM Memory Autoencoder for Real-Time Video Anomaly Detection* | IET Image Processing; DOI 10.1049/ipr2.70369 | Consensus thread 0UB; Undermind key Zha26ap; full text unavailable | Direct VAD lead; defer pending figure/PDF access. |
| Gandapur & Verdú (2023), *ConvGRU-CNN: Spatiotemporal Deep Learning for Real-World Anomaly Detection in Video Surveillance System* | International Journal of Interactive Multimedia and Artificial Intelligence; DOI 10.9781/ijimai.2023.05.006 | Consensus thread 0UB; Undermind key Gan23c; full text unavailable | Direct VAD lead; lower-priority until access and figure quality can be assessed. |
| Zhou et al. (2025), *Video Anomaly Detection with Motion and Appearance Guided Patch Diffusion Model* | AAAI 2025; DOI 10.1609/aaai.v39i10.33169 | Consensus threads IEdu / 0UB; Consensus citation record; not resolved by Undermind metadata lookup | Direct VAD candidate lead; bibliographic/figure access needs independent verification before promotion. |
| Lim & Hur (2026), *CoReVAD: A Contextual Reasoning Framework for Training-Free Video Anomaly Detection* | LNCS 2026; DOI 10.1007/978-3-032-31404-8_28 | Consensus thread 9sZM; Consensus citation record; not resolved by Undermind metadata lookup | Direct VAD candidate lead; bibliographic/figure access needs independent verification before promotion. |

**Selection note:** Hu25 and Li25d were chosen for bounded secondary analysis because they are peer-reviewed CVPR 2025 papers with accessible PDF-backed full text and offer complementary visual-storytelling roles. The other leads remain candidates, not evidence-backed figure exemplars. Do not reopen the ten-paper core solely because these newer leads exist.
