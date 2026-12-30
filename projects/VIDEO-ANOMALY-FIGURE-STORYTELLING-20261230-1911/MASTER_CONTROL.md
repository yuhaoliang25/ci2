# Master Control — Video Anomaly Detection Figure Storytelling Research

**Project ID:** VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911  
**Current state:** WP-001 existing-material inventory in progress; initial account/workspace map and candidate pool persisted. No actual figure analysis has started.  
**Authority:** This file controls project status and current decisions. The Charter defines the purpose and scope; work-package PLAN files define executable tasks. GitHub is authoritative for live branch, commit, and PR state.

## 1. Current objective

Research how strong video anomaly detection papers use figures and paper-level visual narrative, then translate evidence into reusable guidance for academic writing.

Read first:
1. [PROJECT_CHARTER.md](PROJECT_CHARTER.md) — purpose, user intent, scope, constraints, success criteria.
2. [REQUIREMENT_LEDGER.md](REQUIREMENT_LEDGER.md) — requirement coverage and acceptance.
3. [INTEGRATION_PLAN.md](INTEGRATION_PLAN.md) — work-package dependencies and synthesis strategy.
4. The relevant worker's own `PLAN.md` and `HANDOFF.md` before executing that worker.

## 2. Current facts, decisions, and unknowns

### Confirmed user decisions
- Domain: video anomaly detection.
- Research question: how strong papers draw figures and construct visual narrative.
- Purpose: prepare for academic-writing skill development.
- First inspect and use existing materials in Undermind and Consensus.
- If new searches are needed, balance usage across accounts.

### Facts observed during bootstrap
- The repository was empty: zero commits / zero tracked files before initialization.
- GitHub repository metadata showed default branch `main`, size 0, and Admin + Push permission for the connected identity.
- No existing PRs were found at bootstrap.
- A minimal root README was committed to `main` solely to establish the initial Git history.
- The pre-existing project branch was retained rather than creating a duplicate branch.

### Live GitHub state (2026-12-30 19:31 +08:00)
- Repository: `yuhaoliang25/ci2`
- Working branch: `research/video-anomaly-figure-storytelling-20261230-1911`
- Draft PR: [#1 — 19:11 — Video Anomaly Detection Figure Storytelling Research](https://github.com/yuhaoliang25/ci2/pull/1)
- Project work remains on this branch; do not merge to `main` before the integrated audit and completion gate.

### Unknowns to resolve in WP-001
- Which additional existing deep-search reports contain unique candidate papers worth incorporating; the search index has been inventoried but only selected reports were opened.
- Whether the candidate pool adequately covers general VAD, industrial VAD, dataset/benchmark work, event-level evaluation, and interpretability.
- Whether targeted global searches are needed to find especially instructive visual exemplars.
- Actual figure-page, caption, and body-context accessibility for selected candidates. Full-text availability has not yet been verified by opening each PDF.

## 3. Work-package status

| Work package | Purpose | Status | Dependency |
|---|---|---|---|
| WP-001 — Existing research-material inventory | Inspect connected account libraries, workspaces, saved searches, collections, and usage state | Accepted (34 unique DOI candidates; limitations recorded) | None |
| WP-002 — Paper corpus selection | Build a traceable, diverse paper set for visual analysis | In progress (rubric and candidate matrix; selection awaits verification) | WP-001 initial inventory; rubric may proceed in parallel |
| WP-003 — Figure and narrative case analysis | Analyze actual figures in full-paper context | Planned | WP-002 |
| WP-004 — Cross-paper synthesis and writing-skill translation | Produce reusable principles, procedures, and evidence-backed examples | Planned | WP-003, with early synthesis notes allowed during analysis |
| WP-005 — Integrated audit and handoff | Check coverage, provenance, balance, consistency, and usability | Planned | WP-001–WP-004 |

Status meanings:
- **Ready to start:** enough information exists to begin without guessing a core design.
- **In progress:** execution has started and the worker HANDOFF must be updated as work proceeds.
- **Awaiting evidence:** task is defined but depends on source materials or upstream output.
- **Needs decision:** a material scope or direction choice requires the user.
- **Complete:** acceptance criteria met with evidence; not merely drafted.

## 4. Research operating rules

1. Existing-material-first: inspect current research-tool libraries before launching broad new searches.
2. Balanced account usage: maintain an account ledger inside WP-001; distribute new searches according to account identity, available quota, and prior consumption. Do not assume two display names are different accounts or that one account is the default.
3. Search discipline: every new search must have a stated gap it addresses. Avoid redundant broad queries. Preserve query, account, date, purpose, and result summary.
4. Paper selection: do not use venue or citation count as a proxy for figure quality. Use a multi-criterion selection rationale.
5. Context before judgment: inspect the actual paper and figure/caption/body references before evaluating visual design.
6. Traceability: every analytical claim about a figure must point to a paper and figure/page locator.
7. Ongoing persistence: write intermediate discoveries and changes into the relevant work package as soon as they become useful.
8. No false completeness: distinguish inspected, partially inspected, inaccessible, and not yet inspected materials.
9. Architecture discipline: avoid building an oversized database or template system before actual evidence requires it.

## 5. Execution sequence and parallelism

- Start WP-001 first because it reveals what is already available and prevents redundant searches.
- WP-002 may develop selection dimensions and a candidate framework while WP-001 inventories existing materials, but final corpus selection must account for the inventory.
- WP-003 begins after a first defensible corpus is available. Analyze papers in batches and persist each batch.
- WP-004 starts with provisional patterns during WP-003, but freezes recommendations only after cross-paper comparison.
- WP-005 audits the integrated outputs, not just individual file presence.

## 6. Current next action

Advance WP-002 from rubric design into candidate-matrix construction using WP-001's accepted inventory. Assess whether the 34-DOI candidate pool covers general VAD, industrial VAD, dataset/benchmark work, event-level evaluation, and interpretability. Identify exact missing strata before any targeted global search; keep account allocation balanced.

## 7. Change log

- 2026-12-30 19:11 +08:00 — Initial project structure and work-package architecture created on the bootstrap branch.
- 2026-12-30 19:31 +08:00 — Opened draft PR #1; inventoried all connected Undermind/Consensus accounts; inspected relevant workspaces, selected deep-search reports, and existing library material; created WP-001 inventory, candidate, search/usage, and access-gap records. No actual figure analysis or global literature search has yet been performed. WP-001 is accepted with explicit limitations; WP-002 has begun rubric design.
- 2026-12-30 19:35 +08:00 — Began WP-002 in parallel within its authorized boundary: strengthened its self-contained execution plan, drafted a multi-dimensional selection rubric, and created its handoff. No papers have been selected or corpus frozen.
- 2026-12-30 19:40 +08:00 — Accepted WP-001 after account/workspace inventory, four existing-library searches, and DOI deduplication of 34 candidate records. No global search or figure inspection was performed; residual limitations are recorded in WP-001 outputs.
