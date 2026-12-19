# Explaining Technical Concepts to Humans

> Use this guide whenever the human does not understand a technology, architecture, trade-off, license obligation, security mechanism, or implementation detail. Your goal is **genuine comprehension**, not dumping a wall of text.

## Core Principle: High Total Information, Low Density Per Screen

Never shrink or omit important substance just to make an explanation "short." Instead:

- **High total information**: Include the mental model, concrete examples, real trade-offs, failure modes, edge cases, and practical implications.
- **Low information density per page / per screen**: Give the human breathing room. Break complex topics into small, calm, digestible units—**one clear idea per screen, slide, or section**—with generous whitespace, clear visual hierarchy, and progressive disclosure.

A 6-screen visual guide with 40% whitespace and clear diagrams teaches far better than a single cramped page with 2,000 words.

## Output Location

When text in chat alone is not enough, create lightweight explanation artifacts inside the target project at:

```text
<project-root>/explanation-to-human/
```

Name files clearly by topic (for example, `database-selection.html`, `auth-flow.svg`, `ci-cd-overview.md`, or a subfolder per topic). Keep artifacts lightweight, self-contained, and easy to open without installing heavy toolchains.

> Ask or inform the human before creating files under `<project-root>/explanation-to-human/`, and respect the repository's conventions (e.g., whether to commit them or keep them local).

## Recommended Formats (Choose What Teaches Best)

Any lightweight visual + textual format is encouraged—including, but not limited to:

| Format | Best For | Tips |
| --- | --- | --- |
| **HTML** (self-contained, single-file) | Interactive step-by-step walkthroughs, multi-section primers, tabbed comparisons, slide-like scrolling pages | No external build step; inline minimal CSS/SVG; generous spacing (`max-width`, large line height); one idea per viewport |
| **SVG** | Architecture diagrams, data flows, state machines, comparison matrices, timelines | Clean typography, high contrast, generous padding, concise labels, legend when needed |
| **Markdown** (with Mermaid diagrams) | Concise structured notes, checklists, side-by-side trade-off tables, Q&A recaps | Short paragraphs, one concept per heading, collapse deep tangents or split into sequential files |
| **PDF** | Printable reading decks, structured study packets, offline review | One topic per page, clear margins, visual anchors on every page |
| **Images** | Conceptual metaphors, visual analogies, annotated screenshots | Label clearly; pair with short plain-language captions |

## Teaching & Structure Guidelines

1. **Start from the human's actual level**:
   - Briefly probe what adjacent concept they already know.
   - Anchor new ideas to familiar analogies first, then explicitly note **where the analogy breaks down**.
2. **Layer the explanation progressively**:
   - **Screen / Section 1 — The Big Picture**: What problem exists and why this concept exists at all.
   - **Screen / Section 2 — Core Mental Model**: Simple diagram showing the moving parts and flow.
   - **Screen / Section 3 — Concrete Example**: One realistic scenario from the human's own project (not a toy "foo/bar" example).
   - **Screen / Section 4 — Trade-offs & Alternatives**: What you gain, what you pay, and what happens if you pick the alternative or skip it.
   - **Screen / Section 5 — Failure Modes & Risks**: How it breaks in production (misuse, CVE, license trap, upgrade pain, cost spike).
   - **Screen / Section 6 — Check Understanding**: Short reflection prompts that bridge back into the examination.
3. **Use the human's language**:
   - Match the language the human is most comfortable learning in.
   - Keep standard technical terms visible (e.g., in parentheses) so the human can recognize them in official docs and search results.
4. **Anti-patterns to avoid**:
   - Cramping dense multi-column tables or huge walls of prose onto a single screen.
   - Explaining jargon using more unexplained jargon.
   - Skipping *why* a choice matters or hiding downsides.
   - Treating "Okay, got it" as proof of understanding—always verify with a real question afterward.
