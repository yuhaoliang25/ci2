# CORE-07 — Ramachandra & Jones (2020): Street Scene Dataset and Evaluation Protocol

**Corpus ID:** CORE-07  
**Full identity:** Bharath Ramachandra, Michael J. Jones, “Street Scene: A New Dataset and Evaluation Protocol for Video Anomaly Detection,” WACV 2020.  
**DOI:** https://doi.org/10.1109/WACV45572.2020.9093457  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Ram19`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Main-paper Figure 1, Tables 1–2, Figures 2–8; supplementary Figures 9–17 and Tables 3–5 summarized.  
**Inspection status:** PDF-backed visual inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

This is a dataset and evaluation-protocol paper. Its visual narrative is not primarily about a novel neural architecture; it argues that a realistic single-camera street-scene benchmark and spatially grounded evaluation criteria are needed.

The sequence:

1. **Scene grounding:** show a typical street-camera frame (Fig. 1).
2. **Benchmark scale and taxonomy:** compare dataset characteristics and list anomaly classes/counts (Tables 1–2).
3. **Baseline method:** explain spatio-temporal video patches and foreground-mask features (Figs. 2–3).
4. **Evaluation protocol:** compare track-/region-based ROC with traditional frame-/pixel-based ROC (Figs. 4–5).
5. **Qualitative examples:** show correct detections, false positives, and mismatches between spatial annotation and frame-level scoring (Figs. 6–8).
6. **Supplement:** more anomaly detections, baseline results on Ped1/Ped2, and per-video anomaly inventories (Figs. 9–17; Tables 3–5).

The most important visuals for the paper's central contribution are **Table 1, Table 2, Figures 4–5, and Figures 7–8**. Figure 1 grounds the scene; Figures 2–3 explain the baseline but are not the benchmark's main contribution.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 2 | What scene and camera viewpoint does the dataset represent? | One elevated downward-looking street frame with lanes, bike lanes, sidewalk, cars, trees, and building. | Gives concrete scene context. One image cannot show temporal diversity, camera boundaries, or broad scene coverage. |
| Table 1 | 3 | How does Street Scene compare with existing anomaly datasets? | Dataset rows with total/train/test frames, event counts, anomaly-type counts, GT type, resolution. Street Scene: 203,257 frames, 205 anomalous events, 17 anomaly types, spatial+temporal GT, 1280×720. | Strong benchmark-comparison table. Does not establish annotation quality, event difficulty, or camera diversity; some datasets have footnoted qualifications. |
| Table 2 | 4 | What anomaly classes exist and how frequent are they? | 17 event classes and counts; frequent jaywalking (61), biker outside lane (42), loitering (36); counts sum to 205. | Clear taxonomy and class imbalance. Does not show event duration, location, appearance, or co-occurrence. |
| Fig. 2 | 5 | What is a video patch in the baseline method? | Grid over street frame plus a four-frame spatio-temporal patch. Caption says illustrated regions do not overlap, while experiments use overlapping regions. | Makes local spatio-temporal representation concrete. The schematic's non-overlapping grid differs from experimental tiling; do not mistake it for exact implementation. |
| Fig. 3 | 6 | What features are used by the foreground-mask baseline? | Four rows show two seven-frame patches and corresponding blurred foreground masks; masks are concatenated/vectorized. | Concrete feature-construction example. Does not quantify background-model sensitivity or show the flow-based variant. |
| Fig. 4 | 7 | How do methods perform under track- and region-based criteria? | Two ROC plots: track-based and region-based detection rate vs false-positive regions per frame; legends include AUC over FPR 0–1. | Central new-protocol performance figure. It makes metric choice matter. Axes extend beyond the interval used for legend AUC values; selected method rankings differ by criterion. |
| Fig. 5 | 7 | Do traditional frame/pixel criteria tell the same story? | Frame-level and pixel-level ROC plots. | Strong motivation for the new evaluation protocol. Does not show where a method fires; Figures 7–8 provide concrete examples. |
| Fig. 6 | 8 | What does a correct spatially localized detection look like? | Street frame with red detection pixels and blue GT box around motorcycle on sidewalk. | Intuitive positive example. One frame cannot establish reliability or track-level behavior. |
| Fig. 7 | 8 | How can different criteria score the same detection differently? | Jaywalker detection plus separate false positive; red detections and blue GT boxes. | Strong explanation of the 40% pixel-overlap rule and track/region counts. One example; exact threshold and aggregation come from text, not the image. |
| Fig. 8 | 8 | Can frame-level scoring reward a spatially wrong detection? | Red detections appear away from blue GT annotation. | Powerful counterexample to frame-level evaluation: the frame can be counted correct despite spatially misplaced detection. It illustrates, not quantifies, frequency of the failure. |

## 3. Supplementary visual analysis

### Figures 9–17: additional flow-baseline detection examples

The supplement shows red-tinted detections and blue ground-truth boxes for specific event types:

- Fig. 9: biker outside bike lane.
- Fig. 10: skateboarder in bike lane.
- Fig. 11: car U-turn.
- Fig. 12: illegal parking.
- Fig. 13: jaywalker.
- Figs. 14–15: additional biker-outside-lane examples.
- Fig. 16: jaywalker plus false positive.
- Fig. 17: shadow-induced false positive.

These examples demonstrate a range of detection outcomes and one scene confound (car shadow). They are individual cases, not class-level accuracy or representative error rates.

### Table 3: Ped1/Ped2 baseline results

Reports frame- and pixel-level AUC/EER for the foreground baseline and other methods on UCSD Ped1/Ped2. The paper says these are provided for context and does not claim the Street Scene baseline is state of the art on earlier datasets. These results are not evidence about the new Street Scene protocol.

### Tables 4–5: per-video anomaly inventory

List test-video IDs, anomaly indices, and event types across all test videos. They reveal multiple events per video and taxonomy breadth, but do not display event timing, bounding-box geometry, or visual appearance.

## 4. Paper-level narrative assessment

### What works

- **The paper makes the scene concrete before describing the benchmark:** Fig. 1 gives the reader a spatial reference for the single-camera dataset.
- **Dataset evidence is decomposed by question:** Table 1 compares scale and annotation types; Table 2 describes the event taxonomy and imbalance.
- **The evaluation argument is visualized, not merely asserted:** Figures 4–5 contrast the new spatially grounded criteria with traditional frame/pixel criteria.
- **Figures 7–8 demonstrate why metric choice matters:** the same detections can be counted differently depending on spatial overlap and aggregation.
- **The supplement provides concrete taxonomy examples:** it shows correct detections and false positives, including a shadow confound.

### What is weak or risky

- **Single-scene scope can be obscured by dataset-scale statistics:** Table 1 shows many frames/events, but the benchmark remains one fixed camera and one street scene.
- **Figure 1 is only one frame:** it does not show temporal coverage, camera field boundaries, or annotation geometry.
- **Figure 2 conflicts with experimental tiling:** non-overlapping regions are shown although the experiment uses overlapping patches.
- **ROC interpretation requires careful axis reading:** the plot's horizontal range and the legend AUC interval differ.
- **Qualitative detections are selected:** Figures 6–8 explain criteria but not their frequency.
- **Anomaly class counts do not show event duration or location:** taxonomy is not a substitute for temporal/spatial annotation visualization.

## 5. Transferable lessons

1. **For dataset papers, start with the scene or data object, then move to dataset statistics.** A representative frame makes abstract counts interpretable.
2. **Use separate tables for dataset characteristics and anomaly taxonomy.** These answer different questions and should not be merged into one overloaded table.
3. **Make annotation/evaluation units visible.** Track-, region-, frame-, and pixel-level criteria can yield different judgments; diagrams and examples should show the unit being counted.
4. **Use a counterexample figure to explain a metric failure.** Figure 8 is especially instructive because it demonstrates a false inference created by frame-level scoring.
5. **Show both successful and false detections.** A dataset paper should make error modes inspectable, not only display successful overlays.
6. **Keep the schematic consistent with the actual experiment.** If a diagram is simplified, label the simplification.
7. **Do not let dataset size imply dataset diversity.** Explicitly distinguish number of frames/events from number of cameras/scenes.
8. **Use supplementary examples to illustrate taxonomy, but do not present them as performance statistics.**

## 6. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 2 | [REGION: page=2, bbox=69,61,287,482] |
| Table 1 | 3 | [REGION: page=3, bbox=69,60,264,913] |
| Table 2 | 4 | [REGION: page=4, bbox=70,104,223,868] |
| Fig. 2 | 5 | [REGION: page=5, bbox=73,483,349,913] |
| Fig. 3 | 6 | [REGION: page=6, bbox=72,482,334,914] |
| Fig. 4 | 7 | [REGION: page=7, bbox=74,128,314,846] |
| Fig. 5 | 7 | [REGION: page=7, bbox=291,124,534,849] |
| Fig. 6 | 8 | [REGION: page=8, bbox=69,60,317,490] |
| Fig. 7 | 8 | [REGION: page=8, bbox=283,60,561,490] |
| Fig. 8 | 8 | [REGION: page=8, bbox=527,60,790,489] |
| Supplement Figs. 9–17 | 10–11 | Individual examples summarized above |
| Supplement Table 3 | 12 | [REGION: page=12, bbox=0,0,1000,1000] |
| Supplement Tables 4–5 | 12–13 | Per-video anomaly inventory |

## 7. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the source PDF is not stored in the repository.
- Supplementary Figures 9–17 are summarized individually by caption and role, not assessed for every visual detail at the same depth as main figures.
- The dataset represents a single fixed camera and one street scene; its large frame/event count should not be interpreted as multi-scene diversity.
- The baseline method figures are supporting context, not the paper's central dataset/evaluation contribution.
- Qualitative detection examples are selected and cannot establish error frequency.

## 8. Case conclusion

Street Scene is an especially valuable case for visualizing dataset and evaluation storytelling. Its strongest sequence is Table 1 → Table 2 → Figures 4–5 → Figures 7–8: dataset scale, event taxonomy, competing evaluation criteria, and concrete examples of metric disagreement. The most transferable lesson is that a benchmark paper should not merely report a larger dataset; it should show exactly what its labels mean, how events occupy time and space, and why the evaluation unit changes the scientific conclusion.
