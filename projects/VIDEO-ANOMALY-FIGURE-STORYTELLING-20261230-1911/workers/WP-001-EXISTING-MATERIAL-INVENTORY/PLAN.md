# WP-001 Plan — Existing Research-Material Inventory

**Role:** Designer / initial executor  
**Status:** Ready to start  
**Priority:** First execution package  
**Project authority:** ../PROJECT_CHARTER.md and ../MASTER_CONTROL.md

## Objective

Determine what relevant video anomaly detection literature, notes, saved searches, full texts, and paper records already exist in the connected Undermind and Consensus accounts. Reuse useful existing material before opening new searches.

## Inputs and access

- Connected Undermind accounts and their workspaces, searches, folders, references, files, and full-text availability.
- Connected Consensus accounts and their collections, threads, papers, saved materials, and usage state.
- The user brief in ../USER_BRIEF_SOURCE.md.
- The project scope and evidence rules in ../PROJECT_CHARTER.md.

The connected tools expose multiple account links. Identify accounts by link identity, not display name alone. If multiple accounts are indistinguishable for a write or usage-consuming operation, ask before choosing. Read-only inventory may be used to map what is available.

## Procedure

1. Read the Undermind orientation for each account that will be queried. Record the account identity and the tools' intended use.
2. List Undermind workspaces for the relevant connected accounts. Inspect workspace folders, files, deep searches, and references. Use compact listings first; expand only relevant items.
3. Inspect Consensus account collections, saved papers, prior threads/searches, and usage. Do not create new collections or extraction tables during inventory.
4. Search within already saved references / libraries for relevant video anomaly detection material before using global search.
5. Build a deduplicated candidate inventory. Normalize paper title, authors, year, venue, DOI/arXiv URL, paper ID/cite key, source account, source workspace/collection/search, full-text status, and figure access status where available.
6. Classify each candidate as: directly relevant; useful methodological context; useful figure-design exemplar; duplicate; out of scope; or needs verification.
7. Create an account usage map. If new searches are later required, allocate them across distinct accounts in a balanced way, considering available usage and whether accounts are genuinely distinct.
8. Write an explicit gap statement: which research questions are not answered by existing materials, and what evidence would close each gap.
9. Hand the deduplicated candidate pool, source provenance, and gaps to WP-002.

## Required outputs

- `ACCOUNT_AND_WORKSPACE_INVENTORY.md`: accounts, workspaces / collections, existing searches, available files and relevant content.
- `PAPER_CANDIDATES.md`: deduplicated candidate papers and provenance.
- `SEARCH_AND_USAGE_LEDGER.md`: existing searches and any new search allocation, with account, date, query, purpose, and result.
- `ACCESS_GAPS.md`: unavailable full texts / figures and targeted evidence gaps.

## Constraints

- Do not launch broad new searches before inspecting the existing libraries.
- Do not treat search snippets or abstracts as evidence about figure design.
- Do not assume an account is empty because one workspace is empty.
- Do not assume similarly named accounts are the same or different without checking their identifiers.
- Do not spend usage on repeated broad queries. Each new query must close a named gap.
- Do not claim full-text or figure inspection unless the actual material was opened.

## Acceptance criteria

- All connected research accounts intended for use have been identified and their relevant existing material inspected.
- Existing searches and libraries have been searched before new broad searches.
- Candidate records are deduplicated and have traceable provenance.
- Full-text and figure access are explicitly distinguished from metadata / abstract-only access.
- Account usage state and a balanced new-search allocation policy are recorded.
- The output gap statement justifies every proposed new search.
- A new AI can continue from the inventory without relying on the original chat.

## Current execution boundary

No research-tool inventory has yet been performed. The next executor action is to obtain account orientations and inspect existing workspace / collection state. Do not treat this PLAN as evidence that any particular account contains relevant papers.
