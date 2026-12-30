# Proposed Skill Module Outline — Scientific Figure Planning and Visual Narrative

**WP:** WP-004  
**Status:** Proposed outline only; not installed or adopted  
**Intended future home:** Academic-writing skill collection, subject to later user approval and framework integration.  
**Evidence base:** Ten core VAD case studies, two supplementary contrast cases, and WP-004 synthesis documents.

## 1. Skill purpose

Help an AI or researcher plan, design, revise, and audit scientific figures as part of a paper's argument. The skill should prioritize scientific correctness, evidence strength, reader cognition, and paper-level visual narrative over decorative styling.

## 2. Trigger conditions

Invoke when the user asks to:
- plan figures for a paper or thesis;
- improve a scientific diagram, chart, or multi-panel figure;
- organize the visual narrative of a manuscript;
- review whether figures support the paper's claims;
- create a figure list or figure-role map;
- revise captions and figure-related body text;
- diagnose misleading, confusing, or redundant scientific graphics.

Do not trigger for generic illustration requests unless the user explicitly connects them to scientific communication.

## 3. Required inputs

Ask only for missing information that materially affects the work:
- research question and intended contribution;
- current claims or manuscript draft;
- experiments/data/metrics and their limitations;
- target venue or page/figure constraints, if known;
- existing figures, source assets, or code, if available.

If the user has already supplied a manuscript or project files, inspect them before asking the user to repeat information.

## 4. Core operating principles

1. Start with scientific claims and reader questions, not software or style.
2. Build a claim-to-evidence map before assigning figure roles.
3. Separate conceptual illustrations, qualitative examples, aggregate metrics, and implementation details.
4. Make information dependencies explicit in method diagrams.
5. Keep figure encodings semantically consistent and quantitatively defined.
6. Show normal variation, failures, and exceptions when they affect the claim.
7. Preserve the distinction between frame-, event-, pixel-, region-, and track-level evaluation.
8. Distinguish dataset scale from scene/device diversity.
9. Use captions and body text as part of the visual narrative.
10. Verify the complete paper-level sequence, not only individual figures.

## 5. Workflow

### Stage A — Recover scientific context
- Read the user brief and manuscript.
- Extract contribution, scope, non-goals, claims, datasets, metrics, and known limitations.
- Identify unsupported or ambiguous claims.

### Stage B — Build claim and evidence ledgers
- Create a claim ledger.
- Map each claim to data, experiments, baselines, and metrics.
- Record what each evidence item cannot prove.
- Identify evidence gaps that require new experiments rather than new graphics.

### Stage C — Plan visual narrative
- Map reader questions and dependencies.
- Choose a sequence appropriate to contribution type: method, dataset, benchmark, theory, or application.
- Assign one primary argumentative job to each figure.
- Identify redundant or missing figure roles.

### Stage D — Draft figure briefs
For each figure, record:
- figure ID and working title;
- primary claim and reader question;
- evidence sources;
- panel sequence;
- axes/units/labels;
- visual encoding and semantic mapping;
- caption/body-text integration;
- limitations and likely misreadings.

### Stage E — Design and iterate
- Select visual form based on evidence type.
- Separate overview and detailed architecture where needed.
- Keep panel comparisons aligned.
- Add scales/legends and ensure semantic consistency.
- Produce original layouts; do not copy protected figure assets.

### Stage F — Review and audit
- Check scientific correctness and evidence strength.
- Check axes, units, labels, legends, color semantics, and caption consistency.
- Check that qualitative examples are not over-generalized.
- Check that the paper-level figure sequence tells a coherent story.
- Record unresolved limitations and approval gates.

## 6. Expected outputs

Depending on task scope:
- claim ledger;
- evidence inventory;
- figure-role map;
- per-figure design briefs;
- figure sequence / storyboard;
- original figure layouts or diagrams;
- caption drafts and body-text references;
- figure-level review checklist;
- final paper-level visual narrative audit.

For large projects, store these in durable project files and update them during the work rather than waiting until the end.

## 7. Validation rules

The skill must fail or request revision when:
- a figure's main claim has no supporting evidence;
- a caption and axis describe different quantities;
- a heatmap lacks the scale needed for quantitative interpretation;
- a frame-level metric is used to claim event/region localization;
- an ablation changes multiple factors but is described as isolating one;
- selected examples are presented as representative;
- the paper's visual sequence hides a key limitation or evaluation boundary.

## 8. Autonomy and user interaction

- The skill may independently extract claims, draft figure maps, propose layouts, and identify inconsistencies.
- It should not invent missing experimental results, data, or metrics.
- It may recommend that a claim be weakened or a missing experiment be added.
- It should ask the user only at substantive scope or scientific-decision boundaries, not for routine layout choices.
- If the user authorizes autonomous execution, continue iterating and persist work in the project's durable workspace.

## 9. Evidence and provenance requirements

- Every figure recommendation should link to the claim/evidence it serves.
- Literature-derived principles should include paper/figure/page provenance.
- Distinguish direct visual observation from inferred author intent.
- Record when an example is synthetic, selected, or based on an inaccessible source.
- Never claim that an actual figure was inspected if only metadata, caption, or abstract was available.

## 10. Future integration work (not performed)

Before installing this as a reusable skill:
1. Compare the outline with the current Academic Writing skill architecture and templates.
2. Check for existing figure-planning, manuscript-review, and visualization skills to avoid duplication.
3. Decide whether the skill should be one module or separate planning/review modules.
4. Add examples and validation prompts from the VAD case corpus.
5. Run a trial on a different scientific domain to test transferability.
6. Obtain user approval before upstream framework integration.

This file is a design proposal, not an assertion that a skill has been created, installed, or activated.
