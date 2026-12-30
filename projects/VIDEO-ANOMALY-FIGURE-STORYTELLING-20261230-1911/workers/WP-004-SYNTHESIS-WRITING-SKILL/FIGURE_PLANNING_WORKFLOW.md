# Figure Planning Workflow for Academic Papers

**WP:** WP-004  
**Status:** Draft v0.1  
**Purpose:** A repeatable, author-facing workflow for designing figures as part of a scientific argument. It is intended for future skill implementation and can be used manually now.

## Overview

Do not begin by drawing. Begin by deciding what the paper claims, what the reader must understand, and what evidence supports each claim.

```text
Scientific question
      ↓
Claim inventory
      ↓
Reader-question sequence
      ↓
Evidence inventory and limits
      ↓
Figure-role map
      ↓
Figure briefs
      ↓
Panel composition and visual encoding
      ↓
Captions + body-text integration
      ↓
Paper-level sequence audit
      ↓
Scientific correctness / accessibility audit
      ↓
Revision and freeze
```

## Phase 1 — Build the claim inventory

Read the current paper draft or research plan and list only claims the paper intends to make.

For each claim, record:
- claim ID;
- exact claim wording;
- contribution type (problem, method, dataset, evaluation, robustness, limitation);
- evidence currently available;
- metric or evaluation unit;
- conditions under which the claim is expected to hold;
- known exceptions and missing evidence.

**Do not** write a claim merely because a figure would look good. A claim must come from the scientific work.

### Claim ledger template

| Claim ID | Claim | Evidence required | Evidence available | Boundary / uncertainty | Figure need |
|---|---|---|---|---|---|
| C-01 | [claim] | [what would justify it] | [data/result] | [what it does not show] | [reader question] |

**Gate 1:** If a claim has no evidence, it must be removed, weakened, or assigned a new experiment. Do not try to rescue it with a better-looking figure.

## Phase 2 — Map the reader's questions

For each major claim, ask what the reader needs to understand before accepting it.

Typical VAD questions:
- What counts as normal and anomalous?
- What is the scene, camera, device, or process?
- Why are existing assumptions insufficient?
- What information enters the model?
- How does the proposed mechanism transform that information?
- What exactly is the anomaly score?
- What does the evaluation count: frame, event, pixel, region, or track?
- Does the method work across scenes/scenarios?
- What happens under nuisance variation?
- Where does it fail?

Order the questions by dependency, not by the order in which the author happened to conduct experiments.

**Gate 2:** A reader should not need a later figure to understand an earlier one. If a dependency exists, reorder or add a short orientation.

## Phase 3 — Inventory evidence and its limits

For each claim, inventory the evidence:
- input data and examples;
- ground-truth annotations;
- model outputs;
- quantitative metrics;
- baselines;
- ablations;
- robustness conditions;
- failure cases;
- statistical uncertainty;
- protocol details.

Classify each evidence item:
- aggregate quantitative;
- selected qualitative;
- synthetic/conceptual;
- implementation detail;
- benchmark metadata;
- failure/counterexample.

Record what the evidence cannot establish.

### Evidence inventory template

| Evidence ID | Source | Evidence type | Claim supported | Scope | Limitation |
|---|---|---|---|---|---|
| E-01 | [dataset/result/experiment] | [aggregate/qualitative/etc.] | C-01 | [split/scenario] | [boundary] |

**Gate 3:** Do not design a visual that implies stronger evidence than the experiment provides.

## Phase 4 — Assign figure roles

Create a figure-role map before drawing.

| Planned figure | Primary reader question | Figure role | Evidence IDs | Dependencies | Main-paper or supplement |
|---|---|---|---|---|---|
| Fig. 1 | [question] | [problem/method/data/evaluation/etc.] | E-01, E-02 | None | Main |
| Fig. 2 | [question] | [role] | E-03 | Fig. 1 | Main |

Common roles:
- task/problem framing;
- prior-work gap or metric counterexample;
- method overview;
- architecture/algorithm detail;
- dataset and annotation;
- quantitative comparison;
- qualitative temporal/spatial behavior;
- ablation;
- robustness;
- failure/limitations.

A figure may contain multiple panels, but each panel must contribute to the primary reader question.

**Gate 4:** If two figures answer the same question with the same evidence, combine, differentiate, or remove one.

## Phase 5 — Write a figure brief for every planned figure

Before drawing, complete this short brief.

### Figure brief

**Figure ID / working title:**  
**Primary claim:**  
**Reader question:**  
**Evidence IDs:**  
**What the reader should notice:**  
**What must be directly comparable:**  
**Required axes / labels / units / annotations:**  
**Panel sequence:**  
**Visual encoding and semantic mapping:**  
**Caption must explain:**  
**Body text should introduce:**  
**What this figure does not prove:**  
**Potential misleading interpretation:**  

A brief should specify the intended inference, not dictate every pixel or stylistic choice.

**Gate 5:** If the author cannot explain the figure in one or two sentences without describing its colors or software, the scientific purpose is not yet clear.

## Phase 6 — Design the panel composition

Choose a visual form that matches the evidence:

| Evidence / question | Useful composition | Avoid |
|---|---|---|
| Prediction or reconstruction | Input / prediction / ground truth / error map | Misaligned crops or different frames |
| Temporal localization | Score trace + GT intervals + sampled frames | Score line with no event/time context |
| Spatial localization | Frame + annotation + score map + numeric color bar | Heatmap with no scale or unclear annotation ownership |
| Method dependency | Data-flow diagram with intermediate representations | Boxes/arrows that do not encode actual dependencies |
| Dataset characterization | Scene/device examples + stats + class distribution | One sample frame used as proof of diversity |
| Benchmark comparison | Table plus ROC/PR when threshold behavior matters | One average hiding scenario exceptions |
| Ablation | Configuration matrix adjacent to result | Multiple confounded factors with no explanation |
| Robustness | Condition levels × scenarios with metric | One qualitative nuisance example used as a robustness claim |
| Metric critique | Old/new metric comparison + concrete counterexample | Metric definition without showing its consequences |

Design for a clear reading order:
1. establish the visual object;
2. show the comparison or transformation;
3. highlight the evidence that supports the claim;
4. provide a legend/scale so the reader can interpret it independently.

## Phase 7 — Write caption and body-text integration

The caption should let a reader understand:
- what is shown;
- what each panel represents;
- the meaning of symbols/colors/line styles;
- the dataset/split/condition;
- the metric and unit;
- what is ground truth versus model output;
- any selected-example limitation.

The body text should:
1. introduce the reader question;
2. direct attention to the relevant panel;
3. state the inference supported;
4. state any important caveat or exception.

Do not use the caption to hide a critical methodological definition that belongs in the paper.

### Caption skeleton

> **Figure X. [Short claim-oriented title].** (a) [what is shown and under which condition]. (b) [comparison / transformation]. Colors/markers denote [semantic mapping]. The shaded region indicates [ground-truth interval]. Results are shown for [dataset/split/scenario]. This example illustrates [bounded inference]; it does not represent [important boundary].

Adapt the skeleton to the figure. Do not use boilerplate if it makes the caption longer without adding information.

**Gate 6:** Every symbol, unit, acronym, and evaluation unit must be defined either in the figure or caption.

## Phase 8 — Run the figure-level scientific audit

Check:
- Does the figure show the quantity named in the caption?
- Do axes and units match the text?
- Are scales comparable across panels?
- Are colors consistent and accessible?
- Is ground truth visually distinct from predictions?
- Are examples representative or explicitly labeled selected?
- Are baselines and thresholds identified?
- Does the plot show uncertainty where available?
- Does the visual imply localization, causality, or robustness beyond the experiment?
- Are failure cases and exceptions visible where relevant?

**Hard stop:** A caption/axis mismatch, undefined scale, wrong legend, incorrect data, or misleading metric label is a scientific correctness defect, not a style issue.

## Phase 9 — Run the paper-level narrative audit

Read only the figure titles, captions, and body-text passages that refer to figures, in order. Ask:
- Can the paper's main argument be reconstructed?
- Does each figure answer a new reader question?
- Does the sequence progress from problem to mechanism to evidence?
- Are the strongest claims supported by the strongest evidence?
- Are dataset, method, evaluation, and robustness claims visually separated?
- Are failures and limitations visible?
- Does the supplement extend the main narrative rather than repair it?

Then read the paper normally with figures open. Verify that the visual and textual stories agree.

**Gate 7:** If the figure sequence is confusing when read independently, revise the sequence or the paper structure.

## Phase 10 — Revise and freeze

For each revision:
- record the problem found;
- identify whether it is scientific, evidential, compositional, or stylistic;
- change only the affected design while preserving the scientific meaning;
- re-check caption and body text;
- re-run the figure-level and paper-level audit.

Freeze a figure only when:
- its claim and evidence are stable;
- axes, scales, labels, and annotations are correct;
- caption and body references agree;
- it contributes a distinct role in the paper's visual sequence.

## Recommended working artifacts

For a substantial paper project, maintain:
1. claim ledger;
2. evidence inventory;
3. figure-role map;
4. one brief per figure;
5. figure asset/source register;
6. caption/body integration notes;
7. final figure QA checklist;
8. change log for figure revisions.

This makes figure design auditable and reduces late-stage redesign caused by unclear claims or missing evidence.
