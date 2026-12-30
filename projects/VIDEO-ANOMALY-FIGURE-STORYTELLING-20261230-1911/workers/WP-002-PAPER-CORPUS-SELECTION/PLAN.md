# WP-002 Plan — Paper Corpus Selection

**Role:** Designer  
**Status:** Planned; rubric framing may proceed in parallel, final selection awaits WP-001  
**Project authority:** ../PROJECT_CHARTER.md and ../MASTER_CONTROL.md

## Objective

Select a defensible, diverse set of strong video anomaly detection papers that can teach how scientific figures communicate research. The corpus must support both domain coverage and detailed visual analysis.

## Inputs

- WP-001 `PAPER_CANDIDATES.md`, `ACCESS_GAPS.md`, and `SEARCH_AND_USAGE_LEDGER.md`.
- User scope and evidence rules in ../PROJECT_CHARTER.md.
- Full papers and actual figure assets / pages where accessible.

## Selection dimensions

Assess candidates across multiple dimensions; do not collapse them into one opaque score:
1. Research relevance to video anomaly detection.
2. Influence / recognition, using citations and venue as contextual signals rather than sole quality proxies.
3. Methodological or problem-setting diversity.
4. Figure richness and clarity: whether figures make meaningful research distinctions visible.
5. Narrative value: whether the paper uses figures to build a coherent argument from problem to method to evidence.
6. Inspectability: availability of full text, figure pages, captions, and body references.
7. Pedagogical value: whether its design choices and trade-offs can teach transferable lessons.

## Procedure

1. Build a candidate matrix from WP-001's deduplicated inventory.
2. Define strata that reflect the field's evolution and methodological diversity; do not pre-commit to an arbitrary year range.
3. Identify papers with distinct figure roles: task / anomaly definition, dataset and annotation, method overview, temporal reasoning, localization, qualitative comparisons, quantitative evaluation, ablations, and limitations.
4. Select core papers for deep analysis and a secondary set for targeted contrast. Record inclusion and exclusion reasons.
5. Verify bibliographic metadata and venue / citation context from authoritative records.
6. Ensure the selected set is not dominated by one subfield, venue, period, or one account's search results.
7. Freeze a versioned corpus and hand it to WP-003.

## Required outputs

- `SELECTION_RUBRIC.md`: selection dimensions and how they are applied.
- `PAPER_CORPUS.md`: selected papers, identifiers, source links, and inclusion rationale.
- `EXCLUSION_LOG.md`: notable rejected / deferred candidates and reasons.
- `CORPUS_VERSION.md`: corpus version, date, and change policy.

## Constraints

- Citation counts and venue reputation are contextual indicators, not direct measures of figure quality.
- Do not select only papers with beautiful graphics; include instructive failures and contrasting approaches.
- Do not infer figure quality from title, abstract, or metadata.
- Do not force equal numbers per category if the literature distribution does not support it; explain imbalance.
- Any new search must be justified by WP-001's gap analysis and recorded in the account usage ledger.

## Acceptance criteria

- Each selected paper has verifiable bibliographic identity and a stable source link.
- Each inclusion has a concise, evidence-based rationale tied to coverage or teaching value.
- The corpus includes meaningful variation in research period, problem framing, methods, and figure roles.
- Core deep-analysis papers have accessible full text and actual figures, or their access limitation is explicitly recorded.
- A future executor can reproduce why each paper was selected and what the corpus is intended to cover.
