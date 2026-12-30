# Corpus Version Record

**Current version:** 0.2 (2026-12-30 +08:00). Core v0.1 remains unchanged; two secondary contrast cases have been added and analyzed.

## Version 0.1

- **Created:** 2026-12-30 (+08:00)
- **Status:** Frozen for WP-003 initial analysis; reopen only under the conditions below.
- **Input inventory:** WP-001 accepted candidate inventory, 34 unique DOI entries.
- **Selection basis:** WP-002 SELECTION_RUBRIC.md and CANDIDATE_MATRIX.md.
- **Core set:** 10 papers.
- **Secondary contrast set:** 8 papers.
- **Deferred high-value candidates:** 7 access-limited candidates.
- **Context-only set:** 5 adjacent image-anomaly/procedural papers.
- **Surveys:** 2 navigation aids.
- **Actual figure inspection at freeze:** None.

### Core set

CORE-01 through CORE-10 in PAPER_CORPUS.md:
Hasan16; Liu17; Sul18; Gon19; Geo20; Liu21c; Ram19; Liu24/IPAD; Yu25/INFP; Mic24/MULDE.

### Secondary set

SEC-01 through SEC-08 in PAPER_CORPUS.md:
Zha23; Liu25c; Ras26; Yua26; Par20; Ngu19; Cai21; Cho20.

### Access evidence

- Undermind returned PDF download status `available` for all ten core papers.
- Undermind returned PDF download status `available` for all eight secondary papers.
- Download URLs are signed and short-lived; they are not stored in the corpus record.
- Availability means a PDF link was returned. It does not mean that the PDF has been opened or its figures inspected.

### Freeze rationale

The selected set provides a broad first-pass coverage of:
- foundational temporal regularity and future prediction;
- weakly supervised and normal-only VAD;
- memory, self-supervised, hybrid appearance-motion, and probabilistic methods;
- surveillance datasets and evaluation;
- industrial VAD and periodic manufacturing processes;
- online/event-level and recent evaluation perspectives.

The core set has ten inspectable papers and is suitable for a substantial first round of contextual figure analysis. Industrial coverage remains thinner than general VAD; this limitation is explicit and can be revisited if WP-003 finds it materially affects the intended lessons.

## Reopening policy

Reopen version 0.1 only if:
1. a core PDF is inaccessible, corrupt, or its figures/captions are unusable;
2. WP-003 finds a major missing method, domain, or figure-role stratum;
3. a bibliographic identity or publication-status error is found;
4. a new source provides strong evidence that a deferred paper is essential;
5. the user changes the intended scope.

Every reopening must record the reason, affected papers, added/removed candidates, and new version number. Do not reopen merely because another paper is newer or has more citations.


## Version 0.2 — supplementary contrast update

- **Created:** 2026-12-30 (+08:00)
- **Status:** Current corpus version; core set unchanged.
- **Reason:** The integrated audit found five pre-existing Consensus research threads across the connected accounts that had not been reflected in the initial candidate inventory. Two high-value CVPR 2025 papers with accessible PDF-backed full text add useful visual-storytelling coverage.
- **Core set:** unchanged — ten papers, CORE-01 through CORE-10.
- **Secondary contrast set:** expanded from eight to ten papers, SEC-01 through SEC-10.
- **New secondary cases:**
  - **SEC-09 — Hu et al. (2025), *Noise-Resistant Video Anomaly Detection via RGB Error-Guided Multiscale Predictive Coding and Dynamic Memory*, CVPR 2025.** Direct VAD; full text and main figures inspected.
  - **SEC-10 — Li et al. (2025), *Towards Visual Discrimination and Reasoning of Real-World Physical Dynamics: Physics-Grounded Anomaly Detection*, CVPR 2025.** Video-based industrial physical-interaction anomaly detection; retained as an adjacent contrast case, not counted as conventional surveillance VAD. Full text and main figures inspected.
- **Source of leads:** Existing Consensus threads on accounts B and C, plus the Primary account. No new Consensus or Undermind global search was launched.
- **Selection boundary:** These additions do not replace any core paper and do not establish an exhaustive field census. They add two focused examples for problem framing, dynamic prediction/reconstruction, failure-mode visualization, and annotation/evaluation narrative.
- **Inspection provenance:** PDF-backed Undermind full-text reader with page-region locators. Raw PDFs and screenshot crops are not archived in GitHub.

### Reopening policy for v0.2

Reopen only if:
1. a new bibliographic identity or publication-status error is found;
2. a core or selected secondary PDF/figure is unusable;
3. a major visual-storytelling gap remains after integrated synthesis;
4. the user changes the intended scope.

Do not expand the corpus simply because newer papers exist. Any future addition must fill a stated gap, have verified identity and access, and be added through a new version with a reasoned selection note.
