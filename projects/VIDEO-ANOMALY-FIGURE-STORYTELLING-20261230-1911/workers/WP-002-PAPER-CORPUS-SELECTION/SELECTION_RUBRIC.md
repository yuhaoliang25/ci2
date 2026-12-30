# Selection Rubric — Video Anomaly Detection Figure-Storytelling Corpus

**Status:** Accepted rubric v1.0; applied to corpus v0.2 selection and WP-003 descriptive visual-quality bands.  
**Owner:** WP-002  
**Purpose:** Select papers for learning from their scientific visual communication, not merely papers that are famous or aesthetically attractive.

## 1. Two separate judgments

Do not conflate:

1. **Scientific / corpus value:** Is this a credible and useful VAD paper for the research corpus?
2. **Visual communication value:** Does the actual paper use figures effectively to communicate claims and construct a reader journey?

The first can be assessed from verified bibliographic records, task/method context, and evidence. The second requires opening actual figures, captions, and relevant body text. Until that inspection happens, visual communication value is **unknown**, not presumed high or low.

## 2. Eligibility and classification

Every candidate receives one primary class:

- **Core VAD:** video anomaly detection is the paper's actual task.
- **VAD dataset / benchmark / evaluation:** the paper contributes data, annotation, metrics, or evaluation protocols for VAD.
- **Industrial / process VAD:** VAD in a real or simulated industrial process.
- **Adjacent task context:** procedural error recognition, action understanding, tracking, image anomaly detection, or process monitoring without VAD as the actual task.
- **Survey / review:** useful for field mapping and candidate discovery, not a substitute for primary-paper figure analysis.

A paper classified as adjacent task context must not silently count toward the core VAD coverage requirement.

## 3. Scientific / corpus-value dimensions

Use the following dimensions as a structured judgment. Do not add them into one opaque score.

| Dimension | What to inspect | Strong evidence | Weak evidence / warning |
|---|---|---|---|
| Task relevance | Is the task genuinely video anomaly detection? | Explicit anomalous-event or anomalous-segment detection in video | Image-only anomaly localization, action recognition without anomaly detection, generic process-state prediction |
| Research significance | What contribution did the paper make? | Clear problem/method/dataset/metric contribution with evidence of uptake or influence | Venue/citation count alone; unclear contribution; unsupported claims |
| Evidence quality | Are experiments and claims credible? | Appropriate data, baselines, ablations, transparent protocol, limitations | Leakage, incomparable metrics, cherry-picked examples, unclear splits |
| Methodological coverage | Which VAD family or problem does it represent? | Adds a distinct modeling or evaluation perspective | Near-duplicate of already selected method without a useful contrast |
| Domain/data coverage | Which video setting and anomaly type does it cover? | Broadens domain, scene, event, or dataset coverage | Repeatedly samples the same narrow benchmark or application |
| Publication status | Is it peer-reviewed, a preprint, or a survey? | Verifiable venue/version and stable source | Unclear venue, metadata mismatch, preprint treated as peer-reviewed |

## 4. Actual-figure / visual-narrative dimensions

Only apply these after opening the actual figure, caption, and relevant body text. For each figure and for the paper-level sequence, record evidence and a short rationale.

| Dimension | Diagnostic question |
|---|---|
| Claim-to-visual alignment | What exact claim or distinction does the figure make visible? Is the visual evidence sufficient for that claim? |
| Reader question | What question does the figure answer at this point in the paper? |
| Narrative role | Does it define the problem, establish data, explain a method, validate a claim, compare alternatives, or expose a limitation? |
| Composition and hierarchy | Is there a clear reading order? Are panels grouped and weighted according to importance? |
| Visual encoding | Are color, shape, line, scale, arrows, axes, and legends semantically consistent and interpretable? |
| Temporal / spatial reasoning | Are time, event order, localization, motion, and uncertainty represented without ambiguity? |
| Evidence integrity | Does the figure avoid misleading scales, hidden baselines, cherry-picked examples, or exaggerated implications? |
| Caption and text integration | Does the caption explain the visual logic, and does the body text guide the reader to the intended inference? |
| Paper-level sequence | Do figures build on one another, or are they isolated illustrations with repeated information? |
| Cognitive efficiency | Does the figure reduce explanation burden, or does it require the reader to reconstruct too much? |
| Transferability | What principle could another author reuse, and under what boundary conditions? |

### Descriptive visual-communication bands

These bands are diagnostic labels, not a beauty score:

- **Exemplary:** the visual is necessary to the argument, its reading path is clear, its encoding is precise, and it advances the paper's reasoning with little ambiguity.
- **Effective:** it communicates the intended point reliably, with minor avoidable friction.
- **Functional:** the information is present but the reader must work harder than necessary; the figure may be crowded, weakly integrated, or only partially explanatory.
- **Problematic:** the visual obscures the claim, invites a misleading inference, hides evidence limitations, or conflicts with the text.
- **Not assessable:** actual figure or context unavailable.

A paper can contain both exemplary and problematic figures. Do not assign one blanket quality label to the entire paper without figure-level evidence.

## 5. Teaching value and contrast

The corpus should intentionally include:
- papers with clear problem-definition figures;
- papers with strong method/architecture explanations;
- papers that visualize temporal reasoning or event localization;
- dataset/benchmark papers with informative sample, annotation, and protocol figures;
- papers with convincing qualitative and quantitative evidence;
- papers with clear ablation or diagnostic figures;
- papers whose figures are confusing, overloaded, or evidentially weak, if they teach a concrete anti-pattern.

Do not select only the visually polished examples. A weak figure can be a valuable teaching case if the paper's scientific context and exact failure are inspectable.

## 6. Corpus composition and selection policy

1. Build a candidate matrix before choosing the core corpus.
2. Select a **core deep-analysis set** for full paper/figure inspection and a **secondary contrast set** for selected figures or specific design roles.
3. Ensure the core set covers multiple methodological families and figure roles. Do not let the existing sewing-focused library dominate.
4. Prefer candidates with accessible full text and legible actual figure pages for deep analysis. Keep inaccessible but important papers as bounded context or deferred candidates.
5. Avoid selecting several papers that all teach the same visual lesson unless the comparison is itself useful.
6. Do not force equal counts per stratum; explain the literature distribution and resulting imbalance.
7. Keep surveys as navigation aids and field maps; the visual analysis itself must be grounded in primary papers.
8. Record all inclusion, deferral, and exclusion decisions with a reason.

## 7. Decision record required for each candidate

For each paper, record:
- Stable identity: title, full author list, year, venue/publication status, DOI/arXiv or publisher URL.
- Primary classification from Section 2.
- Main contribution and relevant VAD family.
- Research-significance rationale and evidence basis.
- Method/domain/figure-role strata it helps cover.
- Full-text status and actual access check.
- Figure/page/caption/body-context access status.
- Provisional teaching value (before figure inspection) and final teaching value (after inspection).
- Decision: core / contrast / deferred / excluded.
- Reason and any unresolved uncertainty.

## 8. Corpus freeze and change control

A corpus version can be frozen only when:
- the selection rationale is complete;
- core papers have stable bibliographic identities;
- the intended coverage across methods, domains, and figure roles is explicit;
- actual figure access is confirmed or its limitation is accepted and bounded;
- duplicates and adjacent-task papers are clearly classified.

Reopen a frozen corpus only for a material coverage gap, incorrect bibliographic identity, inaccessible or unusable figure evidence, a contradiction, or a user-directed scope change. Record the reason and version change.
