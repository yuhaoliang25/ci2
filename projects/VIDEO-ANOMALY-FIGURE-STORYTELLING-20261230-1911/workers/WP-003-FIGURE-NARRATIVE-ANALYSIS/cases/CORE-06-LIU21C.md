# CORE-06 — Liu et al. (2021): Hybrid Flow Reconstruction and Flow-Guided Frame Prediction

**Corpus ID:** CORE-06  
**Full identity:** Zhian Liu, Yongwei Nie, Chengjiang Long, Qing Zhang, Guiqing Li, “A Hybrid Video Anomaly Detection Framework via Memory-Augmented Flow Reconstruction and Flow-Guided Frame Prediction,” ICCV 2021.  
**DOI:** https://doi.org/10.1109/ICCV48922.2021.01333  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Liu21c`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Main-paper Figures 1–7 and Tables 1–2; appendix Figure 8, Table 3, Figures 9–11.  
**Inspection status:** PDF-backed visual inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper argues that optical-flow reconstruction and future-frame prediction are complementary cues for video anomaly detection. Its hybrid HF²-VAD framework reconstructs optical flow with a memory-augmented autoencoder and uses the reconstructed flows to condition a CVAE future-frame predictor. The visual narrative:

1. **Motivation:** one video example compares flow reconstruction, prediction conditioned on original flow, and the proposed hybrid (Fig. 1).
2. **System overview:** reconstructed flow conditions future-frame prediction (Fig. 2).
3. **Architecture rationale:** multilevel memory and skip connections are introduced (Fig. 3), then tested on a toy MNIST task (Fig. 4).
4. **Benchmark evidence:** AUC comparison across three datasets (Table 1).
5. **Qualitative temporal/spatial evidence:** score traces and frame examples (Fig. 5); predicted frames and error maps (Fig. 6).
6. **Component evidence:** flow reconstruction and CVAE prediction ablation on Ped2 (Table 2).
7. **Failure case:** distance/depth-related weakness in a running-person example (Fig. 7).
8. **Appendix detail:** detailed flow-reconstruction and CVAE architectures, additional score examples, number of reconstructed flows, and flow/frame qualitative comparisons (Fig. 8, Table 3, Figs. 9–11).

The main technical claim depends on the dependency between flow reconstruction and frame prediction. Figure 2 is therefore the central explanatory graphic; Tables 1–2 provide the principal aggregate and ablation evidence.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 | Does combining flow reconstruction and frame prediction improve anomaly detection over either cue alone? | Sampled frames above a score-vs-time plot with ground-truth intervals and three traces: flow reconstruction, frame prediction using original flows, proposed hybrid. Per-video AUROCs 99.66%, 96.24%, 99.90%. | Strong motivating example with aligned traces. One selected video; the per-video AUROC is not the benchmark average. |
| Fig. 2 | 3 | How does reconstructed flow condition future-frame prediction? | Left-to-right pipeline: ML-MemAE-SC reconstructs optical-flow STCs; reconstructed flow feeds a CVAE. Flow encoder estimates conditional prior; frames+reconstructed flow encoder estimates posterior; latent sampling, KL term, skip connections, decoder produce next frame. | Main architecture figure; exposes the coupling of motion and appearance. Does not show all loss weights or score normalization; body text is needed for the full score equation. |
| Fig. 3 | 4 | Why use multilevel memory and skip connections, and which skip is avoided? | Three AE variants: bottleneck memory, multilevel memories, and multilevel memories plus skips; outermost skip is crossed out. | Compact design rationale. No performance evidence; the exact benefit is tested only later and through toy/video results. |
| Fig. 4 | 5 | Which memory/skip configuration best preserves normal digits while filtering abnormal inputs? | Six MNIST AE variants, each with architecture sketch and reconstructions of normal “2” and abnormal digits. | Makes the normality constraint tangible. Small toy dataset and selected reconstructions; not a video result. |
| Table 1 | 6 | How does HF²-VAD compare across three video benchmarks and internal variants? | AUROC on Ped2, Avenue, ShanghaiTech; rows for reconstruction, prediction, hybrid, and HF²-VAD variants. Full HF²-VAD 99.3/91.1/76.2. | Broad benchmark comparison and internal variants. Baseline results are taken from prior papers; protocols may differ. No uncertainty estimates. |
| Fig. 5 | 7 | Do score traces align with anomalies in representative videos? | Two examples (Ped2 skateboarding/bicycle; Avenue running child) with sampled frames, ground-truth intervals, and multiple method traces. | Links score/time/frame and compares methods. Selected videos only; per-video AUROC (100.00%, 98.44%) must not be confused with dataset-level results. |
| Fig. 6 | 7 | What do prediction errors look like spatially for normal and abnormal frames? | Normal/abnormal rows; columns for ground truth, predicted frame, and error maps for HF²-VAD, VEC, MNAD-P; sum-squared errors printed. | Makes spatial evidence inspectable. Selected examples; heatmap scaling and image size affect error magnitude; no localization metric. |
| Table 2 | 8 | What do flow reconstruction and frame prediction each contribute? | Crossed configurations of flow-reconstruction model and VAE/CVAE prediction; Ped2 AUC. Best combination (three-memory ML-MemAE-SC + CVAE) 99.31%. | Clearest component ablation. Only Ped2 and AUROC; not all interactions across datasets. |
| Fig. 7 | 8 | Where does the method fail? | ShanghaiTech running-person example with frames, ground-truth interval, HF²-VAD score curve, red dashed oval at weak interval; per-video AUC 92.70%. | Explicit failure visualization. The authors attribute failure to distance/flow magnitude, but the figure alone cannot isolate distance from other causes. |

## 3. Appendix visual analysis

- **Fig. 8 (p. 11):** detailed ML-MemAE-SC flow-reconstruction network, with multilevel memories and concatenation paths. It expands Fig. 2's lower-left module. The prose provides level count, memory slots, and feature-map sizes.
- **Table 3 (p. 11):** number of reconstructed flows supplied to the CVAE; AUC increases from 98.70% with one reconstructed flow to 99.31% with all four on Ped2.
- **Fig. 9 (p. 12):** detailed CVAE network showing the frame+flow posterior encoder, flow prior encoder, latent sampling, decoder, and skip paths.
- **Fig. 10 (pp. 13–14):** six additional score-trace examples across Ped2, Avenue, and ShanghaiTech, comparing full model and ablations. These add per-video breadth but repeat the same score-plus-ground-truth visual grammar.
- **Fig. 11 (p. 15):** normal and abnormal examples across three datasets, aligning ground-truth flow, reconstructed flow, ground-truth future frame, predicted frame, and prediction-error map. This is a useful qualitative explanation of the hybrid mechanism.

## 4. Paper-level narrative assessment

### What works

- **The method dependency is visible:** Fig. 2 makes it clear that reconstructed flow conditions the frame predictor; this is more informative than showing two independent branches.
- **The paper motivates before detailing:** Fig. 1 gives a selected score example, then Fig. 2 explains the mechanism.
- **Architecture rationale is separated from system overview:** Figs. 3–4 explain memory/skip design without overloading Fig. 2.
- **The paper includes both aggregate and localized evidence:** Table 1 provides benchmark AUC, Fig. 5 temporal score alignment, and Fig. 6 spatial error maps.
- **Component ablation is explicit:** Table 2 crosses flow and prediction choices.
- **A failure case is included:** Fig. 7 shows where the method struggles and gives an explanatory hypothesis.

### What is weak or risky

- **Figure 1's per-video AUROC can be mistaken for dataset performance** unless readers notice the example-specific context.
- **Figure 2 omits some important quantitative details:** loss weights, score normalization, and fusion are in equations/text.
- **The toy MNIST example is distant from the actual video task:** it motivates memory architecture but is not direct VAD evidence.
- **The benchmark table mixes literature results:** the comparison may not be fully protocol-matched.
- **Ablation coverage is narrow:** Table 2 is Ped2-only; Table 3's flow-count experiment is also Ped2-only.
- **Qualitative examples are selected:** Figures 5–7 and Appendix Figures 10–11 do not establish dataset-wide behavior.
- **Failure explanation is plausible but not isolated:** distance and absolute flow magnitude are the authors' interpretation, not a controlled causal experiment.

## 5. Transferable lessons

1. **Make cross-component dependencies explicit.** If one module conditions another, draw the actual data path rather than presenting two parallel branches.
2. **Use a selected example to motivate, but label it as per-video evidence.** A plot with score traces and ground-truth intervals is useful when its scope is clear.
3. **Separate conceptual architecture variants from empirical evidence.** Fig. 3 explains design alternatives; Table 2 tests combinations.
4. **Show both temporal and spatial consequences of a method.** Score traces and error maps answer different questions.
5. **Include a failure figure with an explicit causal hypothesis, but distinguish hypothesis from demonstrated cause.**
6. **Keep supplementary architecture detail available for readers who need it.** The appendix expands Fig. 2 without making the main overview unreadable.
7. **Make score fusion and calibration visible somewhere.** A system diagram should show how component errors become the final anomaly score, or direct the reader clearly to the defining equation.
8. **Do not let one dataset's ablation stand in for all datasets.** Mark the scope of component evidence clearly.

## 6. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=327,484,683,911] |
| Fig. 2 | 3 | [REGION: page=3, bbox=50,59,408,914] |
| Fig. 3 | 4 | [REGION: page=4, bbox=48,60,232,913] |
| Fig. 4 | 5 | [REGION: page=5, bbox=57,482,403,914] |
| Table 1 | 6 | [REGION: page=6, bbox=69,482,419,914] |
| Fig. 5 | 7 | [REGION: page=7, bbox=35,60,388,915] |
| Fig. 6 | 7 | [REGION: page=7, bbox=361,484,764,913] |
| Table 2 | 8 | [REGION: page=8, bbox=58,60,347,501] |
| Fig. 7 | 8 | [REGION: page=8, bbox=62,483,268,913] |
| Appendix Fig. 8 | 11 | [REGION: page=11, bbox=73,40,293,909] |
| Appendix Table 3 | 11 | [REGION: page=11, bbox=0,0,1000,1000] |
| Appendix Fig. 9 | 12 | [REGION: page=12, bbox=0,0,1000,1000] |
| Appendix Fig. 10 | 13–14 | [REGION: page=13–14, bbox=0,0,1000,1000] |
| Appendix Fig. 11 | 15 | [REGION: page=15, bbox=0,0,1000,1000] |

## 7. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the source PDF is not stored in the repository.
- Appendix figures are summarized by role, not all analyzed at the same depth as main-paper figures.
- Figure 1 and Figures 5–7 are selected per-video examples.
- Table 1 compares results drawn from prior papers; protocol comparability is not guaranteed by the table.
- Component ablations are limited to Ped2.
- Figure 7's distance-based failure explanation is not isolated experimentally.

## 8. Case conclusion

Liu et al. (2021) is a strong case for visualizing a genuinely coupled hybrid method. Figure 2 is the central explanatory asset; Tables 1–2 provide benchmark and component evidence; Figures 5–7 translate temporal scores, spatial error, and failure into inspectable examples. The most reusable lesson is to visualize how intermediate outputs from one branch alter another branch's computation, while making clear where the score fusion and quantitative validation occur.
