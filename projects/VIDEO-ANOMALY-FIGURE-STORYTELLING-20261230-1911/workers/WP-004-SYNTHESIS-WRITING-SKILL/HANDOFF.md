# WP-004 Handoff

**Status:** COMPLETE_PENDING_INTEGRATED_AUDIT  
**Last updated:** 2026-12-30 20:29 +08:00  
**Parent project:** `projects/VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911/`  
**Branch:** `research/video-anomaly-figure-storytelling-20261230-1911`  
**PR:** https://github.com/yuhaoliang25/ci2/pull/1 (draft)  
**Evidence corpus:** WP-002 corpus v0.1; WP-003 ten core case notes.

## Objective and boundary

Translate the ten paper-level figure analyses into a practical framework for academic writing. The output must explain how to design figures as part of a scientific argument, not merely how to make attractive images.

## Inputs read

- Project Charter, Master Control, Requirement Ledger, Integration Plan.
- WP-002 selection rubric, candidate matrix, corpus v0.1, exclusion log.
- WP-003 case notes CORE-01 through CORE-10.
- WP-003 figure index, cross-paper matrix, evidence limitations.

## Current evidence base

Ten core papers cover:
- foundational temporal regularity and future-frame prediction;
- weakly supervised VAD and dataset design;
- memory-augmented reconstruction;
- self-supervised/multi-task VAD;
- hybrid motion/appearance modeling;
- benchmark/evaluation-protocol design;
- industrial periodic video anomaly detection;
- frequency-prioritized industrial VAD;
- multiscale probabilistic density estimation.

The case corpus shows both useful visual communication patterns and recurring weaknesses: selected qualitative examples mistaken for broad evidence, architecture diagrams that hide dependencies, metric/axis ambiguity, missing uncertainty, weak failure analysis, and supplementary-only localization metrics.

## Completed

- Read the full WP-004 plan and updated it with exact input paths, ownership, procedure, and acceptance criteria.
- Created this handoff.
- Created all six required synthesis outputs:
  - `VISUAL_NARRATIVE_MODEL.md`
  - `FIGURE_DESIGN_PRINCIPLES.md`
  - `FIGURE_PLANNING_WORKFLOW.md`
  - `REVIEW_CHECKLIST.md`
  - `WORKED_EXAMPLES.md`
  - `SKILL_MODULE_OUTLINE.md`
- The synthesis links principles to paper/figure evidence, includes counterexamples and limitations, and distinguishes VAD-specific conventions from more general scientific communication principles.

## Durable outputs

- `VISUAL_NARRATIVE_MODEL.md`
- `FIGURE_DESIGN_PRINCIPLES.md`
- `FIGURE_PLANNING_WORKFLOW.md`
- `REVIEW_CHECKLIST.md`
- `WORKED_EXAMPLES.md`
- `SKILL_MODULE_OUTLINE.md`

## Handoff contract to WP-005

WP-005 should audit all six synthesis outputs against the ten case notes, corpus rubric, user brief, and evidence limitations. Check that each major principle has traceable case support, counterexamples remain visible, and the workflow is executable. The skill outline is only a proposal; no skill has been installed or adopted.

## Stop / escalation conditions

- Do not claim a universal VAD figure convention from the ten-paper sample.
- Do not treat the absence of a figure in a paper as proof that the underlying method lacks the capability.
- Do not recommend visual embellishments that change scientific meaning.
- If a principle is supported by only one case or contradicted by another, label it as context-specific or provisional.
