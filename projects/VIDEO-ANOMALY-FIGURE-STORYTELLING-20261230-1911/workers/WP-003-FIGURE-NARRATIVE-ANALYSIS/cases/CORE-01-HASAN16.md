# CORE-01 — Hasan et al. (2016): Learning Temporal Regularity in Video Sequences

**Corpus ID:** CORE-01  
**Full identity:** Mahmudul Hasan, Jongwoo Choi, Jan Neumann, Amit K. Roy-Chowdhury, Larry S. Davis, “Learning Temporal Regularity in Video Sequences,” CVPR 2016.  
**DOI:** https://doi.org/10.1109/CVPR.2016.86  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Has16`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Main-paper Figures 1–12 and Table 1; supplementary Figures 13–37 summarized by visual family; learned-filter weight visualizations on PDF pages 38–40 noted separately.  
**PDF pages:** 1-indexed as returned by the full-text reader.  
**Inspection status:** Actual PDF figures were inspected by the Undermind full-text reader, which reports source as PDF and supplies figure-region locators. This is not merely abstract/caption retrieval. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper's central idea is that normal video dynamics are temporally regular and can be learned through reconstruction. Irregular behavior should produce higher reconstruction error and therefore lower regularity scores. The visual story moves through:

1. A motivating temporal score trace with event thumbnails (Fig. 1).
2. A method overview and two autoencoder implementations (Figs. 2–4).
3. A design-choice / training story about temporal input length and optimization (Figs. 5–6).
4. Generalization across datasets and training setups (Fig. 7).
5. Spatial regularity maps and synthesized regular frames (Figs. 8–9).
6. Past/future frame generation and internal feature responses (Figs. 10–12).
7. Supplementary examples repeating the same visual grammar across datasets and filters.

The visual narrative is extensive, but the central evidence is distributed unevenly: Figures 2, 4, 7, 8–9, and 11 are most central; several later figures are supporting capability illustrations.

## 2. Figure-by-figure analysis

| Graphic | Page | Reader question / narrative role | What is visibly encoded | What it contributes and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 | What should a regularity score look like over time? | Score-versus-frame trace with embedded frames and labels for regular crowd dynamics, loitering, and opposite-direction motion. Dips align with labeled irregular behavior. | Strong motivating figure: it connects an abstract score to recognizable events. It is only one selected example and shows neither threshold nor uncertainty or representativeness. |
| Fig. 2 | 3 | What are the inputs, alternatives, and outputs of the system? | Left-to-right training/testing pipeline; sliding windows; alternative HOG+HOF or raw-frame feature routes; autoencoders; reconstruction-cost analysis; downstream regularity, event detection, and object segmentation outputs. | Good overview of the two routes and downstream tasks. It does not explain score calibration or separately validate all downstream tasks; reader needs body text for implementation details. |
| Fig. 3 | 3 | What is the handcrafted-feature autoencoder? | Symmetric fully connected encoder/decoder with layer widths 204→2000→1000→500→30→500→1000→2000→204. | Clear bottleneck and layer-width explanation. Does not show connectivity detail, training evidence, or why this bottleneck learns useful temporal semantics. |
| Fig. 4 | 4 | How does the convolutional model encode a video cuboid? | 10×227×227 input through convolution/pooling encoder and deconvolution/unpooling decoder, with intermediate feature-map sizes. | Shows spatial-resolution changes and mirrored encoder/decoder structure. Dense 3-D schematic; small labels are hard to read and exact specifications require prose. |
| Fig. 5 | 4 | What changes when temporal window length increases? | Paired plots: training loss vs iteration and regularity score vs frame number for T=5,10,20; irregular intervals are indicated. | Strong pairing of a design choice with optimization and output behavior. Only three settings and one score example; no dataset-level metric. |
| Fig. 6 | 5 | How do training losses behave across datasets? | Training-loss curves for combined data and individual datasets. | Useful training-process check. It reports training loss, not held-out generalization; overlapping traces and small legend limit exact comparison. |
| Fig. 7 | 6 | Do learned scores generalize across datasets? | Five compact score-versus-frame plots comparing conventional, generalized, and transfer training setups; red shading marks ground-truth anomalous intervals. | Direct visual comparison of temporal alignment across setups. Different frame ranges/scales and overlapping curves limit precise comparison; examples are illustrative, not an aggregate generalization statistic. |
| Fig. 8 | 7 | What does spatial irregularity look like? | Four dataset rows; input irregular frame, synthesized regular frame, and pixel-level regularity heat map. Blue = regular, red = irregular. | Intuitive three-column explanation linking input, synthesized normality, and spatial score. Heatmaps lack a numeric color scale; synthesized frame is assembled pixelwise and is not necessarily a real observed frame. |
| Fig. 9 | 7 | How does the handcrafted improved-trajectory route localize irregularity? | Two examples pairing frames and patch-level regularity maps. | Useful contrast with the pixel-level convolutional route. Coarser spatial precision and no quantitative localization comparison. |
| Fig. 10 | 7 | Can regular past/future frames be inferred from one seed frame? | Two temporal sequences with past, input moment, and future frames; arrows mark time. | Time arrow and ordered frames make the temporal relation legible. Qualitative demonstration only; no comparison with actual neighboring frames or prediction metric. |
| Fig. 11 | 8 | Where do score minima occur, and what events do they correspond to? | Three score traces annotated with event names and frame thumbnails; caption uses green/red for regular/irregular. | Strong link between score trace and semantic examples. Traces are noisy; irregularity is broader than dataset anomaly labels (e.g. running is flagged although labeled normal). No threshold or uncertainty shown. |
| Fig. 12 | 8 | What do internal convolutional responses look like? | Input frame plus Conv1/Conv2/Conv3 response maps; two Conv1 filters respond differently to a bag. | Makes internal responses visible and gives a concrete interpretation. A few filters and one example do not validate the semantic interpretation; no numerical color scale. |
| Table 1 | 8 | What are the quantitative detection results? | Event detections/false alarms and AUC/EER comparisons across Avenue, UCSD Ped1/Ped2, and Subway Entrance/Exit. | Supplies quantitative evidence missing from score plots. Missing baseline results and non-comparable Avenue versions are explicitly noted; avoid reading it as a uniform head-to-head benchmark. |

### Supplementary visual families

The supplement contains Figures 13–37, plus learned-filter weights on PDF pages 38–40. These mostly repeat and extend the main paper's visual grammar:

- **Figures 13–17 (pp. 13–17):** dataset-specific input / synthesized-regular-frame / accumulated-score-map panels. They expand the qualitative spatial-regularity examples.
- **Figures 18–22 (pp. 18–22):** frame/map pairs for object localization. The text notes that responses are often strongest at object edges, so maps are not clean object masks.
- **Figures 23–27 (pp. 23–27):** past/future prediction sequences extending Fig. 10.
- **Figures 28–32 (pp. 28–32):** more score traces for conventional/generalized/transfer training setups.
- **Figures 33–37 (pp. 33–37):** layer-wise filter-response visualizations across datasets.
- **Pages 38–40:** tiled learned filter weights; the supplement says filters span up to ten temporal frames but displays the first three for visualization.

These supplement figures strengthen the sense of breadth but largely repeat the same encodings. They should not be mistaken for independent quantitative evidence.

## 3. Paper-level narrative assessment

### What works

- **A visible bridge from score to event:** Fig. 1 embeds thumbnails and event labels into a time-series plot. This helps a reader understand why a score dip matters before reading the full method.
- **A clear high-level method map:** Fig. 2 is the best orientation figure. It distinguishes feature alternatives and downstream tasks.
- **A design choice is linked to an observable effect:** Fig. 5 pairs training loss and score traces, making temporal window length a reader-facing design decision rather than an unexplained hyperparameter.
- **The spatial interpretation is made concrete:** Fig. 8's three-column input/synthesized-normal/score-map layout is an effective explanatory pattern.
- **The paper shows both capabilities and caveats:** Fig. 11 includes cases where learned irregularity does not match ground-truth anomaly labels, a useful complication of the main claim.

### What is weak or risky

- **Encoding consistency is imperfect:** Figs. 8–9 use blue/red for regular/irregular, while Fig. 11 uses green/red. A reader must relearn the mapping.
- **Several plots are illustrative but visually presented near quantitative claims:** Figs. 5 and 7 show selected traces, not aggregate distributions or uncertainty.
- **Heatmaps are under-calibrated:** No shared numeric color scale is provided, limiting quantitative interpretation and cross-panel comparison.
- **The architecture figures are dense:** Figs. 3–4 communicate topology and dimensions but require body text for detailed interpretation.
- **The visual narrative is long and repetitive:** 37 numbered figures plus filter-weight tiles create a large volume of evidence, but many supplementary figures repeat the same panel structure rather than adding a new argumentative step.
- **Some downstream tasks are visually bundled:** Fig. 2 presents event detection, regularity learning, and object segmentation together, although the paper does not validate each with equal depth.

## 4. Transferable lessons

1. **Show the meaning of a score before the architecture.** A time-series trace with a few event thumbnails can establish the task intuition quickly.
2. **Use one overview figure to map the full system, then separate detailed mechanisms.** Fig. 2 orientates; Figs. 3–4 specialize.
3. **Pair a design decision with its consequence.** The two-panel design in Fig. 5 is more informative than a table of window sizes alone.
4. **Use aligned columns for input → inferred normal/reference → anomaly evidence.** Fig. 8 makes a multi-stage interpretation easy to follow.
5. **Put ground truth and predictions on the same temporal axis.** Fig. 7 makes alignment visible without forcing the reader to compare separate plots.
6. **Make score-map scales explicit and consistent.** This paper's heatmaps are visually intuitive but not calibrated enough for quantitative reading.
7. **Use failure or disagreement examples to qualify the method's operational meaning.** Fig. 11 exposes the distinction between learned irregularity and dataset anomaly labels.
8. **Avoid supplement repetition without new information.** Repeated visual panels are useful for breadth only if they demonstrate a new condition, failure, or generalization pattern.

## 5. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=256,482,495,914] |
| Fig. 2 | 3 | [REGION: page=3, bbox=72,61,291,914] |
| Fig. 3 | 3 | [REGION: page=3, bbox=462,482,691,914] |
| Fig. 4 | 4 | [REGION: page=4, bbox=695,60,887,492] |
| Fig. 5 | 4 | [REGION: page=4, bbox=466,483,764,912] |
| Fig. 6 | 5 | [REGION: page=5, bbox=546,482,765,914] |
| Fig. 7 | 6 | [REGION: page=6, bbox=337,483,650,920] |
| Fig. 8 | 7 | [REGION: page=7, bbox=70,60,466,491] |
| Fig. 9 | 7 | [REGION: page=7, bbox=509,50,667,505] |
| Fig. 10 | 7 | [REGION: page=7, bbox=71,484,354,913] |
| Fig. 11 | 8 | [REGION: page=8, bbox=0,0,1000,1000] |
| Fig. 12 | 8 | [REGION: page=8, bbox=0,0,1000,1000] |
| Supplement Figs. 13–37 | 13–37 | Families summarized above; representative page locators in inspection source |
| Filter weights | 38–40 | Supplementary unnumbered visualizations |

## 6. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis. The source PDF has not been copied into the project repository.
- The paper's supplementary figures were summarized by family, not individually analyzed at the same depth as Figures 1–12.
- No raw image crops are persisted; page/figure locators are retained for reproducibility.
- The visual interpretation of individual filter maps is partly the authors' interpretation; a color response alone does not prove a filter's semantic role.
- The paper's regularity score and dataset anomaly labels are not identical concepts; do not describe every low-regularity event as a ground-truth anomaly.

## 7. Case conclusion

Hasan et al. (2016) is a valuable foundational case because it makes a difficult temporal concept visible through score traces, embedded event frames, spatial heatmaps, and prediction sequences. Its strongest teaching examples are Figs. 1, 2, 5, 7, and 8. Its main visual weaknesses are inconsistent heatmap encoding, absent numeric color scales, dense architecture diagrams, and a long supplementary sequence that repeats visual patterns without always adding new evidence.
