# Exclusion and Deferral Log — WP-002

**Corpus basis:** Version 0.1 candidate matrix and paper corpus.  
**Rule:** Exclusion means not selected for the current figure-analysis corpus, not a judgment that the paper is unimportant. Reconsider only if a concrete coverage gap or new access evidence appears.

## 1. Deferred high-value papers (access-limited)

| Candidate | Reason for deferral | What would justify reopening |
|---|---|---|
| Doshi & Yılmaz (2023), *Towards Interpretable Video Anomaly Detection* | Directly relevant to interpretability/visual explanation, but Undermind reports no full text and no PDF link was verified | Obtain publisher/open-access PDF or inspect a legally accessible author copy |
| Okazaki et al. (2026), *A spatio-temporal anomaly detection system to support understanding of abnormal phenomena in automated manufacturing lines* | Strong industrial VAD/cycle-localization candidate, but no full text/PDF link returned by Undermind | Obtain publisher or author manuscript with figures |
| Wang et al. (2011), *HFR-Video-Based Machinery Surveillance for High-Speed Periodic Operations* | Historically and domain-relevant, but no full text/PDF link returned | Obtain full paper or reliable figure/caption access |
| Fathizadan et al. (2024), *Deep Spatio-Temporal Anomaly Detection in Laser Powder Bed Fusion* | Industrial sequence-anomaly case, but no full text/PDF link returned; less central than IPAD/INFP | Obtain full text and confirm its figures add a distinct visual lesson |
| Liu et al. (2024), *AMP-Net* | Industrial VAD and appearance-motion prototype method, but no full text/PDF link returned | Obtain full text and establish unique method/figure role |
| Luo et al. (2021), *Future Frame Prediction Network for Video Anomaly Detection* | Journal extension of the already selected Liu et al. prediction paper; no full text/PDF link returned | Reopen only if journal extension contains a materially different visual narrative or evidence |
| Doshi & Yılmaz (2022), *Rethinking Video Anomaly Detection — A Continual Learning Approach* | Interesting normality-drift/continual-learning perspective, but no full text/PDF link returned | Obtain full text and establish a distinct role not covered by core papers |

## 2. Adjacent-task context — excluded from core VAD count

| Candidate | Why not core VAD | Allowed use |
|---|---|---|
| Defard et al. (2020), PaDiM | Image anomaly detection/localization, not video anomaly detection | Contrast image-level localization with temporal/event reasoning |
| Artola et al. (2023), GLAD | Industrial image anomaly detection, not video anomaly detection | Contrast global-to-local visual encoding |
| Kim et al. (2026), sewing PatchCore | Still-image stitch-defect inspection; no video event reasoning | Sewing-specific boundary case for image vs video anomaly |
| Schoonbeek et al. (2024), IndustReal | Procedural step recognition and execution-error detection, not standard VAD | Context for temporal error taxonomy and dataset/annotation visuals |
| Moriwaki et al. (2022), BRIO-TA | Assembly action segmentation and anomaly-section evaluation; adjacent to VAD but different task framing | Context for temporal segment annotations and event definitions |

## 3. Survey papers — navigation only

| Candidate | Reason not a primary case by default |
|---|---|
| Kiran et al. (2018) | Survey; useful for historical taxonomy and locating primary papers |
| Choudhry et al. (2023) | Survey; useful for contemporary method coverage and candidate discovery |

Surveys may be analyzed as visual artifacts only if WP-003 explicitly selects a survey-figure comparison question. They do not substitute for inspecting primary VAD papers.

## 4. Candidates not selected for core despite accessible full text

- Park et al. (2020), *Learning Memory-Guided Normality*: retained as secondary contrast to MemAE; its memory-guided normality story is useful but overlaps the core memory family.
- Nguyen & Meunier (2019), *Appearance-Motion Correspondence*: retained as secondary contrast to the core self-supervised/hybrid multi-signal papers.
- Cai et al. (2021), *Appearance-Motion Memory Consistency*: retained as secondary contrast; useful multi-branch architecture example.
- Cho et al. (2020), *Normalizing Flows*: retained as secondary contrast to the core density-estimation paper.
- Zhang et al. (2023), *Online Video Anomaly Detection*: retained as secondary streaming/online contrast.
- Liu et al. (2025) and Rashvand et al. (2026): retained as secondary evaluation/metrics papers because both are preprints and the core set already contains a peer-reviewed dataset/benchmark paper. Their recent event-level evaluation contributions may warrant deeper analysis.
- Yuan et al. (2026), *O-VAD*: retained as a recent industrial/object-centric preprint, not core until its contribution and publication status are independently assessed.

## 5. Decision safeguards

- No candidate was excluded because its figures were judged poor; no actual figure has yet been inspected.
- No candidate was promoted because its figures were presumed beautiful.
- Citation count, venue, and recency were not used as stand-alone selection criteria.
- If a deferred candidate becomes accessible and fills a unique figure-role or method/domain gap, update the corpus version and record the reason.
