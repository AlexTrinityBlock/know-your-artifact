# Academic and Research Writing Guide

> Read this guide before drafting, restructuring, or revising research papers, literature reviews, grant/project proposals, technical reports, or analytical essays. Do **not** generate final drafts, insert unverified citations, or proceed toward submission until the human owns the claims, evidence, structure, and risks—and passes a moderately in-depth verification examination in their own language.

## 1. Mandatory Grounding & Citation Integrity Rule

Before drafting or editing any academic or research artifact:

1. **Never fabricate citations or references.** AI models routinely hallucinate plausible titles, authors, journals, years, DOIs, URLs, and quoted findings. Every single citation must be **verified against a primary source or authoritative bibliographic record** (e.g., publisher page, DOI resolver, PubMed, arXiv, Crossref, Semantic Scholar, library catalog, or the actual PDF/text provided by the human).
2. **If you cannot verify a source, mark it explicitly** as `[CITATION NEEDED — UNVERIFIED]` rather than inventing details or citing from memory.
3. **Verify quoted content and attribution**: confirm that the cited paper actually makes the specific claim attributed to it—not merely a loosely related point—and check whether the paper has been corrected, retracted, or superseded (use the current system date).
4. **Distinguish source status**: explicitly separate peer-reviewed publications, preprints, white papers, gray literature, datasets, and informal sources.

## 2. Required Coverage Checklist

Systematically walk through every area that applies to the document and confirm the human consciously owns each decision:

### Argument, Evidence & Sources
- **Thesis & Falsifiability**: State the central research question, hypothesis, or thesis clearly. Specify what evidence or observation would refute, weaken, or bound the claim. Separate descriptive findings from normative recommendations.
- **Evidence Quality & Primary vs. Secondary Sources**: Prefer primary sources (original studies, datasets, proofs, statutes, archives) over secondary summaries or textbooks. Evaluate source quality: sample size, measurement validity, study design, conflicts of interest, funding disclosures, and recency.
- **Citation Integrity & Hallucinated-Reference Verification**: Maintain a strict trace from every factual or theoretical claim to a verified reference (author, year, title, venue, DOI/URL, and relevant section/page). Verify that secondary citations are not misattributed ("telephone game" drift) and that preprints are labeled as non-peer-reviewed.

### Methodology & Analytical Rigor
- **Methodology Transparency & Reproducibility**: Document research design, data sources, inclusion/exclusion criteria, preprocessing steps, instruments/prompts, software/package versions, parameters, random seeds, and evaluation metrics with enough detail that an independent reader can evaluate or reproduce the work.
- **Statistical & Logical Pitfalls**: Actively screen for and explain relevant failure modes:
  - **Correlation vs. causation** (confounders, reverse causality, unmeasured variables)
  - **Selection, sampling, and survivorship bias** (who is missing from the data?)
  - **p-hacking, HARKing, and multiple comparisons** (reporting only favorable slices or unadjusted significance tests)
  - **Effect size vs. statistical significance** (confidence intervals, practical magnitude, base-rate neglect)
  - **Logical fallacies** (strawmanning, cherry-picking, hasty generalization, moving goalposts)
- **Explicit Limitations & Counterarguments**: Address the strongest counterarguments, alternative explanations, boundary conditions, missing data, external validity limits, and unresolved tensions directly rather than burying or dismissing them.

### Integrity & Compliance
- **Plagiarism & Paraphrasing Integrity**: Ensure ideas, structures, figures, and phrasing derived from others are properly attributed. Do not rely on superficial synonym-swapping ("patchwriting"). Use quotation marks with exact locators for verbatim text, and ensure synthesis truly reformulates arguments in the author's own analytical voice.
- **AI-Assistance Disclosure Policies**: Check the target venue, journal, institution, funder, or course policy on generative AI use. Clarify what forms of assistance are allowed, prohibited, or require disclosure (e.g., brainstorming, editing, code generation, literature triage), and remember that **the human author remains fully accountable** for every claim, calculation, and reference.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before finalizing or submitting research text**:

1. **Present the structured research argument & evidence map**, clearly highlighting:
   - Central thesis/research question, scope, and falsifiability condition
   - Key claims mapped to evidence tier (primary vs. secondary, peer-reviewed vs. preprint) and verification status
   - Methodological design, reproducibility artifacts, and known statistical/logical vulnerabilities
   - Strongest counterarguments and explicit limitations
   - Citation-verification status (confirmed vs. `[UNVERIFIED]`) and applicable AI-disclosure / plagiarism rules
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real ownership—not yes/no confirmation:
   - State your thesis and explain what specific result or counterexample would prove you wrong.
   - Pick two key citations or evidence points: are they primary or secondary sources, how were they verified, and what exact claim inside each source supports your sentence?
   - What is the weakest methodological link or biggest statistical/logical threat (e.g., confounding, selection bias, survivorship bias, multiple testing, generalizability) in your argument?
   - What is the strongest counterargument a critical peer reviewer would raise, and how does your draft concede, bound, or refute it?
   - Under the target venue's or institution's rules, what AI assistance must be disclosed—and which parts must you independently verify to take full authorship responsibility?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately defends the thesis, evidence quality, citation verification, methodology, pitfalls, limitations, and integrity obligations in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help, follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the approved thesis, verified reference list, unresolved `[CITATION NEEDED — UNVERIFIED]` markers, reproducibility checklist, and AI-disclosure statement before drafting or revising final text. Keep a concise verification log (or `explanation-to-human/` note) documenting source checks, retracted/superseded exclusions, and analytical trade-offs so co-authors and reviewers can audit the work.
