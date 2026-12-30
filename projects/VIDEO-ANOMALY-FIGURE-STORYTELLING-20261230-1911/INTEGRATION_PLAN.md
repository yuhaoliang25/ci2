# Integration Plan

## Work-package architecture

The project is divided into five packages. They are not a rigid serial checklist: inventory and corpus framing can proceed in parallel; detailed figure analysis depends on a selected corpus; synthesis can accumulate provisionally while analysis is underway; final audit must inspect the integrated result.

### WP-001 — Existing research-material inventory
- **Purpose:** Discover what relevant material already exists in connected Undermind and Consensus accounts.
- **Outputs:** account map; workspace / collection / search-thread inventory; candidate-paper inventory; full-text and figure-access map; usage and search-allocation ledger; gap statement, including existing Consensus-thread leads.
- **Exit condition:** Existing material has been inspected enough to decide what can be reused and what gaps genuinely require new searches.

### WP-002 — Paper corpus selection
- **Purpose:** Build a balanced and pedagogically useful paper corpus.
- **Outputs:** candidate pool; selection rubric; selected corpus v0.2 (ten core plus ten secondary, including two focused supplementary contrasts); rejected / deferred candidates with reasons; bibliographic source ledger.
- **Dependencies:** WP-001 inventory for final selection. Initial rubric and candidate dimensions may be developed in parallel.
- **Exit condition:** Corpus has enough breadth and contextual figure availability to support cross-paper analysis.

### WP-003 — Figure and visual-narrative case analysis
- **Purpose:** Analyze actual figures and the narrative roles they play across selected papers.
- **Outputs:** ten core plus two supplementary case studies; figure-level records; figure index; descriptive visual-quality bands; cross-paper comparison matrix; unresolved evidence limitations.
- **Dependencies:** WP-002 selected corpus.
- **Exit condition:** Each selected case has a traceable paper identity, figure locator, actual-figure inspection status, caption/body context, and evidence-based interpretation.

### WP-004 — Cross-paper synthesis and writing-skill translation
- **Purpose:** Translate case evidence into a reusable academic-writing and figure-planning method.
- **Outputs:** visual narrative model; figure-role taxonomy; design principles and anti-patterns; planning workflow; review checklist; worked examples; proposed skill-module outline.
- **Dependencies:** WP-003. Provisional insights may be recorded earlier but must remain labeled provisional.
- **Exit condition:** Recommendations are operational, evidence-backed, and distinguish domain-specific conventions from transferable principles.

### WP-005 — Integrated audit and handoff
- **Purpose:** Verify that the research is complete enough, internally consistent, and independently usable.
- **Outputs:** `FINAL_RESEARCH_SYNTHESIS.md`; requirement disposition; provenance audit; coverage and bias assessment; remediation log; next-use handoff for academic-writing skill development.
- **Dependencies:** WP-001 through WP-004.
- **Exit condition:** Every requirement has an evidence-backed disposition; unknowns and limitations are explicit; a new AI can use the results without chat history.

## Shared interfaces

- WP-001 supplies paper candidates and source-access facts to WP-002.
- WP-002 freezes the selected corpus version and hands its paper identifiers to WP-003.
- WP-003 stores case analyses in a consistent schema so WP-004 can compare them without re-reading every narrative from scratch.
- WP-004 links every generalized principle to supporting cases and counterexamples.
- WP-005 checks both the individual outputs and the consistency of their links, terminology, and evidence status. It must reconcile the authoritative Master Control, Requirement Ledger, package handoffs, corpus version, and PR body before user review.

## Freeze and change policy

- Freeze a package when its exit condition is met and its evidence is recorded.
- A later discovery may reopen a frozen package only when it exposes a material coverage gap, provenance error, contradiction, or user-directed scope change.
- Do not silently change the selected corpus; version corpus changes and record inclusion / exclusion reasons.
- Avoid duplicate live status ledgers. This plan defines dependencies; MASTER_CONTROL defines project status; GitHub remains authoritative for live PR and commit facts.
