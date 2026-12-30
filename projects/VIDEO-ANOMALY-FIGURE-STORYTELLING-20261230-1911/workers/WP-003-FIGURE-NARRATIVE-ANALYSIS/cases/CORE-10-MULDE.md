# CORE-10 — Micorek et al. (2024): MULDE — Multiscale Log-Density Estimation for VAD

**Corpus ID:** CORE-10  
**Full identity:** Jakub Micorek, Horst Possegger, Dominik Narnhofer, Horst Bischof, Marek Koziński, “MULDE: Multiscale Log-Density Estimation via Denoising Score Matching for Video Anomaly Detection,” CVPR 2024.  
**DOI:** https://doi.org/10.1109/CVPR52733.2024.01785  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Mic24`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Main-paper Figures 1–4, Algorithm 1, Tables 1–4; supplementary Table S1, Figure S1, Table S2, Figures S2–S3, Tables S3–S6.  
**Inspection status:** PDF-backed visual inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper proposes multiscale log-density estimation (MULDE) for VAD, using denoising score matching to model normal feature distributions across noise scales. Its visual narrative:

1. **Method overview:** show training/testing, object-centric/frame-centric feature modes, multiscale density modeling, and GMM aggregation (Fig. 1).
2. **Conceptual motivation:** show why negative log-density may be more informative than a score-gradient norm (Fig. 2).
3. **Training procedure:** make the optimization steps explicit in Algorithm 1.
4. **Benchmark evidence:** object-centric and frame-centric comparisons (Tables 1–2).
5. **Regularization:** compare regularization strengths and show a per-video anomaly-score example (Table 3, Fig. 3).
6. **Multiscale/architecture ablations:** compare noise-scale aggregation and network sizes (Fig. 4, Table 4).
7. **Supplement:** expand comparisons, synthetic density intuition, feature-extractor effects, multi-video score traces, localization metrics, and noise-scale count (Tables/Figures S1–S6).

Figures 1–2 are the central conceptual visuals; Tables 1–2 carry benchmark results; Fig. 3 and Tables 3–4 support regularization and architecture claims. The paper does not present a dedicated visual failure-case study.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 2 | How does MULDE turn video features into an anomaly score? | Training/testing pipeline, object- and frame-centric features, multiscale noise-conditioned density estimates, GMM aggregation. | Clear operating modes and train/test flow. Conceptual; does not show feature separability or empirical performance. |
| Fig. 2 | 3 | Why use log-density rather than score-gradient norm? | Four-Gaussian toy mixture with heatmaps for negative log-density and gradient norm at different noise scales; normal/anomalous markers. | Strong conceptual contrast. Synthetic toy example, not evidence that video features behave identically. |
| Algorithm 1 | 5 | What is the actual training procedure? | Numbered steps: sample normal features, draw noise scale, add Gaussian noise, compute model output/gradient, optimize with Adam. | Makes training concrete and reproducible. Algorithm is not a performance result; the objective's empirical validity comes from later tables. |
| Table 1 | 6 | How does MULDE perform on object-centric VAD benchmarks? | Micro/macro AUC on Ped2, Avenue, ShanghaiTech. Micro 99.7/94.3/86.7; macro 99.9/96.1/91.5. | Compact cross-dataset comparison. Some macro scores are not best; baselines use results from cited papers, so feature pipelines/protocols may differ. |
| Table 2 | 7 | Does MULDE also work with frame-centric features? | Micro/macro AUC on ShanghaiTech, UCF-Crime, UBnormal: 81.3/85.9, 78.5/84.9, 72.8/85.5. | Broadens evidence beyond object-centric features. Comparisons depend on selected feature extractors and adapted baselines. |
| Table 3 | 7 | Does clean-feature regularization help, and is one β optimal everywhere? | β=0, 0.01, 0.1, 1.0 across three datasets and micro/macro AUC. Best β differs by dataset. | Makes dataset dependence visible; β=0.1 is chosen as a compromise, not a universal optimum. |
| Fig. 3 | 7 | What does a regularized anomaly score look like on a real video? | Video thumbnails/bounding boxes aligned with frame-indexed score curves for MULDE and β=0; ground-truth interval shaded. | Strong score-to-video connection. One example; score declines before GT interval ends, which authors attribute to normal behavior resuming before annotation ends. This is not a systematic localization study. |
| Fig. 4 | 8 | Does GMM aggregation improve over a single noise scale? | AUC vs noise scale σ for individual scales and GMMs with 1, 3, 5 components. | Visualizes scale trade-off and aggregation benefit. One ShanghaiTech experiment; axis labeled percent while ticks are decimals around 0.70–0.82, a presentation inconsistency. |
| Table 4 | 8 | Which network depth/width is best? | Hidden-layer widths 1,024–8,192 crossed with one to four hidden layers; micro/macro AUC on ShanghaiTech. | Direct architecture grid; best shown configuration is two layers × 4,096 units. One dataset and limited configuration range. |

## 3. Supplementary material

- **Table S1 (p. 11):** Expanded frame-centric benchmark comparison across ShanghaiTech, UCF-Crime, and UBnormal. It adds baseline context, not a new controlled experiment.
- **Figure S1 (p. 12):** Synthetic four-Gaussian mixture, multiscale log-density curves, and density maps at different σ. Extends the intuition of Fig. 2 but remains synthetic.
- **Table S2 (p. 12):** Frame-centric feature-extractor comparisons across Hiera-B/L/H and I3D. Shows feature dependence and speed/discriminability trade-offs; no extractor is best on all datasets/metrics.
- **Figures S2–S3 (p. 13):** Score traces across multiple ShanghaiTech videos, comparing regularized MULDE with β=0. These broaden the single-video example but remain selected score traces, not a failure analysis.
- **Tables S3–S4 (p. 14):** Object-centric feature combinations (pose, deep, velocity) on Avenue and ShanghaiTech. Best micro/macro combinations do not always coincide.
- **Table S5 (p. 14):** Region- and track-based localization metrics (RBDC/TBDC) on Avenue and ShanghaiTech. Adds localization-sensitive evaluation beyond frame-level AUC; pose features are excluded because they cannot be attributed to frame locations.
- **Table S6 (p. 15):** UBnormal performance for L=4,8,16,32,64 noise scales; micro AUC changes only slightly (72.16 to 72.99), supporting low sensitivity to L in this setup.

## 4. Paper-level narrative assessment

### What works

- **The method overview makes both feature modes explicit:** Fig. 1 shows object-centric and frame-centric operation and the train/test pipeline.
- **The conceptual motivation is visual rather than purely mathematical:** Fig. 2 demonstrates the gradient-norm issue on a simple distribution.
- **Algorithm 1 bridges equations and implementation:** it gives the actual sequence of training steps.
- **Benchmark tables separate object-centric and frame-centric evaluation:** this helps the reader understand different feature settings.
- **Regularization is supported by both a table and a real-video score example:** Table 3 gives aggregate behavior; Fig. 3 connects scores to frames.
- **The supplement adds localization metrics:** RBDC/TBDC provide evidence beyond frame-level AUC.

### What is weak or risky

- **Figure 2 is synthetic:** the toy distribution illustrates the idea but cannot prove that real video features separate similarly.
- **Tables 1–2 rely partly on results from prior papers:** differences may include feature extraction or protocol differences.
- **Figure 3 is a selected example with a temporal-boundary ambiguity:** the authors interpret the score drop before GT ends as normal behavior resuming, but this is not independently validated.
- **Figure 4 has an axis-label/scale issue:** the axis says AUC-ROC (%) while plotted ticks are decimals; the unit should be explicit.
- **Table 3 shows dataset-dependent regularization:** β=0.1 is a compromise, not the optimum everywhere.
- **The paper lacks a dedicated failure-case visualization:** limitations are textual, and the main qualitative example is interpreted as a success/annotation issue rather than a failure.
- **Localization evidence is partly relegated to the supplement:** main-paper visuals emphasize AUC; the supplement adds region/track metrics.

## 5. Transferable lessons

1. **Use a method overview to explain operational modes and data flow, not to claim performance.**
2. **A synthetic conceptual figure can explain a mathematical distinction, but it must be labeled as intuition and followed by real-data evidence.**
3. **Algorithm blocks can bridge objective equations and implementation steps.**
4. **Separate benchmark tables by feature regime when the input representation changes the task.**
5. **Show regularization sensitivity across datasets rather than reporting only the chosen hyperparameter.**
6. **Pair a score trace with video thumbnails and ground truth, but explicitly discuss boundary mismatches.**
7. **Check axis units carefully: decimals, percentages, and percentage-point changes must not be mixed.**
8. **If localization is important, include region/track metrics in the main paper or make the supplementary location easy to find.**
9. **Include failure cases and label uncertainty; a score trace that does not align with ground truth should be investigated rather than explained away without independent evidence.**

## 6. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 2 | [REGION: page=2, bbox=69,60,445,912] |
| Fig. 2 | 3 | [REGION: page=3, bbox=72,481,414,913] |
| Algorithm 1 | 5 | [REGION: page=5, bbox=69,483,456,912] |
| Table 1 | 6 | [REGION: page=6, bbox=69,482,376,915] |
| Table 2 | 7 | [REGION: page=7, bbox=71,61,351,489] |
| Table 3 | 7 | [REGION: page=7, bbox=69,480,258,915] |
| Fig. 3 | 7 | [REGION: page=7, bbox=237,484,711,918] |
| Fig. 4 | 8 | [REGION: page=8, bbox=71,59,284,492] |
| Table 4 | 8 | [REGION: page=8, bbox=259,59,473,491] |
| Table S1 | 11 | [REGION: page=11, bbox=159,484,546,911] |
| Fig. S1 | 12 | [REGION: page=12, bbox=0,0,1000,1000] |
| Table S2 | 12 | [REGION: page=12, bbox=0,0,1000,1000] |
| Figs. S2–S3 | 13 | [REGION: page=13, bbox=0,0,1000,1000] |
| Tables S3–S5 | 14 | [REGION: page=14, bbox=0,0,1000,1000] |
| Table S6 | 15 | [REGION: page=15, bbox=0,0,1000,1000] |

## 7. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the source PDF is not stored in the repository.
- Supplementary graphics are summarized by role, not all analyzed panel-by-panel.
- The paper has no dedicated visual failure-case study.
- Figure 2 is a synthetic example, not real-video evidence.
- Figure 3's score/ground-truth mismatch is interpreted by the authors but not independently tested.
- Figure 4's axis label mixes percentage language with decimal ticks.
- Benchmark comparisons partly reuse prior-paper results and may not be controlled for feature extractor/protocol.
- The most explicit region/track localization results are in the supplement.

## 8. Case conclusion

MULDE is a strong recent method paper for studying how mathematical modeling is translated into visual explanation. Figure 1 gives the operational overview; Figure 2 motivates the choice of density over gradient norm; Algorithm 1 makes training concrete; Tables 1–4 provide benchmark and ablation evidence. Its strongest visual lesson is to pair conceptual mathematical illustrations with real benchmark evidence and explicit ablations. Its weaknesses are a synthetic-only conceptual example, a main-paper localization gap, an ambiguous axis unit, and the lack of a dedicated failure analysis.
