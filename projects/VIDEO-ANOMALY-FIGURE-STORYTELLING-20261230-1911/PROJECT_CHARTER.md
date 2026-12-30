# Project Charter — Video Anomaly Detection Figure Storytelling Research

**Project ID:** VIDEO-ANOMALY-FIGURE-STORYTELLING-20261230-1911  
**Status:** Research and synthesis produced; integrated audit complete; ready for user review  
**Created:** 2026-12-30 19:11 (+08:00)  
**Repository:** [yuhaoliang25/ci2](https://github.com/yuhaoliang25/ci2)

## Purpose

Investigate how strong research papers in video anomaly detection design scientific figures and use visual narrative to communicate their research. The result should prepare and strengthen an academic-writing skill: not merely collect attractive figures, but understand how figure design supports scientific reasoning.

## User brief

The user's current goal, preserved verbatim:

> 调研“视频异常检测领域”的好论文怎样画图、做视觉叙事。（为学术写作技能做准备）

The user also suggested:

> 充分利用undermind和consensus插件里的现有材料。  
> 若要开新搜索，建议平均使用账号。

These statements are the primary scope and resource-use constraints for this project.

## Goals

1. Discover and inspect relevant papers and research materials already available in connected Undermind and Consensus accounts before launching broad new searches.
2. Identify a defensible set of strong video anomaly detection papers, including influential, methodologically representative, and visually instructive examples. Do not equate citation count alone with figure quality.
3. Analyze figures in their paper context: the claim being made, the reader question, the visual encoding, panel sequence, evidence hierarchy, caption, and relationship to the surrounding text.
4. Explain how figure sequences create a visual narrative across a paper, not just how individual figures look.
5. Derive reusable principles, anti-patterns, and practical procedures for academic figure planning and visual storytelling.
6. Produce a source-traceable research corpus and a reusable skill-oriented synthesis that can inform future academic writing.

## Non-goals

- Do not conduct a generic survey of all video anomaly detection methods unless needed to understand a figure's purpose.
- Do not rank papers solely by venue, citations, or visual attractiveness.
- Do not copy figures into a derivative collection without checking access, copyright, and attribution requirements.
- Do not treat aesthetic polish as evidence of scientific validity.
- Do not prematurely write a generic "scientific drawing skill" before the case evidence has been analyzed.
- Do not make this project a code implementation or benchmark reproduction task.

## Scope and analytical lens

The domain is video anomaly detection. The object of study is the visual communication in strong papers: overview figures, problem formulations, method diagrams, temporal/spatial representations, datasets and annotation illustrations, qualitative results, quantitative plots, ablations, comparisons, and graphical abstracts where present.

For each selected figure, investigate:
- **Narrative role:** what question it answers and where it appears in the paper's argument.
- **Claim-to-visual mapping:** which claim or distinction the figure makes legible.
- **Composition:** panel structure, reading order, grouping, whitespace, alignment, and visual hierarchy.
- **Encoding:** color, shape, line, arrows, spatial/temporal axes, scale, annotations, and legends.
- **Evidence integrity:** whether the visual supports the claim without hiding uncertainty, cherry-picking, or ambiguous comparisons.
- **Text integration:** title/caption, references in the body, and what the reader is expected to infer.
- **Transferable lesson:** the principle that could be reused in another paper, including limitations and context.

## Research method

1. **Existing-material-first reconnaissance.** Inspect the connected scholarly tools' existing workspaces, libraries, collections, saved searches, full texts, and notes. Record what was inspected, which accounts were used, and what gaps remain. Do not assume that a connected account has relevant materials until inspected.
2. **Corpus construction.** Build a transparent candidate set from existing materials first. If additional search is necessary, use the connected accounts in a balanced way rather than repeatedly consuming one account. Record account, query, date, purpose, and returned evidence for every new search.
3. **Selection and stratification.** Select papers for a mix of research influence, methodological coverage, venue/review quality where verifiable, figure richness, and pedagogical value. Keep selection rationale explicit.
4. **Contextual figure analysis.** Read papers sufficiently to understand the research claims and surrounding explanation; inspect the actual figures, not only abstracts or search snippets.
5. **Cross-paper synthesis.** Compare recurring and contrasting visual strategies; distinguish domain conventions from genuinely effective design decisions.
6. **Skill-oriented translation.** Convert evidence into actionable principles, decision procedures, checklists, and examples for academic writing and figure production.
7. **Integrated review.** Audit traceability, coverage, balance, and whether recommendations are supported by the analyzed papers.

## Evidence and provenance rules

- Every paper must have stable bibliographic identity where available (title, authors, year, venue, DOI/arXiv URL).
- Every figure-level observation must identify the paper and figure number / page or other stable locator.
- Distinguish direct observation from interpretation and generalization.
- Record unavailable full texts and figures as limitations; do not infer unseen figure details from abstracts.
- Record source/account provenance for materials retrieved from Undermind or Consensus.
- Cite and link original papers in downstream notes. Respect publisher/open-access terms; store analytical notes and permitted links rather than redistributing copyrighted PDFs or full-resolution figures.
- If sources disagree on bibliographic details, preserve the discrepancy until verified.

## Success criteria

The project is successful when:
- Existing materials in the connected research tools have been systematically inspected and their usefulness / gaps documented.
- A justified and diverse paper corpus has been selected, with traceable sources.
- A meaningful set of actual figures has been analyzed in context using a consistent but non-mechanical framework.
- Cross-paper findings explain both single-figure design and paper-level visual narrative.
- Recommendations are concrete enough to guide future academic writing, and each major recommendation is supported by examples or explicitly labeled as a hypothesis.
- A new AI can continue the project using the project files without relying on this chat.

## Constraints and decision boundaries

- **Confirmed:** The research domain is video anomaly detection; the focus is how strong papers draw figures and construct visual narrative; the purpose is preparation for academic-writing skill development.
- **Confirmed:** Use existing Undermind and Consensus materials substantially before opening broad new searches.
- **Confirmed:** If new searches are needed, distribute usage across connected accounts in a balanced manner.
- **Provisional:** The corpus may include both classic and recent papers; final time range and paper count should be evidence-driven.
- **Provisional:** The output may become a skill module or reference guide, but the exact packaging should follow the findings.
- **Resolved for current phase:** Existing Undermind workspaces and five Consensus threads were inventoried; three Consensus account usage states were checked. The root Consensus libraries are empty.
- **Resolved for selected corpus:** Ten core papers and two supplementary contrast cases have PDF-backed figure inspection and page-region locators; raw PDFs/screenshots are not archived.
- **Still unknown / bounded:** Whether a broader global search would reveal more visually exemplary VAD papers; whether dedicated interpretability VAD papers can be accessed; whether the current sample generalizes to the whole field.
- **Do not silently change:** Do not turn this into a method survey or a general graphic-design moodboard. Keep scientific communication and domain-specific evidence central.

## Collaboration and persistence

- Work in GitHub on this dedicated branch / PR; do not place evolving research content directly on `main`.
- Record useful findings while working. Do not wait for a polished final report before persisting intermediate evidence.
- Maintain the authoritative project state in `MASTER_CONTROL.md`; each work package owns its detailed plan and handoff.
- Separate project design from execution. A work package is not ready for execution until its scope, inputs, procedure, evidence requirements, acceptance criteria, and handoff boundary are explicit.
- If a finding requires a change to the research scope or selection logic, record the evidence and update this Charter and the Master Control together.
