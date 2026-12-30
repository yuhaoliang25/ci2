# CORE-02 — Liu et al. (2018): Future Frame Prediction for Anomaly Detection

**Corpus ID:** CORE-02  
**Full identity:** Wen Liu, Weixin Luo, Dongze Lian, Shenghua Gao, “Future Frame Prediction for Anomaly Detection — A New Baseline,” CVPR 2018.  
**DOI / source:** https://doi.org/10.48550/arXiv.1712.09867  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Liu17`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Figures 1–8 and Tables 1–3 in the supplied 10-page PDF. No supplementary pages were included in the supplied file.  
**Inspection status:** PDF-backed figure/table inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper's central claim is that predicting future video frames is easier for normal events than abnormal events. It improves prediction using appearance losses, an optical-flow/motion constraint, and adversarial training. The visual sequence follows:

1. **Motivation:** normal versus abnormal input/prediction/ground-truth examples (Fig. 1).
2. **Method overview:** generator, optical-flow branch, appearance losses, discriminator (Fig. 2).
3. **Architecture detail:** modified U-Net (Fig. 3).
4. **Evaluation context:** sample normal/abnormal frames from four datasets (Fig. 4).
5. **Headline quantitative evidence:** cross-dataset AUC (Table 1).
6. **Ablations and comparisons:** prediction architecture, loss components, Conv-AE score gaps, and motion constraint (Tables 2–3; Figs. 5–6).
7. **Qualitative evidence:** optical-flow comparison and toy-dataset uncertainty/anomaly examples (Figs. 7–8).

The sequence is compact and mostly coherent: intuition → architecture → benchmark context → quantitative results → component justification → qualitative explanation.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 | Does prediction error look different for normal and abnormal events? | Three columns: input, predicted next frame, ground truth. Normal walking above; bicycle intrusion and fight below. Red outlines and enlarged crops direct attention to local differences; dashed borders separate examples. | Strong motivating comparison because input/prediction/truth align. But only a few selected examples; “blurred/distorted” is subjective and not representative evidence. |
| Fig. 2 | 2 | What are the main model components and constraints? | Left-to-right pipeline: historical frames → U-Net generator → predicted frame; Flownet branches compare predicted and ground-truth optical flow; intensity/gradient losses compare frames; discriminator judges real/fake. | The best overview figure: separates appearance, motion, and adversarial pathways. Some training/fixed-network details remain in prose; the adversarial branch could be mistaken for another direct frame loss without reading the method section. |
| Fig. 3 | 4 | What is the U-Net predictor architecture? | Contracting/expanding network with feature-map resolutions, channels, convolution/pooling/deconvolution, and long skip connections; operation legend. | Shows multi-scale structure and skip connections. Small labels are dense; figure does not explain the prediction task or how it connects to losses in Fig. 2. |
| Table 1 | 6 | How does the method compare on the benchmark datasets? | Methods as rows; frame-level AUC columns for Avenue, Ped1, Ped2, ShanghaiTech. Proposed row bold: 84.9%, 83.1%, 95.4%, 72.8%. | Compact cross-dataset comparison and clear emphasis. Many N/A cells, no uncertainty estimates. The prose says gains are around 3–5 points, but the Ped1 gap to the nearest displayed comparator is 7.6 points; this is a useful example of checking text against the table. |
| Fig. 4 | 6 | What do the evaluation datasets look like? | Four columns for Avenue, Ped1, Ped2, ShanghaiTech; each has normal and abnormal frame, with red boxes marking abnormal regions. | Matched normal/abnormal rows are easy to compare. One frame per class cannot show event diversity or temporal definitions; red boxes may imply spatially localized events even when the anomaly is temporal. |
| Table 2 | 7 | Does the prediction architecture affect discrimination? | Beyond-MSE versus U-Net, with score-gap and AUC columns for Ped1/Ped2. U-Net higher on both measures. | Two complementary metrics make comparison more informative. Small table, no variability; the fact that motion constraint is omitted is in body text rather than table. |
| Fig. 5 | 7 | What is the effect of adding loss components? | Four method columns: grouped bars for average normal/abnormal/gap scores; check/cross matrix for intensity, gradient, adversarial, optical-flow losses; AUC row at bottom (82.0, 82.6, 83.7, 84.9%). | Strong integration of loss configuration and outcome in one graphic. Mapping columns to the matrix requires careful reading; some score bars are not monotonic, and the ablation is only on Avenue. |
| Fig. 6 | 7 | Does the proposed method produce a larger normal–abnormal score gap than Conv-AE? | Paired bars for Conv-AE and proposed method on Ped1, Ped2, Avenue; proposed bar is higher in all three. | Printed values make comparison clear. Score gap alone does not establish AUC or false-alarm improvement; those are broader interpretations, not plotted outcomes. |
| Table 3 | 7 | Does the motion constraint improve AUC? | Two rows, without/with motion constraint; Ped1 81.8→83.1%, Ped2 93.5→95.4%. | Direct, low-clutter ablation. No uncertainty or repeated-run variation; it establishes only reported AUC differences, not flow quality itself. |
| Fig. 7 | 8 | Does constrained optical flow look closer to ground truth? | Five aligned panels: predicted image with/without constraint, ground-truth flow, constrained flow, unconstrained flow. Red boxes mark differences. | Strong side-by-side comparison because ground truth is included. Flow color key is not visible, so interpretation depends on caption and color reproduction; one sample is qualitative, not dataset-wide. |
| Fig. 8 | 8 | How does prediction quality behave for uncertain normal behavior versus anomalies? | Two scenario blocks with PSNR-versus-frame plots and aligned ground-truth/predicted frame sequences; shaded regions, arrows, and circles identify events. | Good timeline-to-frame linkage. Only toy examples; cannot establish general behavior. Color annotations do much explanatory work and should be explained in captions. |

## 3. Paper-level narrative assessment

### What works

- **The motivating example is concrete:** Fig. 1 uses aligned input, prediction, and ground truth with zoomed regions. This is a clear visual argument for why prediction residuals might indicate abnormality.
- **The method overview separates distinct constraints:** Fig. 2 makes appearance, motion, and adversarial pathways visible in one place.
- **The architecture is separated from the full pipeline:** Fig. 3 gives a more detailed U-Net view instead of overloading Fig. 2 with every layer.
- **Ablations are visually tied to configurations:** Fig. 5 combines bars, loss-presence markers, and AUC to show what each configuration contains and how it performs.
- **Qualitative and quantitative evidence complement one another:** Table 1 provides headline AUC, while Fig. 7 and Fig. 8 explain selected mechanisms and behaviors.

### What is weak or risky

- **Selected examples are doing substantial rhetorical work:** Fig. 1 and Fig. 8 are motivating/illustrative, not representative statistical evidence.
- **The ablation graphic is dense:** Fig. 5 integrates three different information types; readers must map columns carefully.
- **Some claims exceed the visual evidence:** Fig. 6 plots score gaps, not false-alarm rates or AUC; Fig. 7 shows one optical-flow example; Fig. 8 shows two toy scenarios.
- **The paper's tables lack uncertainty:** AUC and ablation differences are point estimates; no variance or statistical test is shown.
- **Comparison context is not always embedded in the graphic:** Table 2's exclusion of motion constraint is explained in the body, not emphasized in the table.
- **Color encodings need explicit keys:** Fig. 7's flow maps rely on color interpretation, but no visible color key is supplied.

## 4. Transferable lessons

1. **Use aligned triplets for prediction-based claims:** input → prediction → ground truth is a strong pattern for showing where a model's output diverges.
2. **Put the conceptual overview before architecture detail:** Fig. 2 explains what the model does; Fig. 3 explains what the predictor looks like.
3. **Make ablation configuration visible next to its result:** Fig. 5's check/cross matrix helps connect each bar to the losses that produced it.
4. **Pair quantitative tables with one carefully designed qualitative explanation:** Table 3 gives AUC differences; Fig. 7 illustrates what the motion constraint changes.
5. **Use time-series plots and frame sequences together:** Fig. 8 makes it possible to connect a score trajectory to visible events.
6. **Avoid using a single selected example as general proof:** label qualitative examples as illustrations and support broad claims with aggregate evidence.
7. **Put critical protocol conditions in the table itself:** whether a loss is enabled, what dataset is used, and what is being compared should not be hidden in body text.
8. **Do not infer unplotted metrics from a proxy plot:** a larger score gap is not itself a plotted false-alarm rate or AUC.

## 5. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=286,482,612,913] |
| Fig. 2 | 2 | [REGION: page=2, bbox=112,60,386,915] |
| Fig. 3 | 4 | [REGION: page=4, bbox=108,60,331,490] |
| Table 1 | 6 | [REGION: page=6, bbox=112,91,328,882] |
| Fig. 4 | 6 | [REGION: page=6, bbox=320,60,512,490] |
| Table 2 | 7 | [REGION: page=7, bbox=137,60,262,471] |
| Fig. 5 | 7 | [REGION: page=7, bbox=256,60,607,490] |
| Fig. 6 | 7 | [REGION: page=7, bbox=600,60,919,495] |
| Table 3 | 7 | [REGION: page=7, bbox=110,482,224,908] |
| Fig. 7 | 8 | [REGION: page=8, bbox=114,61,300,912] |
| Fig. 8 | 8 | [REGION: page=8, bbox=0,0,1000,1000] |

## 6. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the supplied PDF has not been copied into the repository.
- No supplementary pages were present in the supplied file. The paper mentions toy-dataset supplementary material, but it was not available in this PDF.
- Tables provide point estimates without uncertainty intervals.
- Selected qualitative examples do not establish general performance.
- Some interpretations of the visual flow maps depend on color reproduction and captions.

## 7. Case conclusion

Liu et al. (2018) is a strong case for learning how to explain a prediction-based VAD method. Its strongest visuals are Fig. 1 (motivating prediction contrast), Fig. 2 (method overview), Fig. 5 (loss ablation), and Fig. 8 (timeline-to-frame qualitative explanation). The main lessons are to align predictions with ground truth, separate overview from architecture, tie ablation configurations directly to outcomes, and carefully distinguish what a proxy visualization actually demonstrates from what the paper claims.
