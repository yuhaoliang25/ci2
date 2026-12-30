# Scientific Figure Review Checklist for VAD Papers

**WP:** WP-004  
**Status:** Draft v0.1  
**Use:** Apply once during figure planning and again after the complete paper draft is assembled. A checked box means the item was actually verified, not merely considered.

## A. Scientific purpose and claim

- [ ] Every figure has one primary reader question.
- [ ] The claim supported by each figure is stated explicitly.
- [ ] The evidence shown is sufficient for that claim.
- [ ] The figure does not imply a stronger result than the experiment establishes.
- [ ] The figure has a distinct role in the paper; it is not redundant with another figure.
- [ ] The figure's limitations or selected-example status are understood.

## B. Problem and task definition

- [ ] Normal and anomalous behavior are visually distinguishable where needed.
- [ ] The scene, camera, device, or process context is clear.
- [ ] Temporal anomalies are shown with temporal context, not only a single frame.
- [ ] The figure makes clear whether the example is a frame, clip, event, track, or full video.
- [ ] Nuisance variation is shown when the method claims to ignore it.
- [ ] Selected examples are labeled as illustrative, not representative evidence.

## C. Method and architecture

- [ ] Inputs, intermediate representations, and outputs are identified.
- [ ] Arrows represent actual data dependencies.
- [ ] Train-time and test-time paths are distinguished.
- [ ] Shared and task-specific modules are clear.
- [ ] The central mechanism is visually emphasized.
- [ ] Losses, score fusion, normalization, and thresholds are shown or referenced clearly.
- [ ] Temporal window length and feature dimensions match the experiments.
- [ ] Conceptual simplifications are labeled as such.
- [ ] A dense overview is split into overview and detail views where necessary.
- [ ] Architecture diagrams agree with equations and implementation text.

## D. Dataset and annotation

- [ ] Number of cameras/scenes/devices is distinguished from number of frames.
- [ ] Total duration and sequence counts are clear where relevant.
- [ ] Anomaly event counts and class counts are not conflated.
- [ ] Train/test split and scenario distribution are visible or stated.
- [ ] Class imbalance is not hidden by an average.
- [ ] Spatial and temporal annotation types are defined.
- [ ] Examples show what labels actually mean.
- [ ] The figure does not imply scene diversity from frame count alone.
- [ ] Dataset comparison tables note incompatible data types or protocols.

## E. Quantitative evaluation

- [ ] Dataset and split are named.
- [ ] Metric definition is clear.
- [ ] Evaluation unit is explicit: frame, event, pixel, region, or track.
- [ ] Threshold policy and matching rule are defined where relevant.
- [ ] Axis labels, units, and ranges are correct.
- [ ] ROC/PR curves have readable legends and baselines.
- [ ] Exact values are available when a plot alone is insufficient.
- [ ] Uncertainty or repeated-run variation is shown where available.
- [ ] Results from prior papers are distinguished from controlled re-runs.
- [ ] Per-scenario results are preserved where the average hides meaningful variation.
- [ ] AUC is not used as a substitute for localization metrics.

## F. Qualitative and localization evidence

- [ ] Input, prediction/reconstruction, and ground truth are aligned.
- [ ] The same crop, scale, and frame identity are used across comparisons.
- [ ] Ground truth and model output use distinct encodings.
- [ ] Heatmaps include numeric scales and semantic definitions.
- [ ] Color mapping is consistent across figures.
- [ ] Temporal plots align scores, frames, and ground-truth intervals.
- [ ] Per-video AUC is not presented as dataset AUC.
- [ ] Selected examples are explicitly labeled as selected.
- [ ] Localization claims are supported by localization-sensitive metrics.
- [ ] Failure cases, false positives, and false negatives are included where relevant.

## G. Ablation and robustness

- [ ] Each ablation varies a clearly identified factor.
- [ ] Multiple factors are not confounded without explicit explanation.
- [ ] Configuration and corresponding outcome are visually adjacent.
- [ ] Proxy-task validation metrics are distinguished from final VAD metrics.
- [ ] Hyperparameter sensitivity is shown across a meaningful range.
- [ ] Robustness conditions and perturbation-generation procedures are described.
- [ ] Multiple scenarios are included where the claim spans multiple conditions.
- [ ] Curves that cross or show exceptions are discussed honestly.
- [ ] A mean improvement is not described as uniform superiority.

## H. Visual encoding and readability

- [ ] Color semantics are defined and stable.
- [ ] Color is not the only way to distinguish critical categories.
- [ ] Legends are readable and do not obscure data.
- [ ] Font sizes and line widths remain legible at final publication size.
- [ ] Panel labels and reading order are clear.
- [ ] The visual hierarchy matches scientific importance.
- [ ] Axes and color bars use explicit units/scales.
- [ ] The figure can be understood without guessing hidden conventions.
- [ ] Visual encodings are not misleading or exaggerated.
- [ ] The figure remains interpretable in grayscale or for common color-vision deficiencies where feasible.

## I. Caption and body-text integration

- [ ] Caption describes exactly what is plotted or drawn.
- [ ] Caption and axes name the same quantity.
- [ ] Every panel is explained.
- [ ] Symbols, colors, abbreviations, and line styles are defined.
- [ ] Dataset, split, scenario, and condition are identified.
- [ ] Ground truth and model outputs are distinguished.
- [ ] Body text introduces the reader question before interpreting the figure.
- [ ] Body text directs attention to the relevant panel.
- [ ] The inference in the text is supported by the actual visual evidence.
- [ ] The text states important caveats and exceptions.

## J. Paper-level visual narrative

- [ ] Figures progress through a coherent reader journey.
- [ ] The opening figure makes the task or central problem understandable.
- [ ] The method overview appears before details that depend on it.
- [ ] Dataset, method, evaluation, and robustness evidence are not confused.
- [ ] Each figure adds a new inference rather than repeating the previous one.
- [ ] The strongest claims have the strongest evidence.
- [ ] The paper includes counterexamples or failure evidence where relevant.
- [ ] The supplement extends the main argument rather than hiding essential evidence.
- [ ] Reading only figure titles/captions/body references still reveals the paper's argument.
- [ ] The complete paper's visual story agrees with its text and claims.

## K. Scientific correctness stop conditions

Do not approve a figure if any of the following remain unresolved:

- [ ] Caption describes a different quantity from the axis.
- [ ] Metric or evaluation unit is mislabeled.
- [ ] Legend does not match the plotted series.
- [ ] Ground truth is visually confused with model output.
- [ ] Color bar or scale is missing where quantitative interpretation depends on it.
- [ ] The figure implies causal attribution from a confounded ablation.
- [ ] The figure implies dataset-wide behavior from a selected example.
- [ ] The figure implies localization from frame-level AUC alone.
- [ ] The figure compares results under materially different protocols without disclosure.
- [ ] The figure's main claim cannot be traced to data or an experiment.

## L. Final sign-off record

| Field | Record |
|---|---|
| Paper / manuscript version | [version] |
| Figure ID | [ID] |
| Reviewer | [role/person] |
| Date | [date] |
| Blocking issues | [none / list] |
| Accepted with caveats | [yes/no + caveats] |
| Evidence/source locator | [dataset, script, table, case ID] |
| Revision commit / version | [reference] |

A figure should be frozen only after all applicable blocking items are cleared and the caption/body integration has been checked in the full manuscript.
