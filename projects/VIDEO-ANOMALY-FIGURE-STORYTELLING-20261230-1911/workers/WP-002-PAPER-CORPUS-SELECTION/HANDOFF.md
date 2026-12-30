# WP-002 Handoff

**Status:** ACCEPTED — corpus v0.2 current; ten-paper core unchanged, two supplementary contrast cases added.  
**Last updated:** 2026-12-30 21:55 +08:00  
**Parent project:** `projects/VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911/`  
**Branch:** `research/video-anomaly-figure-storytelling-20261230-1911`  
**PR:** https://github.com/yuhaoliang25/ci2/pull/1 (draft)

## Objective and boundary

Select a defensible and diverse corpus of strong VAD papers for contextual figure and paper-level visual-narrative analysis. Do not equate citation count, venue prestige, or aesthetic polish with figure quality. Adjacent image-anomaly and process-recognition papers must be explicitly classified, not silently counted as core VAD.

## Current corpus authority

- Current version: `CORPUS_VERSION.md` v0.2.
- Core set: ten papers, CORE-01 through CORE-10; unchanged from v0.1.
- Secondary contrast set: ten papers, SEC-01 through SEC-10.
- SEC-09 (Hu et al., CVPR 2025) is direct VAD.
- SEC-10 (Li et al., CVPR 2025) is video-based industrial physical-interaction anomaly detection; it is an adjacent contrast case, not conventional surveillance VAD.
- No paper is declared to have exemplary figures by selection alone.

## Completed

- Built the initial DOI/title-deduplicated candidate matrix from WP-001's 34-entry inventory.
- Defined the selection rubric, eligibility classes, figure-role coverage, and explicit exclusion/defer reasons.
- Verified PDF availability for the ten core papers and eight original secondary papers.
- Froze corpus v0.1 for WP-003 and handed off the ten-paper core set.
- After the integrated audit discovered five existing Consensus threads omitted from the earlier inventory, added their relevant VAD leads to WP-001 and selected two accessible CVPR 2025 papers for bounded secondary contrast.
- Updated the corpus to v0.2 without replacing or expanding the ten-paper core.
- Added PDF-backed focused figure analysis for SEC-09 and SEC-10 in WP-003.
- Updated the candidate matrix, corpus version record, and exclusion/defer rationale.

## Durable outputs

- `workers/WP-002-PAPER-CORPUS-SELECTION/PLAN.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/SELECTION_RUBRIC.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/CANDIDATE_MATRIX.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/PAPER_CORPUS.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/EXCLUSION_LOG.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/CORPUS_VERSION.md`

## Evidence and limitations

- The original ten core papers and SEC-09/SEC-10 were inspected through Undermind's PDF-backed full-text reader, with figure/page region locators and relevant captions/body context recorded.
- Raw PDFs and screenshot crops were not downloaded and archived in GitHub. Do not claim local PDF archival.
- The original candidate pool was heavily seeded by existing sewing/process research, but existing-library retrieval broadened it with general VAD, benchmark, and recent-method leads.
- The Consensus threads are not direct figure-storytelling evidence; they are only candidate-discovery sources.
- The candidate pool is not a systematic, coverage-complete census of the VAD field. Industrial VAD and interpretable VAD remain thinner than general surveillance VAD.

## Handoff contract to WP-003 / WP-005

WP-003 has completed the ten core cases and focused secondary cases SEC-09/SEC-10. WP-005 should verify that:
- both supplementary cases are clearly labeled and not conflated with the core set;
- the cross-paper synthesis uses them only where they support a distinct visual lesson;
- the descriptive visual-quality bands are evidence-backed;
- the figure-index and evidence-limitations files accurately reflect the current 12 analyzed cases.

## Reopening conditions

Reopen WP-002 only if:
1. a selected paper's identity/publication status is wrong;
2. a core or selected secondary PDF/figure is inaccessible or unusable;
3. a major visual-storytelling role or domain gap remains after integrated synthesis;
4. the user changes scope.

Do not expand the corpus merely because another paper is newer or has more citations. Record any future change as a new corpus version with a specific evidence gap and reason.
