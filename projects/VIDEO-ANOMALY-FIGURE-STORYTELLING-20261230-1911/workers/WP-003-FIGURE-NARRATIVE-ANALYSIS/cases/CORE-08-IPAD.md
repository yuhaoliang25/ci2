# CORE-08 — Liu et al. (2024): IPAD — Industrial Process Anomaly Detection Dataset

**Corpus ID:** CORE-08  
**Full identity:** Jin-Fan Liu et al., “IPAD: Industrial Process Anomaly Detection Dataset,” IEEE Transactions on Circuits and Systems for Video Technology, 2024.  
**DOI:** https://doi.org/10.1109/TCSVT.2024.3465517  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Liu24`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Figures 1–6 and Tables 1–4 in the supplied 10-page main paper.  
**Inspection status:** PDF-backed visual inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper argues that industrial VAD differs from human/traffic-centric surveillance because anomalies can occur anywhere in the frame and industrial processes have meaningful periodic structure. It introduces the IPAD dataset and a periodicity-aware reconstruction method with synthetic-to-real transfer.

The visual sequence:

1. **Motivation:** contrast human-centric surveillance datasets with industrial equipment and periodic action examples (Fig. 1).
2. **Data characterization:** show devices and normal/abnormal examples, then compare dataset statistics and scenario distributions (Fig. 2, Table 1, Fig. 3).
3. **Method explanation:** show the synthetic-to-real training flow, memory, period localization, and reconstruction decoder (Fig. 4); illustrate cycle-position consistency with a sliding window (Fig. 5).
4. **Quantitative validation:** compare frame-level AUC across synthetic/real scenarios (Table 2); evaluate synthetic-to-real transfer and PEFT (Table 3).
5. **Qualitative evidence and ablation:** show anomaly scores under anomalies and normal appearance variations (Fig. 6); isolate periodicity, memory, and sliding-window components (Table 4).

The central graphics are **Fig. 4**, **Table 2**, **Table 3**, and **Table 4**. Figures 1–3 establish why the dataset and periodicity matter; Fig. 5 explains the temporal mechanism; Fig. 6 offers selected qualitative evidence.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 | Why does industrial video require different treatment from human-centric VAD? | Human-centric UCSD/Avenue/ShanghaiTech examples juxtaposed with industrial examples showing multiple anomalous regions and an automatic lifter's periodic action. | Strong motivation for all-frame anomalies and periodicity. Selected examples, not a systematic comparison or frequency analysis. |
| Fig. 2 | 2 | What devices and normal/abnormal variations are included? | Top row: synthetic/real forklift, manual cutter, automatic lifter. Bottom row: normal common period/light change/camera jitter versus abnormal shape/color/location. | Useful visual taxonomy and explicit normal-variation examples. Not exhaustive; no frequency or duration information. |
| Table 1 | 3 | How does IPAD compare with existing datasets? | Dataset comparison by year, frame count, resolution, content, data type, anomaly classes, periodic information. IPAD: 597,979 frames, 2492×988, 39 classes, periodic info. | Establishes industrial video and periodic annotation. Mixes video and image datasets, so frame counts/class counts are not always comparable; does not include duration despite abstract claim. |
| Fig. 3 | 4 | How is the dataset distributed across synthetic and real scenarios? | Two stacked-bar charts for S01–S12 and R01–R04, train/test colors, device legend; vertical axes in frames ×10⁴. | Shows scenario size variation and train/test split. Caption says percentage while axes show frame counts, a caption/encoding mismatch. |
| Fig. 4 | 5 | How does periodicity-aware reconstruction work and how does synthetic data transfer to real data? | Pipeline: synthetic pretraining, Video Swin Transformer encoder, real-data LoRA fine-tuning, memory module, period localization, memory selection, I3D decoder reconstruction. | Main method overview. Shows component placement but not training losses or enough implementation detail for reproduction; prose fills these details. |
| Fig. 5 | 5 | How does sliding-window cycle-position consistency distinguish abnormal from normal sequences? | Timeline of clips with period-localization outputs: abnormal example 4,4,5,3,4; normal example 5,6,7,8,9. | Intuitive explanation of temporal ordering. Schematic example only; no real prediction distribution or error magnitude. |
| Table 2 | 6 | How does the method compare across synthetic and real industrial scenarios? | Frame-level AUC by methods across S01–S12 and R01–R04 plus mean; ours mean 68.6 vs V-Swin-T 66.5, DMAD 62.2, AstNet 61.5, MemAE 61.1, conAE 56.7. | Main quantitative result. Ours is not best in every scenario; no uncertainty or repeated-run variation. |
| Table 3 | 7 | How do synthetic pretraining, real fine-tuning, and PEFT affect transfer? | Several pretrain/fine-tune configurations with R01–R04 scores, mean, fine-tuning time, trainable parameters. Best average 71.3 for S01–S04 pretraining + full fine-tuning on all real data; PEFT few-shot trade-off also shown. | Important transfer narrative. Multiple factors change across rows, so causal attribution is not always isolated; no variability. |
| Fig. 6 | 8 | Does the method detect anomalies while remaining stable under normal lighting and camera variation? | Upper anomaly examples with frame/error map and score curve; lower camera-jitter/light-change examples with Ours and Recon score traces. | Supports claim that periodicity helps suppress false alarms from normal appearance changes. Selected examples; axes/scales are limited in supplied rendering; no explicit failure visualization. |
| Table 4 | 8 | Do periodic information, memory, and sliding window contribute? | Two ablation blocks on synthetic and real data; combined components produce highest displayed AUC. | Direct component ablation. No uncertainty; aggregate synthetic/real results hide scenario variation. |

## 3. Paper-level narrative assessment

### What works

- **The motivation is domain-specific:** Fig. 1 explains why industrial VAD needs all-frame anomaly reasoning and periodic process context.
- **Normal variation is explicitly visualized:** Fig. 2 shows lighting change and camera jitter as normal, not anomalies. This helps readers understand the intended invariance.
- **Dataset characterization is multi-layered:** Fig. 2 (device/examples), Table 1 (dataset comparison), and Fig. 3 (scenario split) answer different questions.
- **The method diagram exposes synthetic-to-real training:** Fig. 4 shows where synthetic pretraining, real fine-tuning, periodic localization, memory, and reconstruction fit.
- **The temporal mechanism is explained with a simple sequence:** Fig. 5 makes cycle-position consistency easy to understand before the equations.
- **Transfer and component ablations are separate:** Table 3 evaluates data-transfer configurations; Table 4 tests periodic components.
- **The paper visualizes normal appearance changes:** Fig. 6 helps connect the periodicity claim to practical false-alarm suppression.

### What is weak or risky

- **Caption/axis mismatch:** Fig. 3's caption says percentages, but the vertical axes show frame counts. This undermines confidence in the exact quantity.
- **Table 1 mixes video and image datasets:** the frame-count comparison is not uniformly meaningful.
- **Dataset statistics do not prove broad coverage:** the paper has four real scenarios, but the table's large frame count may make the dataset look more diverse than the number of physical setups supports.
- **Fig. 5 is schematic:** its cycle positions are illustrative and do not show empirical distributions or error rates.
- **Table 2 contains scenario-level counterexamples:** the mean is best, but some methods outperform the proposed method in individual scenarios.
- **Table 3 changes multiple factors:** pretraining dataset, real-data availability, and fine-tuning strategy vary together.
- **Fig. 6 has no failure case:** it shows intended successes and normal variations, but not a clear false negative or false positive.
- **No explicit visual anomaly-localization map is shown in the main paper:** despite all-frame anomaly motivation, the main qualitative figure emphasizes scores and reconstruction error rather than a detailed localization outcome.

## 4. Transferable lessons

1. **Use a contrast figure to explain why an established benchmark paradigm is insufficient for a new domain.** Fig. 1 makes the industrial/surveillance distinction concrete.
2. **Visualize normal variations as well as anomalies.** Showing lighting and camera jitter as normal helps explain what the method should ignore.
3. **Separate dataset identity, dataset scale, and scenario balance.** One table or image cannot answer all three.
4. **Make chart captions and axes agree exactly.** A percentage caption with a frame-count axis is a serious clarity failure.
5. **Draw the actual data-transfer path in the method overview.** Synthetic pretraining, real fine-tuning, and periodic memory should be explicit.
6. **Use a small sequence to explain temporal consistency, but label it as schematic.** Do not let an illustrative pattern imply empirical reliability.
7. **Show scenario-level results alongside the mean.** A strong average can hide where the method loses.
8. **Design transfer ablations to isolate factors.** If pretraining data and fine-tuning data change together, state the confounding.
9. **Include at least one failure or counterexample visualization.** A paper about reducing false alarms should also show where false alarms or misses remain.

## 5. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=336,498,740,932] |
| Fig. 2 | 2 | [REGION: page=2, bbox=87,67,386,934] |
| Table 1 | 3 | [REGION: page=3, bbox=84,66,415,934] |
| Fig. 3 | 4 | [REGION: page=4, bbox=91,66,317,504] |
| Fig. 4 | 5 | [REGION: page=5, bbox=87,66,445,939] |
| Fig. 5 | 5 | [REGION: page=5, bbox=425,66,626,504] |
| Table 2 | 6 | [REGION: page=6, bbox=85,67,275,932] |
| Table 3 | 7 | [REGION: page=7, bbox=85,67,314,934] |
| Fig. 6 | 8 | [REGION: page=8, bbox=87,67,489,934] |
| Table 4 | 8 | [REGION: page=8, bbox=462,498,670,933] |

## 6. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the source PDF is not stored in the repository.
- No supplementary figures were present in the supplied PDF.
- The dataset has 12 synthetic and four real scenarios, but the frame count alone does not establish physical-scene diversity.
- Figure 3 contains a caption/axis mismatch.
- Table 2 and Table 3 show point estimates without uncertainty.
- Figure 6 is qualitative and contains no explicit failure case.
- The main paper does not provide a detailed spatial localization figure corresponding to its all-frame anomaly motivation.

## 7. Case conclusion

IPAD is a particularly useful industrial VAD visual-storytelling case. Its strongest sequence is Fig. 1–3 (domain motivation and dataset characterization), Fig. 4–5 (periodicity-aware method), and Tables 2–4 (scenario performance, transfer, and component evidence). It also provides a valuable negative design lesson: a caption/axis mismatch can weaken an otherwise informative dataset figure. The paper would be stronger with a clearer visual account of spatial localization and an explicit failure example.
