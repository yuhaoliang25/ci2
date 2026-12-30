# WP-004 Handoff

**Status:** COMPLETE_PENDING_USER_REVIEW — WP-005 audit verified  
**Last updated:** 2026-12-30 22:05 +08:00  
**Parent project:** `projects/VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911/`  
**Branch:** `research/video-anomaly-figure-storytelling-20261230-1911`  
**PR:** https://github.com/yuhaoliang25/ci2/pull/1 (draft)  
**Evidence corpus:** WP-002 corpus v0.2; ten core cases plus two supplementary contrast cases.

## Objective and boundary

Translate paper-level figure analyses into a practical framework for academic writing. The output explains how to design figures as part of a scientific argument, not merely how to make attractive images. Keep the ten-paper core and the two supplementary contrast cases distinct; SEC-10 is video-based industrial physical-interaction anomaly detection, not conventional surveillance VAD.

## Inputs read

- Project Charter, Master Control, Requirement Ledger, Integration Plan, and User Brief Source.
- WP-002 selection rubric, candidate matrix, corpus v0.2, and exclusion log.
- WP-003 case notes CORE-01 through CORE-10 and SEC-09/SEC-10.
- WP-003 figure index, cross-paper matrix, evidence limitations, and visual-quality band assessment.

## Current evidence base

The ten-paper core covers:
- foundational temporal regularity and future-frame prediction;
- weakly supervised VAD and dataset design;
- memory-augmented reconstruction;
- self-supervised/multi-task VAD;
- hybrid motion/appearance modeling;
- benchmark/evaluation-protocol design;
- industrial periodic video anomaly detection;
- frequency-prioritized industrial VAD;
- multiscale probabilistic density estimation.

The two supplementary cases add:
- **SEC-09 Hu et al. (2025):** direct VAD; background-noise failure framing, two-stage prediction/reconstruction, dynamic-memory mechanism, score-gap and temporal evidence.
- **SEC-10 Li et al. (2025) Phys-AD:** adjacent video-based industrial physical-interaction anomaly detection; object–interaction–outcome framing, persistent/intermittent failure taxonomy, data acquisition and explanation-evaluation pipeline.

The case corpus shows useful visual patterns and recurring weaknesses: selected qualitative examples mistaken for broad evidence, architecture diagrams that hide dependencies, metric/axis ambiguity, missing uncertainty, weak failure analysis, caption/panel contradictions, and supplementary-only localization metrics.

## Completed

- Read the full WP-004 plan and updated it with exact input paths, ownership, procedure, and acceptance criteria.
- Created all six required synthesis outputs:
  - `VISUAL_NARRATIVE_MODEL.md`
  - `FIGURE_DESIGN_PRINCIPLES.md`
  - `FIGURE_PLANNING_WORKFLOW.md`
  - `REVIEW_CHECKLIST.md`
  - `WORKED_EXAMPLES.md`
  - `SKILL_MODULE_OUTLINE.md`
- Extended the visual-narrative model and design principles with SEC-09/SEC-10 evidence.
- Added two worked examples: noise-robust VAD problem framing and physical-interaction video anomaly framing.
- Kept the skill outline as a proposal only; no skill has been installed or adopted.

## Durable outputs

- `VISUAL_NARRATIVE_MODEL.md`
- `FIGURE_DESIGN_PRINCIPLES.md`
- `FIGURE_PLANNING_WORKFLOW.md`
- `REVIEW_CHECKLIST.md`
- `WORKED_EXAMPLES.md`
- `SKILL_MODULE_OUTLINE.md`

## Handoff contract to WP-005

WP-005 has audited all six synthesis outputs against:
- the ten core and two supplementary case notes;
- WP-002's selection rubric and corpus v0.2;
- WP-003's visual-quality bands and evidence limitations;
- the user brief and current project authority files.

The audit verified that major principles have traceable case support, counterexamples remain visible, SEC-10 is not conflated with conventional VAD, and the workflow is executable. The skill outline is only a proposal. No further WP-004 work is required before user review unless a specific defect is raised.

## Stop / escalation conditions

- Do not claim a universal VAD figure convention from this bounded corpus.
- Do not treat the absence of a figure in a paper as proof that the underlying method lacks the capability.
- Do not recommend visual embellishments that change scientific meaning.
- If a principle is supported by only one case or contradicted by another, label it as context-specific or provisional.
- Do not claim the skill is installed or adopted without a separate approved integration task.
