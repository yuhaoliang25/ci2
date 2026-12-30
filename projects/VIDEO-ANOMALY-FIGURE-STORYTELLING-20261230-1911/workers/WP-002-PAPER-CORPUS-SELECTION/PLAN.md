# WP-002 Plan — Paper Corpus Selection

**Role:** Designer  
**Status:** ACCEPTED — corpus version 0.2 current; ten-paper core v0.1 retained and two supplementary contrast cases added.  
**Project authority:** `../PROJECT_CHARTER.md`, `../MASTER_CONTROL.md`, `../REQUIREMENT_LEDGER.md`, `../INTEGRATION_PLAN.md`

## Objective

Select a defensible, diverse set of strong video anomaly detection papers that can teach how scientific figures communicate research. The corpus must support both domain coverage and detailed visual analysis. It is not a general VAD method survey and it must not be narrowed to sewing/industrial process papers merely because the existing research library is biased toward those topics.

## Inputs

- WP-001 `PAPER_CANDIDATES.md`, `ACCESS_GAPS.md`, `SEARCH_AND_USAGE_LEDGER.md`, and `ACCOUNT_AND_WORKSPACE_INVENTORY.md`.
- User scope and evidence rules in `../PROJECT_CHARTER.md`.
- Full papers and actual figure assets/pages where accessible.
- Current source metadata and publication records.

## Path ownership

**Writable paths (WP-002 owns these):**
- `workers/WP-002-PAPER-CORPUS-SELECTION/PLAN.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/HANDOFF.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/SELECTION_RUBRIC.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/CANDIDATE_MATRIX.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/PAPER_CORPUS.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/EXCLUSION_LOG.md`
- `workers/WP-002-PAPER-CORPUS-SELECTION/CORPUS_VERSION.md`

**Read-only inputs:** WP-001 inventory outputs and project root authority files. Do not modify WP-001 records from this package; report corrections to WP-001 owner and update the integration record.

## Selection dimensions

Assess candidates across multiple dimensions; do not collapse them into one opaque score:
1. **Direct VAD relevance:** video anomaly detection is the actual task, not merely image anomaly detection, action recognition, tracking, or process monitoring.
2. **Research significance and credibility:** peer-reviewed status, contribution, evidence quality, independent uptake, and citations/venue as contextual signals rather than sole proxies.
3. **Methodological diversity:** temporal prediction, reconstruction, memory, self-supervised learning, weak supervision, density/probabilistic models, object-centric reasoning, event-based detection, and other meaningful families.
4. **Problem/data diversity:** surveillance, industrial video, procedural/assembly video, datasets, and benchmark/evaluation work where relevant.
5. **Figure-role coverage:** task/problem definition, dataset and annotation, method overview, temporal reasoning, localization, qualitative comparisons, quantitative evaluation, ablation, interpretability, failure analysis, and limitations.
6. **Narrative value:** whether the paper uses figures to build a coherent argument from problem to method to evidence, and whether figure sequence supports the paper's claims.
7. **Inspectability:** availability and legibility of full text, actual figure pages/images, captions, and body references.
8. **Pedagogical value:** whether design choices, trade-offs, and even failures teach transferable lessons.

## Procedure

1. Build a DOI/title-deduplicated candidate matrix from WP-001's inventory. Keep cite keys scoped to their workspace.
2. Define strata that reflect the field's evolution and methodological diversity; do not pre-commit to an arbitrary year range.
3. Identify papers with distinct figure roles and mark missing roles in the coverage matrix.
4. Separate core VAD papers from adjacent image anomaly, industrial inspection, process recognition, and general computer vision context.
5. Select core papers for deep analysis and a secondary set for targeted contrast. Record inclusion and exclusion reasons.
6. Verify bibliographic metadata, peer-reviewed status, venue, and citation context from authoritative records.
7. For each core candidate, verify actual PDF and figure-page availability before freezing the core corpus. Do not infer figure quality from metadata.
8. Ensure the selected set is not dominated by one subfield, venue, period, method family, or one account's search results.
9. Freeze a versioned corpus and hand its stable identifiers and source links to WP-003.

## Required outputs

- `SELECTION_RUBRIC.md`: selection dimensions, evidence standards, and how they are applied.
- `CANDIDATE_MATRIX.md`: deduplicated candidates, strata, potential figure roles, access, and provisional disposition.
- `PAPER_CORPUS.md`: selected papers, identifiers, source links, figure access, and inclusion rationale.
- `EXCLUSION_LOG.md`: notable rejected/deferred candidates and reasons.
- `CORPUS_VERSION.md`: corpus version, date, frozen source basis, and change policy.

## Constraints

- Citation counts and venue reputation are contextual indicators, not direct measures of figure quality.
- Do not select only papers with beautiful graphics; include instructive failures and contrasting approaches.
- Do not infer figure quality from title, abstract, search rank, or metadata.
- Do not force equal numbers per category if the literature distribution does not support it; explain imbalance.
- Do not let a paper's method novelty automatically imply its figures are visually instructive.
- Any new search must be justified by WP-001's gap analysis and recorded in the shared search/usage ledger through the WP-001 owner or an explicitly coordinated single writer.

## Acceptance criteria

- Each selected paper has verifiable bibliographic identity and a stable source link.
- Each inclusion has a concise, evidence-based rationale tied to coverage or teaching value.
- The corpus includes meaningful variation in research period, problem framing, methods, and figure roles.
- Core deep-analysis papers have accessible full text and actual figures, or their access limitation is explicitly recorded and their role is bounded.
- Adjacent image-anomaly/process-recognition papers are not mislabeled as VAD.
- A future executor can reproduce why each paper was selected and what the corpus is intended to cover.

## Current execution boundary

WP-001's original 34-DOI candidate inventory was accepted and later supplemented with leads from five existing Consensus threads. WP-002 froze the ten-paper core in corpus v0.1, then updated to v0.2 with two focused secondary contrast cases (SEC-09 Hu25 and SEC-10 Phys-AD); the core remains unchanged. WP-003 has completed PDF-backed figure analysis for the ten core plus SEC-09/SEC-10. Reopen this package only if an identity/access error, a material coverage gap, or a user-directed scope change is found.
