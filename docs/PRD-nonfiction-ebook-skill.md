# PRD: Non-fiction E-book Authoring Skill

## Problem Statement

Authors who want to produce credible non-fiction e-books face a fragmented workflow: research is scattered across low-quality web results, structure is improvised chapter by chapter, and drafts often mix verified facts with unsourced claims. Cursor users need a repeatable agent skill that takes a topic, conducts decision-grade research from trustworthy sources, designs a coherent chapter architecture, and drafts publication-ready prose—with heavy human checkpoints so quality stays under author control.

## Solution

A personal Cursor agent skill (`nonfiction-ebook`) that runs a phased pipeline: kickoff and book brief → approved research plan → source-backed research brief and claim ledger → approved outline → chapter-by-chapter drafting with per-chapter approval → editorial and consistency passes → assembled manuscript with front/back matter → EPUB export via Pandoc. Every factual claim in the manuscript must trace to an approved source from the research brief. Sources are limited to academic, official, established publishing, reputable news, and primary organizational documents; forums and social media are excluded. Wikipedia may be used only to discover primary sources, never cited as evidence.

## User Stories

1. As an author, I want to enter a topic and audience for my book, so that the agent frames research and tone correctly.
2. As an author, I want to choose voice and length at kickoff (~40–60k words default), so that each run matches my intent.
3. As an author, I want the agent to propose research depth based on topic complexity, so that I do not under- or over-research.
4. As an author, I want to approve the research plan before any web search runs, so that I control scope and cost.
5. As an author, I want research to use WebSearch when available in the session, so that findings are current and retrievable.
6. As an author, I want a graceful fallback when WebSearch is unavailable, so that I can supply URLs/PDFs manually without abandoning the workflow.
7. As an author, I want a rated source inventory (type, freshness, strength), so that I can see what evidence the book rests on.
8. As an author, I want disputable findings flagged with contradictions, so that the book does not fake consensus.
9. As an author, I want an APA-style bibliography and in-text citations, so that the ebook meets professional citation norms.
10. As an author, I want a claim-to-source ledger, so that every factual statement can be audited before publication.
11. As an author, I want forums, Reddit, random blogs, and social posts blocked by policy, so that credibility is protected.
12. As an author, I want Wikipedia used only as a discovery layer, so that citations always point to primary or tier-one secondary sources.
13. As an author, I want peer-reviewed, .gov/.edu, official filings, major news, and established publishers prioritized, so that facts are defensible.
14. As an author, I want to approve the full outline before drafting begins, so that structure matches my goals.
15. As an author, I want chapters ordered by conceptual dependency (DAG), so that readers are not exposed to ideas before prerequisites.
16. As an author, I want how-to, explainer, and reference-style content supported, so that one skill covers my common book types.
17. As an author, I want one chapter drafted at a time with my approval before the next, so that I can correct course early.
18. As an author, I want each chapter draft validated against the claim ledger, so that uncited facts are caught before I review prose.
19. As an author, I want an editorial pass for clarity and flow (short paragraphs, coherent sections), so that the book reads well.
20. As an author, I want a cross-chapter consistency pass, so that terminology and facts do not contradict earlier chapters.
21. As an author, I want an introduction and conclusion generated from the approved outline, so that the manuscript feels complete.
22. As an author, I want a glossary of key terms, so that reference-oriented readers can look up definitions.
23. As an author, I want a keyword index, so that readers can navigate topic-dense material.
24. As an author, I want an auto-generated table of contents, so that EPUB navigation works out of the box.
25. As an author, I want a references section synced with in-text APA citations, so that bibliography stays consistent.
26. As an author, I want a standard project folder layout on disk, so that I can version-control and resume work.
27. As an author, I want `book-brief.md` to capture decisions from kickoff, so that later phases stay aligned.
28. As an author, I want research artifacts saved under `research/`, so that I can inspect or replace sources.
29. As an author, I want chapters as separate Markdown files, so that diffs and reviews stay manageable.
30. As an author, I want EPUB built via Pandoc from the assembled manuscript, so that I can publish without a separate toolchain in v1.
31. As an author, I want EPUB metadata (title, author, language) captured at kickoff, so that distribution files are correctly labeled.
32. As an author, I want the skill to trigger on phrases like "write a non-fiction ebook", "research and draft a book on", so that I do not memorize internal steps.
33. As an operator, I want the skill stored under `~/.cursor/skills/`, so that it is available across projects.
34. As an operator, I want optional bundled scripts to enforce source policy and uncited-claim detection, so that validation is deterministic.
35. As an author, I want inference labeled explicitly when evidence is thin, so that readers are not misled.
36. As an author, I want statistics, dates, proper names, and causal claims treated as high-risk, so that they are always cited.
37. As an author, I want to resume an in-progress book by opening its project folder, so that long books span multiple sessions.
38. As an author, I want chapter learning objectives stated in the outline, so that each chapter has a clear job.
39. As an author, I want reference/handbook chapters to support lookup-style sections, so that dense topics remain scannable.
40. As an author, I want how-to chapters to end with actionable checklists where appropriate, so that practical books deliver outcomes.
41. As an author, I want explainer chapters to build intuition before jargon, so that general readers stay engaged.
42. As an author, I want the research brief to inform but not verbatim-copy sources, so that the book is original prose.
43. As an author, I want access dates recorded for web sources, so that APA references are complete.
44. As an author, I want DOIs and ISBNs captured when available, so that academic and book citations are precise.
45. As an maintainer, I want the skill to document works-well-with relationships to `research-synthesis` and `edit-article`, so that agents compose skills correctly.
46. As an author, I want build output under `build/` and not mixed with sources, so that generated EPUBs are easy to find.
47. As an author, I want a failed Pandoc build to surface actionable errors, so that I can fix Markdown structure quickly.
48. As an author, I want duplicate sources deduplicated in the bibliography, so that reference lists stay clean.
49. As an author, I want stale sources flagged when freshness matters, so that time-sensitive topics are accurate.
50. As an author, I want out-of-scope requests (fiction, cover design, KDP upload) declined clearly, so that expectations stay realistic.

## Implementation Decisions

### Skill identity and placement

- **Name:** `nonfiction-ebook`
- **Location:** Personal skill at `~/.cursor/skills/nonfiction-ebook/`
- **Layout:** `SKILL.md` (primary workflow), `references/source-policy.md`, `references/citation-apa.md`, `references/project-layout.md`, `scripts/` for validators

### Phased workflow (heavy checkpoints)

1. **BookKickoff** — Collect topic, subtitle, audience, book type (how-to / explainer / reference), target length (~40–60k words), voice (ask each run), EPUB metadata, and confirm heavy gate mode.
2. **ProjectScaffold** — Create canonical book project: `book-brief.md`, `research/`, `outline.md`, `chapters/`, `references.bib` (or `references.md`), `build/`.
3. **ResearchPlanner** — Propose research questions, estimated source count, and time-sensitive subtopics; **stop for user approval**.
4. **ResearchExecutor** — Run WebSearch (required when tool available); fetch and inventory sources; apply SourcePolicy scoring; save raw notes per source under `research/`.
5. **ResearchBrief** — Synthesize findings, contradictions, confidence, gaps; produce APA bibliography and **claim→source ledger**; **stop for user approval**.
6. **OutlineArchitect** — Chapter tree with dependencies, per-chapter objectives, estimated word budgets; **stop for user approval**.
7. **ChapterDrafter** — For each chapter in dependency order: draft from brief + outline; apply APA in-text citations; run ClaimValidator; present to user; **stop for approval before next chapter**.
8. **EditorialPass** — Section-level clarity, flow, ~240-word paragraph guidance (aligned with `edit-article` patterns).
9. **ConsistencyPass** — Terminology glossary check, cross-chapter fact alignment, resolve or flag contradictions.
10. **ManuscriptAssembler** — Introduction, conclusion, glossary, index, TOC, consolidated references.
11. **EpubBuilder** — Pandoc command documented in skill; input assembled `manuscript.md` or chapter merge; output `build/book.epub`.

### Deep modules (interfaces)

| Module | Responsibility | Stable interface |
|--------|----------------|------------------|
| SourcePolicy | Tier rules, domain blocklist, Wikipedia rule | `is_allowed_source(url, metadata) -> {allowed, reason, tier}` |
| ResearchPlanner | Scope proposal | `research_plan.md` approved by user |
| ResearchBrief | Evidence package | `claim_ledger.yaml` + `bibliography.apa.md` |
| OutlineArchitect | Structure | `outline.md` with `depends_on: []` per chapter |
| ClaimValidator | Citation coverage | `validate_chapter(path, ledger) -> report` |
| EpubBuilder | Export | `build_book.sh` or documented pandoc invocation |

### Source policy (normative)

**Allowed tiers:** peer-reviewed literature and preprints where appropriate; university and government sites; official standards and filings; books from established publishers; major news and trade press with attributable authors.

**Blocked by default:** forums, Q&A farms, social networks, anonymous blogs, SEO content farms, unverifiable wikis (except discovery per below).

**Wikipedia:** May be used to find primary sources; **must not** appear in bibliography or claim ledger as supporting evidence.

**WebSearch:** Required when the tool exists in the session. If unavailable, pause and request user-provided sources or wait until search is enabled.

### Citation and claims

- **Style:** APA parenthetical in-text + consolidated References.
- **Rigor:** Every factual claim in chapter prose must map to an entry in the approved claim ledger before the chapter is presented for human review.
- **Inference:** Mark explicitly; do not present inference as cited fact.

### Book types

- **How-to:** Action steps, prerequisites, checklists, safety/limitations where relevant.
- **Explainer:** Conceptual progression, analogies, minimal jargon before definitions.
- **Reference:** Scannable sections, glossary links, consistent term definitions.

### Integrations

- **`research-synthesis`:** Use evidence rules during ResearchBrief (contradictions, confidence, no false consensus).
- **`edit-article`:** Use during EditorialPass (section order, dependency-aware flow, paragraph length guidance).

### EPUB

- **Tooling:** Pandoc (user-installed); skill documents minimum version and sample command.
- **Inputs:** Merged Markdown + YAML metadata block (title, author, lang).
- **Output:** `build/<slug>.epub`

### Repository for skill development

- Development and PRD tracking live in `nonfiction-ebook-skill` repo (this repository).
- Shipping artifact is the personal skill directory copied or symlinked to `~/.cursor/skills/nonfiction-ebook/`.

## Testing Decisions

### What makes a good test

- Test **observable behavior** of scripts and policies: given input URL or chapter text, produce pass/fail reports.
- Do **not** test LLM phrasing quality in CI; human gates cover prose.
- Prefer golden-file fixtures for validator edge cases.

### Modules to test (v1)

1. **SourcePolicy script** — Allow/block exemplar URLs per tier; Wikipedia never counts as evidentiary; blocklist for reddit.com, quora.com, etc.
2. **ClaimValidator script** — Flag sentences presenting dates, numbers, proper-noun facts, or causal language without a nearby citation marker or ledger ID; false-positive tuning via fixtures.

### Not tested in v1

- Pandoc EPUB smoke test (deferred; manual check documented in skill release checklist).
- End-to-end LLM chapter quality.

### Prior art

- Validator pattern: Husky-style pre-commit scripts in other skills (`setup-pre-commit` ecosystem).
- Evidence discipline: `research-synthesis` judgment rules.
- Phased saves: `panning-for-gold` permanent-file rules (adapt: always save research and chapters to disk before continuing).

## Out of Scope

- Fiction, memoir creative license, poetry.
- Cover design, illustration generation, print layout.
- Automated upload to Amazon KDP, Apple Books, or Ingram.
- Legal review, plagiarism detection services, ISBN registration.
- Translation and multi-language editions.
- Collaborative multi-author permission models.
- Real-time sync with reference managers (Zotero/Mendeley) in v1.
- Audio audiobook production.
- Replacing human approval gates with full autonomy.

## Further Notes

- **Default length:** Medium (~40–60k words); user may override at kickoff.
- **Voice:** Asked every run; stored in `book-brief.md`.
- **Checkpoint mode:** Heavy gates throughout v1; future skill version may add configurable lightness.
- **Risk:** Agents may hallucinate citations; ClaimValidator plus human review per chapter mitigates but does not eliminate—skill must instruct: *never invent DOIs, page numbers, or quotes*.
- **Release sequence:** (1) SKILL.md + references, (2) SourcePolicy + ClaimValidator scripts, (3) example book fixture project, (4) Pandoc doc in EpubBuilder section.
