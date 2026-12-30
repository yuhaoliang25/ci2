# Visual-Communication Band Assessment — WP-003

**Corpus:** v0.2 — ten core papers plus two supplementary contrast cases  
**Purpose:** Apply the descriptive bands in WP-002's Selection Rubric to the inspected main-paper visuals and each paper-level figure sequence. This is a teaching-oriented diagnostic, not an aesthetic contest or a numerical paper ranking.

## 1. Rating method and limits

The bands are copied from the project rubric:

- **Exemplary:** the visual is necessary to the argument, its reading path is clear, its encoding is precise, and it advances the paper's reasoning with little ambiguity.
- **Effective:** it communicates the intended point reliably, with minor avoidable friction.
- **Functional:** the information is present but the reader must work harder than necessary; the figure may be crowded, weakly integrated, or only partially explanatory.
- **Problematic:** the visual obscures the claim, invites a misleading inference, hides evidence limitations, or conflicts with the text.
- **Not assessable:** actual figure or context unavailable.

Ratings were assigned from the case notes' PDF-backed figure observations, captions, and body-text context. The label applies to the inspected visual as a communication artifact, not to the scientific validity of the method or the overall quality of the paper. Tables and algorithms are included where they are central visual evidence.

Supplementary materials that were summarized by visual family rather than inspected individually are **not** assigned per-figure bands. Their family-level limitations remain in the corresponding case notes and EVIDENCE_LIMITATIONS.md.

No visual in this sample is rated **Exemplary**. That is deliberate: the inspected papers contain strong and useful figures, but each proposed top candidate has a material caveat (selected examples, incomplete scales, omitted dependencies, dense encoding, or caption/axis mismatch). The absence of an Exemplary label is not a claim that no VAD paper has exemplary figures; it is a bounded judgment about this inspected sample.

## 2. Figure-level assessments

### CORE-01 — Hasan et al. (2016)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Score trace plus event thumbnails gives the abstract regularity score a concrete meaning; still one selected example without threshold or uncertainty. |
| Fig. 2 | Effective | Clear high-level routes and downstream tasks; score calibration and validation of all bundled tasks remain outside the diagram. |
| Fig. 3 | Functional | Layer widths and bottleneck are visible, but the figure is a narrow architecture detail rather than an explanation of temporal semantics. |
| Fig. 4 | Functional | Shows resolution changes and encoder/decoder structure, but is dense and requires prose for readable specifications. |
| Fig. 5 | Effective | Pairs temporal-window choice with training loss and score behavior; only three settings and one selected trace. |
| Fig. 6 | Functional | Training curves show optimization behavior but do not establish held-out generalization. |
| Fig. 7 | Functional | Makes cross-dataset score traces comparable in one view, but selected traces and differing scales limit inference. |
| Fig. 8 | Functional | Input/synthesized-normal/error-map triplet is intuitive, but no numeric color scale supports quantitative reading. |
| Fig. 9 | Functional | Patch-level maps explain the alternative route, but localization is coarse and not quantitatively compared. |
| Fig. 10 | Functional | Time arrows and ordered frames clarify past/future generation, but the evidence is qualitative only. |
| Fig. 11 | Functional | Score traces and event thumbnails connect semantics to scores, but learned irregularity does not consistently match dataset anomaly labels. |
| Fig. 12 | Functional | Makes internal responses visible, but a few filters do not validate semantic interpretations and color scales are absent. |
| Table 1 | Functional | Supplies quantitative detection evidence, but missing baselines and heterogeneous dataset versions weaken direct comparison. |
| Paper-level sequence | Functional | Broad coverage from score intuition to architecture and spatial/temporal examples, but the long sequence is repetitive and visual encodings vary. |

### CORE-02 — Liu et al. (2018)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Aligned input/prediction/ground-truth triplets make prediction error immediately inspectable; examples are selected. |
| Fig. 2 | Effective | Separates appearance, motion, and adversarial pathways in a readable overview; some training details remain in prose. |
| Fig. 3 | Functional | U-Net internals are shown, but labels are dense and disconnected from the task intuition without Fig. 2. |
| Fig. 4 | Functional | Matched normal/abnormal dataset samples provide context, but one frame per class cannot establish temporal diversity. |
| Fig. 5 | Functional | Configuration and outcomes are co-located, but three encodings make the mapping cognitively demanding. |
| Fig. 6 | Functional | Score-gap comparison is clear, but a larger gap is not itself AUC or false-alarm evidence. |
| Fig. 7 | Functional | Ground-truth flow supports comparison, but the missing visible flow-color key weakens independent interpretation. |
| Fig. 8 | Effective | Links PSNR timelines to sampled frames and event intervals; the toy examples remain selected and bounded. |
| Table 1 | Functional | Cross-dataset AUC values are compact and exact, but missing cells and uncertainty limit interpretation. |
| Table 2 | Functional | Compares architecture variants with two metrics, but omits a key condition that must be recovered from prose. |
| Table 3 | Effective | Direct with/without-motion-constraint comparison is low-clutter and tied to the method's claim; no uncertainty is shown. |
| Paper-level sequence | Effective | Compact progression from motivating triplets to method, architecture, benchmark, ablations, and qualitative explanation. |

### CORE-03 — Sultani et al. (2018)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Positive/negative bags, segments, scoring, and ranking loss make weak supervision visible in one diagram. |
| Fig. 2 | Functional | Category grid orients the reader to event types, but selected frames do not establish representativeness. |
| Fig. 3 | Functional | Duration bins reveal skew, but do not show class-specific or test-set distributions. |
| Fig. 4 | Functional | Log-scale video-length plot reveals extreme variation, but the scale requires careful reading. |
| Fig. 5 | Functional | Anomaly fraction per video makes sparsity visible, but video ordering is unexplained and should not be read as a trend. |
| Fig. 6 | Functional | ROC comparison is appropriate, but close curves and a hard-to-distinguish legend reduce readability. |
| Fig. 7 | Effective | Successes, normal clips, and failures are shown with score traces and GT intervals; examples remain selected. |
| Fig. 8 | Functional | Training evolution is easy to follow but uses one video and cannot establish generalization. |
| Fig. 9 | Functional | Confusion matrices expose class confusions, but missing color scale and cell values impede precise reading. |
| Table 1 | Effective | Dataset scale and duration are decomposed into useful dimensions, while representativeness remains unproven. |
| Table 2 | Effective | Event-class counts expose taxonomy and imbalance, but do not show event duration or geometry. |
| Table 3 | Effective | Exact AUC values complement the ROC curves; point estimates have no uncertainty. |
| Table 4 | Functional | False-alarm rate on normal videos answers a distinct question, but threshold comparability is not fully embedded. |
| Table 5 | Functional | Simple accuracy comparison, but it belongs to an auxiliary activity-recognition task, not the primary VAD claim. |
| Paper-level sequence | Effective | Dataset scale/taxonomy, method, aggregate performance, qualitative failures, and auxiliary task are mostly separated into clear roles. |

### CORE-04 — Gong et al. (2019)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Functional | Accessible conceptual contrast, but one memory item simplifies the actual weighted multi-slot read. |
| Fig. 2 | Effective | Explicitly shows query, attention, shrinkage, renormalization, and read path—the actual mechanism. |
| Fig. 3 | Functional | Makes a memory slot tangible, but one selected decoded slot cannot characterize the memory bank. |
| Fig. 4 | Effective | Input, AE reconstruction, and MemAE reconstruction are aligned for a concrete mechanism comparison. |
| Fig. 5 | Functional | Score traces and thumbnails connect time to events, but examples are selected and no threshold is shown. |
| Fig. 6 | Functional | Spatial error maps are intuitive, but a single frame and no localization metric limit the claim. |
| Fig. 7 | Functional | Direct memory-size sensitivity plot, but only one dataset and no uncertainty. |
| Table 1 | Functional | Compact image-AUC comparison, but averages hide class variation. |
| Table 2 | Effective | Video benchmark table includes a meaningful counterexample to blanket superiority claims. |
| Table 3 | Functional | Cross-domain metrics are informative, but the training-label setup requires body-text context. |
| Table 4 | Effective | Component ablation directly tests the memory sparsity mechanism, albeit on one dataset without uncertainty. |
| Paper-level sequence | Effective | Conceptual rationale, actual read mechanism, qualitative examples, benchmarks, and ablations form a coherent mechanism-centered story. |

### CORE-05 — Georgescu et al. (2021)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Problematic | Strong multi-task overview, but the depicted five-frame window conflicts with the seven-frame experimental setting. |
| Fig. 2 | Effective | Score/time/frame linkage makes an Avenue example inspectable; example AUC is not dataset AUC. |
| Fig. 3 | Effective | Provides a second dataset example with the same visual grammar; still a selected video. |
| Table 1 | Functional | Architecture variants are clearly separated, but it is not a performance result and notation needs prose. |
| Table 2 | Functional | Broad benchmark comparison separates object/frame/late-fusion variants, but protocols differ. |
| Table 3 | Effective | Adds RBDC/TBDC beside AUC and exposes a mixed localization result. |
| Table 4 | Functional | Rich task/architecture ablation, but multiple factors are confounded and the table is dense. |
| Paper-level sequence | Functional | Strong multi-task framework and complementary metrics, but a schematic/experiment mismatch and confounded ablations create avoidable friction. |

### CORE-06 — Liu et al. (2021)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Aligned frames and score traces compare flow, prediction, and hybrid behavior; per-video AUC is clearly bounded. |
| Fig. 2 | Effective | Makes the critical dependency—reconstructed flow conditions the CVAE predictor—visible. |
| Fig. 3 | Functional | Contrasts memory/skip variants, but gives design rationale rather than empirical evidence. |
| Fig. 4 | Functional | Toy MNIST reconstructions make memory constraints tangible, but are distant from the video task. |
| Fig. 5 | Functional | Multiple score traces align to frames and GT intervals, but remain selected videos. |
| Fig. 6 | Functional | Spatial prediction-error comparison is inspectable, but selected frames and no localization metric limit inference. |
| Fig. 7 | Effective | Explicit failure example makes a model boundary visible; the proposed cause is not experimentally isolated. |
| Table 1 | Functional | Broad AUC comparison, but prior-paper results may use heterogeneous protocols. |
| Table 2 | Effective | Crossed flow/prediction variants directly test the proposed component dependency, within Ped2 only. |
| Paper-level sequence | Effective | Motivation → coupled mechanism → design variants → benchmark → qualitative behavior → failure is coherent and technically grounded. |

### CORE-07 — Street Scene (2020)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | A concrete camera view grounds the single-scene benchmark, while not pretending to show diversity. |
| Fig. 2 | Functional | Makes spatiotemporal patches concrete, but its non-overlap schematic differs from experimental overlapping patches. |
| Fig. 3 | Functional | Foreground-mask construction is visible, but sensitivity to background modeling is not quantified. |
| Fig. 4 | Functional | Track/region ROC makes the new protocol visible, but axis extent exceeds the 0–1 interval used for legend AUC. |
| Fig. 5 | Effective | Traditional frame/pixel ROC provides a direct contrast to the new criteria. |
| Fig. 6 | Functional | Positive detection overlay is intuitive, but one frame does not establish reliability. |
| Fig. 7 | Effective | Concrete example explains how spatial criteria count detections and false positives. |
| Fig. 8 | Effective | Counterexample makes the weakness of frame-level scoring immediately visible. |
| Table 1 | Effective | Separates frames, events, annotations, resolution, and other benchmark dimensions. |
| Table 2 | Effective | Event taxonomy and counts expose class imbalance. |
| Paper-level sequence | Effective | Strong argument from scene and data taxonomy to evaluation criteria and concrete counterexamples. |

### CORE-08 — IPAD (2024)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Contrasts conventional and industrial video to motivate a domain-specific problem. |
| Fig. 2 | Effective | Shows device diversity and normal nuisance variation, including lighting/camera changes. |
| Fig. 3 | Problematic | Caption describes percentages while axes encode frame counts, changing the apparent measured quantity. |
| Fig. 4 | Functional | Communicates synthetic-to-real architecture, but the pipeline is dense and needs prose. |
| Fig. 5 | Functional | Cycle-position schematic makes periodic consistency intuitive, but is not an empirical measurement. |
| Fig. 6 | Functional | Score traces compare abnormal and normal appearance variation, but examples are selected. |
| Table 1 | Effective | Dataset comparison includes periodic-information coverage and annotation distinctions. |
| Table 2 | Effective | Scenario-level results preserve nonuniform performance. |
| Table 3 | Functional | Transfer comparison is useful but combines multiple factors and requires protocol context. |
| Table 4 | Functional | Ablation tests key components but does not fully isolate every interaction. |
| Paper-level sequence | Functional | Good industrial framing and scenario evidence, but a caption/axis mismatch and lack of explicit failure cases weaken the visual argument. |

### CORE-09 — INFP (2025)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Domain-specific contrast links industrial sparsity, periodicity, and lighting to the problem. |
| Fig. 2 | Functional | Frequency motivation is intuitive, but axes/units/aggregation are not explicit enough for quantitative interpretation. |
| Fig. 3 | Functional | Detailed frequency/spatiotemporal architecture, but many signal-processing blocks make the diagram dense. |
| Fig. 4 | Functional | ROC plot gives threshold behavior for one scenario only. |
| Fig. 5 | Functional | Heatmaps illustrate anomaly types with a scale, but no localization metric validates localization claims. |
| Fig. 6 | Functional | Links a selected score trace to video frames, but one video cannot establish general event behavior. |
| Fig. 7 | Effective | Four-scenario low-light curves provide a useful robustness view, with crossings and exceptions visible. |
| Table 1 | Effective | Preserves 16 scenario results and makes average-vs-exception differences visible. |
| Table 2 | Effective | Direct fusion/filter ablation keeps configurations adjacent to outcomes. |
| Paper-level sequence | Functional | Conceptual motivation, architecture, scenario tables, qualitative examples, and robustness are present, but frequency plots lack measurement detail and no failure case is shown. |

### CORE-10 — MULDE (2024)

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Makes object/frame-centric operating modes and train/test flow clear. |
| Fig. 2 | Effective | Synthetic Gaussian example makes the log-density vs gradient-norm distinction intuitive; its synthetic status must remain explicit. |
| Algorithm 1 | Effective | Bridges equations and implementation with a reproducible sequence of training steps. |
| Fig. 3 | Functional | Score trace aligns frames and GT intervals, but one selected video and boundary interpretation limit inference. |
| Fig. 4 | Problematic | Axis label says percent while ticks are decimal fractions, creating a unit mismatch. |
| Table 1 | Effective | Separates object-centric results and reports micro/macro metrics. |
| Table 2 | Effective | Distinguishes frame-centric feature regime from object-centric evaluation. |
| Table 3 | Effective | Shows dataset-dependent regularization rather than hiding it behind one chosen beta. |
| Table 4 | Functional | Architecture grid is compact but covers one dataset and limited configurations. |
| Paper-level sequence | Functional | Conceptual model, synthetic motivation, algorithm, benchmarks, and ablations form a sound structure, but localization evidence is more visible in the supplement and Fig. 4 has a correctness defect. |

### SEC-09 — Hu et al. (2025), Noise-Resistant VAD

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Makes the background-noise failure mode concrete with matched ground-truth/error-map rows; raw totals across different datasets are not comparable. |
| Fig. 2 | Effective | Shows the coupled prediction and reconstruction stages and their data flow. |
| Fig. 3 | Effective | Exposes similarity, aggregation, and memory-update matrices rather than hiding them in a memory block. |
| Fig. 4 | Functional | Score-gap metric is printed clearly, but no uncertainty is shown and it is not AUC. |
| Fig. 5 | Functional | Score traces align with a burglary video and GT intervals, but the example is selected. |
| Paper-level sequence | Effective | Progresses from a specific nuisance problem to a two-stage method, inspectable memory mechanism, aggregate score gap, and temporal example. |

### SEC-10 — Li et al. (2025), Phys-AD

| Visual | Band | Evidence-based rationale |
|---|---|---|
| Fig. 1 | Effective | Object → interaction → failure is a strong opening explanation of a physical video-anomaly task. |
| Fig. 2 | Functional | Perceive → Interact → Reason is clear as a conceptual task model, but not proof of evaluated model capability. |
| Fig. 3 | Functional | Interaction catalogue communicates breadth, but small panels/arrows are hard to inspect. |
| Fig. 4 | Problematic | Persistent/intermittent panel labels conflict with part of the caption. |
| Fig. 5 | Effective | Data-collection setup clarifies acquisition apparatus and modes. |
| Fig. 6 | Functional | Annotation/evaluation pipeline is explicit, but workflow is not quantitative outcome evidence. |
| Table 3 | Effective | Dataset size, categories, and split statistics complement the visual task framing. |
| Table 4 | Functional | Category-level AUROC preserves variation, but the overall result remains modest and should not be read as universal model capability. |
| Table 5 | Functional | Separates PAEval components, but the table—not Fig. 6—carries the quantitative explanation results. |
| Paper-level sequence | Effective | Task premise, interaction diversity, temporal failure, acquisition, and evaluation are sequenced coherently; caption inconsistency is a notable defect. |

## 3. Cross-paper takeaways from the bands

1. **Effective figures are role-specific, not necessarily decorative.** Street Scene's counterexample, Sultani's dataset sequence, Liu21's dependency diagram, IPAD's nuisance examples, and Hu25's background-error contrast each solve a different reader problem.
2. **The most common weak point is evidential boundary, not visual aesthetics.** Selected clips, toy distributions, point estimates without uncertainty, and uncalibrated heatmaps recur.
3. **Problematic ratings cluster around correctness mismatches.** Georgescu Fig. 1 (illustrative vs experimental window), IPAD Fig. 3 (caption vs axis), MULDE Fig. 4 (percent vs decimals), and Phys-AD Fig. 4 (caption vs panel labels) are concrete audit examples.
4. **A strong paper can contain both effective and problematic visuals.** Do not assign a blanket quality label to a paper without preserving figure-level variation.
5. **No figure in this sample receives Exemplary.** The sample offers many effective and functional teaching examples, but the observed caveats prevent a defensible top-band judgment under the project's own strict definition.

## 4. Boundaries

- These bands reflect the current case notes and PDF-backed reader inspection, not independent re-rendering or experimental replication.
- Supplementary figures summarized by family are not individually rated.
- SEC-10 is adjacent video-based industrial anomaly detection, not a conventional surveillance-VAD paper.
- A Problematic visual does not imply the paper's method or scientific contribution is invalid; it means the visual communication artifact has a specific defect.
- Ratings are descriptive and should be revisited if a higher-resolution source or corrected paper version changes the evidence.
