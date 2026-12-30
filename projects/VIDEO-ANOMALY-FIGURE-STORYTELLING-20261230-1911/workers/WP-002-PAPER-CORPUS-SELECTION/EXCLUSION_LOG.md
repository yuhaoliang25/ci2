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


## 6. Corpus v0.2 supplementary additions and residual leads

The integrated audit found five pre-existing Consensus threads that were absent from the original account inventory. They were inspected as candidate-discovery material, not as figure-storytelling evidence.

| Candidate | v0.2 disposition | Reason |
|---|---|---|
| Hu et al. (2025), *Noise-Resistant Video Anomaly Detection*, CVPR 2025 | Added as SEC-09; focused figure analysis completed | Direct VAD, peer-reviewed CVPR paper, PDF-backed full text available; adds a recent nuisance/background-error and dynamic-memory visual narrative. |
| Li et al. (2025), *Physics-Grounded Anomaly Detection (Phys-AD)*, CVPR 2025 | Added as SEC-10; focused figure analysis completed | Video-based industrial physical-interaction anomaly detection; useful adjacent contrast for object–interaction–outcome and persistent/intermittent failure, but not counted as conventional surveillance VAD. |
| Li et al. (2026), *Mamba-Guided Diffusion for Prediction-Based Industrial VAD* | Deferred | Full text unavailable in the Undermind workspace; not required to close the current first synthesis. |
| Shen et al. (2026), *SETJiP*; Shen et al. (2025), *Inter-patch spatio-temporal relation prediction* | Candidate leads, not selected | Direct VAD and full-text availability reported for both, but no demonstrated visual-storytelling gap currently requires another case. |
| Cao et al., *Context Recovery and Knowledge Retrieval* | Deferred pending metadata resolution | DOI points to 2024 TIP record, while one source labels it 2022; resolve canonical publication year before promotion. |
| Zhou et al. (2025), *Motion and Appearance Guided Patch Diffusion*; Lim & Hur (2026), *CoReVAD* | Unverified candidate leads | Surfaced in Consensus threads but not resolved by the Undermind metadata lookup used for the current corpus. |
| Zhang (2026), *VigilFormer*; Zhang & Wang (2026), *HSM-MAE*; Gandapur & Verdú (2023), *ConvGRU-CNN* | Deferred leads | Recent direct-VAD candidates; access or publication-status/visual-role checks remain incomplete. |

The original ten-paper core set remains unchanged. The v0.2 update adds only SEC-09 and SEC-10 as supplementary contrasts. No candidate is promoted to a visual exemplar on title, venue, or citation count alone.
