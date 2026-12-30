# Master Control — Video Anomaly Detection Figure Storytelling Research

**Project ID:** VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911  
**Current state:** WP-001 accepted; WP-002 corpus v0.2 accepted; WP-003 and WP-004 complete and audit-verified; WP-005 integrated audit and all nine remediation items complete. Project is ready for user review; PR remains Draft and unmerged.  
**Authority:** This file controls project status and current decisions. The Charter defines purpose and scope; work-package PLAN files define executable tasks. GitHub is authoritative for live branch, commit, and PR state.

## 1. Current objective

Research how strong video anomaly detection papers use figures and paper-level visual narrative, then translate evidence into reusable guidance for academic writing.

Read first:
1. [FINAL_RESEARCH_SYNTHESIS.md](FINAL_RESEARCH_SYNTHESIS.md) — user-facing research findings and practical figure-planning workflow.
2. [PROJECT_CHARTER.md](PROJECT_CHARTER.md) — purpose, user intent, scope, constraints, success criteria.
3. [REQUIREMENT_LEDGER.md](REQUIREMENT_LEDGER.md) — requirement coverage and acceptance.
4. [INTEGRATION_PLAN.md](INTEGRATION_PLAN.md) — work-package dependencies and synthesis strategy.
5. The relevant worker's own `PLAN.md` and `HANDOFF.md` before executing that worker.

## 2. Current facts, decisions, and unknowns

### Confirmed user decisions
- Domain: video anomaly detection.
- Research question: how strong papers draw figures and construct visual narrative.
- Purpose: prepare for academic-writing skill development.
- Make substantial use of existing Undermind and Consensus materials before opening broad new searches.
- If new searches are needed, balance usage across connected accounts.
- Manage the work as a large, multi-stage project with explicit work packages and durable intermediate records.

### Confirmed research state
- WP-001 inspected existing Undermind workspaces/reports and existing-library search results, plus five pre-existing Consensus threads across three accounts.
- The three Consensus root libraries are empty, but the five threads contain supplementary VAD candidate leads. They are not direct figure-storytelling studies.
- No new global literature search was launched.
- WP-002 selected ten core papers and eight original secondary papers, then updated corpus v0.2 with two focused secondary contrast cases (SEC-09 and SEC-10). The ten-paper core remains unchanged.
- WP-003 analyzed ten core and two supplementary cases through the PDF-backed Undermind full-text reader; figure/page locators, captions, body context, and limitations are recorded.
- WP-003 created a descriptive visual-quality band assessment for inspected main-paper figures/tables and paper-level sequences. No figure was forced into the Exemplary band.
- WP-004 created a visual narrative model, design principles, planning workflow, review checklist, seven worked examples, and a proposed skill-module outline.
- WP-005 created FINAL_RESEARCH_SYNTHESIS.md as the project-root user-facing summary of findings, standout examples, workflow, and limitations.
- WP-005 has opened an integrated audit, recorded findings, and begun correcting stale status/hand-off documents.

### Bootstrap facts (historical)
- The repository was initially empty (zero commits / zero tracked files before initialization).
- A minimal root README was committed to `main` solely to establish the initial Git history.
- The existing project branch was retained rather than creating a duplicate branch.

### Live GitHub state — latest observed
- Repository: `yuhaoliang25/ci2`
- Working branch: `research/video-anomaly-figure-storytelling-20261230-1911`
- Draft PR: [#1 — 19:11 — Video Anomaly Detection Figure Storytelling Research](https://github.com/yuhaoliang25/ci2/pull/1)
- Latest observed PR state: Open, Draft, unmerged; base `main`.
- Latest verification: PR is Open, Draft, unmerged, based on `main`, and targets the intended project branch.
- The live PR page is authoritative for the current head SHA and changing commit/file totals; these are intentionally not duplicated here to avoid a stale head reference after this control file is committed.
- All project work remains on this branch. Do not merge to `main` before the integrated audit and user-approved completion gate.

### Remaining unknowns / bounded limitations
- The corpus is a bounded teaching sample, not a systematic census of all VAD literature.
- Dedicated interpretable-VAD coverage remains thin because a high-relevance paper is inaccessible in the current Undermind library.
- Industrial video anomaly detection is represented by two core papers plus an adjacent physical-interaction video contrast; this remains thinner than general surveillance VAD.
- No dedicated global search was launched specifically to find the most visually exemplary papers. The current evidence supports a useful first synthesis, not a claim that the sample contains the field's best figures.
- Raw PDFs and screenshot crops were not downloaded and archived in GitHub. Figure inspection used the PDF-backed full-text reader and its region locators.
- A deferred Consensus candidate (Context Recovery and Knowledge Retrieval) has a year discrepancy across metadata sources; it is not promoted to the selected corpus.

## 3. Work-package status

| Work package | Purpose | Status | Dependency |
|---|---|---|---|
| WP-001 — Existing research-material inventory | Inspect connected account libraries, workspaces, saved searches/threads, collections, and usage state | Accepted; refreshed account/thread/usage inventory and candidate leads recorded | None |
| WP-002 — Paper corpus selection | Build a traceable, diverse paper set for visual analysis | Accepted; corpus v0.2 (10 core + 10 secondary, including SEC-09/SEC-10) | WP-001 |
| WP-003 — Figure and narrative case analysis | Analyze actual figures in full-paper context | Complete; 10/10 core + 2 supplementary cases, figure index, cross-paper matrix, visual bands; WP-005 verified | WP-002 corpus v0.2 |
| WP-004 — Cross-paper synthesis and writing-skill translation | Produce reusable principles, procedures, and evidence-backed examples | Complete; six synthesis outputs and seven worked examples updated; WP-005 verified | WP-003 |
| WP-005 — Integrated audit and handoff | Check coverage, provenance, balance, consistency, and usability | Complete; all nine remediation items closed; ready for user review | WP-001–WP-004 |

Status meanings:
- **Ready to start:** enough information exists to begin without guessing a core design.
- **In progress:** execution has started and the worker HANDOFF must be updated as work proceeds.
- **Awaiting evidence:** task is defined but depends on source materials or upstream output.
- **Needs decision:** a material scope or direction choice requires the user.
- **Complete:** acceptance criteria met with evidence; not merely drafted.

## 4. Research operating rules

1. Existing-material-first: inspect current research-tool libraries and threads before launching broad new searches.
2. Balanced account usage: maintain an account ledger inside WP-001; distribute new searches according to account identity, available quota, and prior consumption. Do not assume two display names are different accounts or that one account is the default.
3. Search discipline: every new search must name the evidence gap it addresses. Avoid redundant broad queries. Preserve query, account, date, purpose, and result summary for every new search.
4. Paper selection: do not use venue or citation count as a proxy for figure quality. Use a multi-criterion selection rationale.
5. Context before judgment: inspect actual figures, captions, and relevant body text before evaluating visual design.
6. Traceability: every analytical claim about a figure must point to a paper and figure/page locator.
7. Ongoing persistence: write useful intermediate discoveries and changes into the relevant work package as soon as they become useful.
8. No false completeness: distinguish inspected, partially inspected, inaccessible, and not-yet-inspected materials.
9. Architecture discipline: avoid building an oversized database or template system before actual evidence requires it.
10. Task boundary: SEC-10 is video-based industrial physical-interaction anomaly detection, not conventional surveillance VAD; preserve this classification in all synthesis.

## 5. Execution sequence and integration

- WP-001 is accepted; its Consensus thread inventory was refreshed after the initial handoff missed four existing threads.
- WP-002 is accepted at corpus v0.2. The original ten-paper core is frozen; SEC-09/SEC-10 are bounded secondary additions.
- WP-003 has completed the twelve case notes and visual-quality band assessment. Supplementary figures summarized by family are not individually rated.
- WP-004 has updated its model, principles, and worked examples with SEC-09/SEC-10 evidence.
- WP-005 has finished source-file status reconciliation, reread affected files, updated the PR body, and completed the final integrated consistency check.
- Keep PR #1 Draft and unmerged until the user has reviewed the integrated result and the completion gate is satisfied.

## 6. Current next action

The research and integrated audit are complete enough for user review. The next action is user review of [PR #1](https://github.com/yuhaoliang25/ci2/pull/1) and its linked project outputs. Keep the PR Draft and unmerged until the user has reviewed the integrated result and explicitly satisfies the completion gate. Do not treat the review gate as already satisfied.

## 7. Change log

- 2026-12-30 19:11 +08:00 — Initial project structure and work-package architecture created on the bootstrap branch.
- 2026-12-30 19:31 +08:00 — Opened draft PR #1; inventoried connected Undermind/Consensus accounts; created WP-001 outputs.
- 2026-12-30 19:40 +08:00 — Accepted WP-001 initial 34-DOI candidate inventory and recorded search/access limitations.
- 2026-12-30 — WP-002 froze the ten-paper core and eight secondary papers as corpus v0.1.
- 2026-12-30 — WP-003 completed all ten core figure/narrative case notes; WP-004 produced the six synthesis outputs.
- 2026-12-30 — Integrated audit found stale WP-002/WP-003 handoffs and status headers, an incomplete Consensus thread inventory, and a stale usage snapshot.
- 2026-12-30 — Refreshed WP-001 inventory; added two CVPR 2025 supplementary contrast cases (SEC-09/SEC-10) as corpus v0.2 without changing the ten-paper core.
- 2026-12-30 — Added visual-quality band assessment, updated cross-paper synthesis and worked examples, created FINAL_RESEARCH_SYNTHESIS.md, closed all nine integrated-audit remediation items, and updated PR #1 body. PR remains Draft and unmerged pending user review.
