# SEC-10 — Li et al. (2025): Physics-Grounded Anomaly Detection (Phys-AD)

**Corpus ID:** SEC-10  
**Classification:** Video-based industrial physical-interaction anomaly detection; adjacent contrast case, not counted as conventional surveillance VAD.  
**Full identity:** Wen-Qiao Li, Yao Gu, Xintao Chen, Xiao-Hao Xu, Ming Hu, Xiao-Nan Huang, Ying-Na Wu, “Towards Visual Discrimination and Reasoning of Real-World Physical Dynamics: Physics-Grounded Anomaly Detection,” CVPR 2025.  
**DOI:** https://doi.org/10.1109/CVPR52734.2025.02831  
**Corpus version:** 0.2  
**Inspection source:** Undermind PDF-backed full-text reader, cite key [Li25d], Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Main-paper Figures 1–6 and Tables 3–5, including captions and relevant introduction/dataset/evaluation text.  
**Inspection status:** PDF-backed figure/page-region analysis; raw PDF and screenshot crops are not archived in the repository.

## 1. Task boundary and argument reconstructed from the visual sequence

Phys-AD introduces a real-world, physics-grounded video dataset for industrial anomaly detection. It argues that static, semantically simple image-anomaly datasets do not capture situations where a detector must relate object properties, physical interactions, and observed outcomes. The dataset contains more than 6,400 videos across 22 object categories and 47 anomaly types, with interactions performed using a robot arm or motor. The paper evaluates unsupervised AD, weakly supervised AD, and video-understanding systems, and introduces PAEval for explanation quality.

This is video-based industrial anomaly detection and therefore useful to the broader visual-storytelling study. It is not a conventional surveillance-VAD paper; keep that task distinction visible.

The figure sequence moves through:

1. **Task premise:** object → interaction → dynamic failure examples (Fig. 1).
2. **Human-like reasoning concept:** Perceive → Interact → Reason (Fig. 2).
3. **Interaction diversity:** object-specific manipulation/action catalogue (Fig. 3).
4. **Temporal failure taxonomy:** persistent versus intermittent failures (Fig. 4).
5. **Data collection:** robot arm, cameras, lights, and motorized setups (Fig. 5).
6. **Annotation and evaluation:** LLM-assisted annotation and VLM/LLM evaluation pipeline (Fig. 6).

Quantitative evidence is primarily in Tables 3–5, not in the figures. Table 3 describes dataset scale and splits; Table 4 reports video-level AUROC by category and method; Table 5 reports PAEval components.

## 2. Figure-by-figure analysis

| Graphic | PDF page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 | Why does anomaly detection require watching an object interact, rather than inspecting a static image? | Three columns show object, applied interaction, and time-sequenced video states. Three rows show bottled water, gear assembly, and rubber band examples; abnormal outcomes are labeled water leak, misalignment, and crack. Directional marks indicate interaction. | Strong opening figure: the reader can trace object → action → failure in one view. It is qualitative and compresses each interaction into selected snapshots; it is not a measured performance result. |
| Fig. 2 | 2 | What sequence of capabilities would a human-like detector need? | A ball and the question “Is this ball normal?” introduce a human reasoning sequence: recognize physical attributes, squeeze the ball, judge behavior. The agent sequence below is Perceive → Interact → Reason. | Clear conceptual task model. It is not an experimental result and does not demonstrate that the tested systems actually execute the depicted actions or reasoning. |
| Fig. 3 | 4 | What kinds of interactions expose different objects' physical behavior? | Grid of object categories (e.g., U Disk, zipper, bearings, sticky roller, fan, rubber band, gear assembly, bottled water, screw, hinge, ball). Colored arrows indicate motion direction and interaction axes; legend explains the encodings. | Communicates breadth of interaction types. Small object panels and arrows make individual actions hard to inspect at a glance; the figure does not show anomaly frequency or performance. |
| Fig. 4 | 4 | Does a failure persist throughout an interaction or emerge intermittently? | Panel (a): U Disk labeled persistent, contrasting normal rotation with a disk stuck over time. Panel (b): sticky roller labeled intermittent, working initially and then breaking. | The clearest focused temporal-failure illustration. **Caption mismatch:** the panel labels show the U Disk as persistent and sticky roller as intermittent, but the caption also cites a “permanent malfunction” of the sticky roller as a persistent example. The panel labels and the caption's later description of breakage after initial operation are more consistent with the displayed examples. |
| Fig. 5 | 5 | What equipment and setup produced the interaction videos? | Panel (a) depicts a UR5 robotic arm, camera, line-light source, and toothpaste manipulation. Panel (b) depicts a camera with a servo/motor-driven U Disk and fan. | Useful data-collection schematic. It explains acquisition conditions, not sample footage or detector performance. The text reports 1080p capture at 60 FPS. |
| Fig. 6 | 6 | How are richer anomaly labels and VLM explanations generated and evaluated? | Upper part: LLM-based data agent receives video, anomaly state, prompt, and human-annotated physical priors, then produces anomaly state, physical-dynamics description, anomaly type, and explanation. Lower part: VLM outputs classification, content description, and cause explanation; an LLM-based evaluation agent computes PAEval. | Makes the annotation/evaluation pipeline visible. It is a process diagram, not quantitative proof of detection or reasoning quality; the actual scores are in Table 5. |

## 3. Tables that complete the visual story

- **Table 3 (PDF p. 5):** dataset scale and splits: 2,400 training videos and 4,034 test videos across 22 categories, 49 object types, and 47 defect types; test set includes 1,198 normal and 2,836 abnormal videos. This supports dataset-scale claims, not model performance.
- **Table 4 (PDF p. 7):** video-level AUROC by category and method. The best reported average is 0.669 for MNAD.r; Video-LLaMA averages 0.523. This is the quantitative counterpart to the claim that current methods struggle on physics-grounded videos.
- **Table 5 (PDF p. 8):** PAEval's classification, description, and explanation components. Video-LLaMA has the highest shown classification (0.523) and explanation (0.303) scores; Video-LLaVA has the highest description score (0.219).

The figures establish what the task and data look like; the tables establish dataset scale and evaluation outcomes. Do not attribute the table values to the conceptual diagrams.

## 4. Paper-level narrative assessment

### What works

- **The opening visual is claim-bearing:** Fig. 1 turns a broad physical-reasoning motivation into an inspectable object–interaction–outcome sequence.
- **The temporal failure taxonomy is explicit:** Fig. 4 distinguishes persistent from intermittent failure, a useful distinction that static image examples cannot communicate.
- **Dataset construction is not hidden:** Fig. 5 makes acquisition apparatus and collection modes visible.
- **The paper separates task definition from system/evaluation design:** Fig. 2 is conceptual, while Fig. 6 explains annotation and evaluation infrastructure.
- **Figures and tables have complementary roles:** qualitative task explanation is followed by dataset-scale and model/evaluation tables.

### What is weak or risky

- **Figure 4's caption is internally inconsistent** about the sticky roller's persistent/intermittent status.
- **Figure 3 is dense at small scale:** the interaction catalogue communicates breadth but not each action's mechanics clearly.
- **Conceptual diagrams can be mistaken for implemented model capabilities:** Fig. 2 shows a human-like process, not proof that evaluated models perform those steps.
- **Figure 6 is a pipeline diagram, not evidence of explanation accuracy:** PAEval values must be read from Table 5.
- **Selected examples do not establish category representativeness:** Fig. 1 is a task illustration, not a statistical summary.

## 5. Transferable lessons

1. **For interaction-dependent anomalies, use an object → interaction → observed outcome sequence.** This can make the task intelligible before the reader encounters a model.
2. **Use a dedicated temporal-failure figure when persistence versus intermittency matters.** A single anomalous still frame cannot show when a failure begins or whether it persists.
3. **Separate conceptual capability diagrams from implemented model architecture.** Label human-like or idealized reasoning as a task concept, not a tested model pathway.
4. **Show the data-collection setup when acquisition conditions materially shape the benchmark.**
5. **Keep annotation/evaluation pipelines distinct from quantitative evaluation results.** A workflow diagram explains how scores are generated; tables report the scores.
6. **Audit captions against panel labels.** Figure 4 demonstrates that a single caption inconsistency can undermine an otherwise clear temporal taxonomy.

## 6. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=232,74,637,927] |
| Fig. 2 | 2 | [REGION: page=2, bbox=74,74,461,507] |
| Fig. 3 | 4 | [REGION: page=4, bbox=72,75,484,925] |
| Fig. 4 | 4 | [REGION: page=4, bbox=458,74,776,924] |
| Fig. 5 | 5 | [REGION: page=5, bbox=72,75,273,506] |
| Fig. 6 | 6 | [REGION: page=6, bbox=69,74,502,505] |
| Table 3 | 5 | [REGION: page=5, bbox=72,497,378,923] |
| Table 4 | 7 | [REGION: page=7, bbox=71,74,487,923] |
| Table 5 | 8 | [REGION: page=8, bbox=71,74,212,501] |

## 7. Evidence limitations

- Inspection is based on the PDF-backed full-text reader; the raw PDF is not stored in the repository.
- Figures 1–4 are qualitative/conceptual; they do not demonstrate detector performance.
- Fig. 3's small object/action panels limit close inspection of each interaction.
- Fig. 4 contains a caption/panel-label inconsistency.
- Fig. 6 depicts annotation/evaluation flow; quantitative PAEval outcomes are in Table 5.
- The paper is video-based industrial physical-interaction anomaly detection, not a conventional surveillance-VAD benchmark. It is included as a clearly labeled contrast case.

## 8. Case conclusion

Phys-AD is a strong adjacent video-based case for visualizing task definition, physical interaction, temporal failure modes, data acquisition, and explanation evaluation. Its most effective teaching examples are Fig. 1 (object–interaction–outcome framing) and Fig. 4 (persistent versus intermittent failure). The case also teaches an important caution: conceptual diagrams, selected examples, and evaluation pipelines must not be mistaken for empirical model-performance evidence.
