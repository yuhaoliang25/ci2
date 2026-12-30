# WP-001 Plan — Existing Research-Material Inventory

**Role:** Executor (the initial package design is inherited; this instance is executing it)  
**Status:** ACCEPTED  
**Priority:** First execution package  
**Project authority:** `../PROJECT_CHARTER.md`, `../MASTER_CONTROL.md`, `../REQUIREMENT_LEDGER.md`, `../INTEGRATION_PLAN.md`

## Objective

Determine what relevant video anomaly detection literature, notes, saved searches, full texts, and paper records already exist in the connected Undermind and Consensus accounts. Reuse useful existing material before opening new searches.

The object of this project is visual communication in video anomaly detection papers. Prior ViTEo/sewing research is a source of possible candidates and contextual contrasts, not the scope of this project.

## Inputs and access

- Connected Undermind accounts and their workspaces, searches, folders, references, files, and full-text availability.
- Connected Consensus accounts and their collections, threads, papers, saved materials, and usage state.
- The user brief in `../USER_BRIEF_SOURCE.md`.
- The project scope and evidence rules in `../PROJECT_CHARTER.md`.
- The current project-level decisions in `../MASTER_CONTROL.md`.

The connected tools expose multiple account links. Identify accounts by link identity, not display name alone. Read-only inventory may be used to map what is available. Do not infer that a connected account has relevant material until it has been inspected.

## Path ownership

**Writable paths (WP-001 owns these):**
- `workers/WP-001-EXISTING-MATERIAL-INVENTORY/PLAN.md`
- `workers/WP-001-EXISTING-MATERIAL-INVENTORY/HANDOFF.md`
- `workers/WP-001-EXISTING-MATERIAL-INVENTORY/ACCOUNT_AND_WORKSPACE_INVENTORY.md`
- `workers/WP-001-EXISTING-MATERIAL-INVENTORY/PAPER_CANDIDATES.md`
- `workers/WP-001-EXISTING-MATERIAL-INVENTORY/SEARCH_AND_USAGE_LEDGER.md`
- `workers/WP-001-EXISTING-MATERIAL-INVENTORY/ACCESS_GAPS.md`

**Read-only shared inputs:**
- Project root: `PROJECT_CHARTER.md`, `MASTER_CONTROL.md`, `REQUIREMENT_LEDGER.md`, `INTEGRATION_PLAN.md`, `USER_BRIEF_SOURCE.md`.
- Other WP directories, unless an explicit integration change is approved.

## Procedure

1. Read the Undermind orientation for each connected account before using workspace-scoped tools. Record account identity and intended tool use.
2. List Undermind workspaces for all connected accounts. Inspect relevant workspace folders, files, deep searches, and references. Use compact listings first; expand only material that may contribute unique candidates or resolve a coverage gap.
3. Inspect Consensus account collections, saved papers, prior threads/searches, extraction tables, and usage. Do not create new collections or extraction tables during inventory.
4. Search within already saved references / libraries for relevant video anomaly detection material before using the global literature corpus. Record exact query intent, workspace, account, and result page size.
5. Build a deduplicated candidate inventory. Normalize title, authors, year, venue, DOI/arXiv URL, paper ID/cite key, source account, source workspace/collection/search, connector-reported full-text status, and actual figure-inspection status.
6. Classify each candidate as: directly relevant VAD; industrial/process VAD; useful methodological context; dataset/benchmark/evaluation exemplar; interpretability/visual-explanation exemplar; adjacent image-anomaly contrast; duplicate; out of scope; or needs verification.
7. Create an account usage map. If new searches are later required, allocate them across distinct accounts in a balanced way, considering available usage and whether accounts are genuinely distinct. Do not force identical call counts when remaining usage differs.
8. Write an explicit gap statement: which visual-communication questions are not answered by existing materials, and what evidence would close each gap.
9. Hand WP-002 a deduplicated candidate pool, provenance, access limitations, and search gaps. The candidate pool is provisional until WP-002 applies its selection rubric.

## Required outputs

- `ACCOUNT_AND_WORKSPACE_INVENTORY.md`: accounts, workspaces / collections, existing searches, available files and relevant content.
- `PAPER_CANDIDATES.md`: candidate papers, bibliographic identities, source provenance, relevance class, and access status.
- `SEARCH_AND_USAGE_LEDGER.md`: existing searches and any new search allocation, with account, date, exact query intent, purpose, and result.
- `ACCESS_GAPS.md`: unavailable full texts / figures and targeted evidence gaps.

## Constraints

- Do not launch broad global searches before inspecting the existing libraries.
- Do not treat search snippets, abstracts, or deep-search summaries as evidence about actual figure design.
- Do not assume an account is empty because one workspace is empty.
- Do not assume similarly named accounts are the same or different without checking account identity.
- Do not spend usage on repeated broad queries. Each new query must close a named gap.
- Do not claim full-text inspection unless the actual paper text/PDF was opened.
- Do not claim figure inspection unless the actual figure image/page was opened; a full-text flag is not sufficient.
- Do not let the sewing-specific research history redefine the broader VAD visual-communication task.

## Acceptance criteria

- All connected research accounts intended for use have been identified and relevant existing materials have been inspected enough to decide what can be reused.
- Existing workspace libraries and saved searches have been inspected before any global search.
- Candidate records are deduplicated by DOI/title and have traceable provenance; workspace-scoped cite keys are not treated as global identifiers.
- Core VAD papers are distinguished from adjacent industrial image-anomaly or process-recognition papers.
- Connector-reported full-text availability is explicitly distinguished from actual PDF reading and figure inspection.
- Account usage state and a balanced new-search allocation policy are recorded; unknown quota states are labeled unknown.
- The gap statement justifies each proposed new search and avoids redundant broad retrieval.
- A new AI can continue from these files without relying on this chat.

## Current execution boundary

Account/workspace inventory and candidate discovery have been persisted. Four semantic searches were run against existing Undermind workspace libraries; no global literature search was launched. Three deep-search reports were opened in detail; other reports were inventoried by title/status. The curated candidate pool contains 34 unique DOI entries. No actual figure has been inspected. WP-001 is accepted for handoff to WP-002, with the limitations and remaining candidate-coverage checks recorded in HANDOFF.md and ACCESS_GAPS.md.
