# Technical Documentation Guide

> Read this guide before drafting, restructuring, or publishing READMEs, specifications, API documentation, ADRs, runbooks, or developer/user guides. Do **not** generate final documentation, overwrite existing docs, or publish changes until the human owns the claims, evidence, structure, and risks—and passes a moderately in-depth verification examination in their own language.

## 1. Mandatory Grounding Before Drafting

Before writing any technical document:

1. **Inspect the actual artifact under documentation** (source code, schemas, CLI help output, OpenAPI/protobuf definitions, config files, deployment manifests, or incident logs). Do not document behavior from memory or assumptions.
2. **Confirm the document type and scope**: explicitly classify the artifact as a README, specification, API reference, ADR (Architecture Decision Record), operational runbook, or guide—and state what it intentionally excludes.
3. **Verify volatile facts against the current version**: check exact CLI flags, endpoint paths, payload fields, error codes, default values, supported runtime/OS versions, and current system date for deprecation or review dates.
4. **Identify what cannot be verified**: flag any undocumented edge cases, untested commands, or ambiguous behaviors for the human rather than filling gaps with plausible guesswork.

## 2. Required Coverage Checklist

Systematically walk through every area that applies to the document and confirm the human consciously owns each decision:

### Audience, Purpose & Structure
- **Audience & Assumed Prerequisites**: Define the primary reader (e.g., newcomer, integrator, on-call engineer, reviewer) and list exact assumed knowledge, access permissions, installed tools, and environment setup.
- **Diátaxis-Style Distinction**: Keep document modes separate instead of blending them into one unfocused wall of text:
  - **Tutorial** (learning-oriented): guided, repeatable path to an initial success for a beginner.
  - **How-to Guide** (task-oriented): step-by-step recipe to solve a concrete real-world problem.
  - **Reference** (information-oriented): accurate, complete, neutral lookup of APIs, configs, flags, schemas, and constraints.
  - **Explanation** (understanding-oriented): architecture, rationale, trade-offs, and mental models (why things work this way).
- **Artifact-Specific Requirements**:
  - **README**: One-sentence purpose, who it is for, quickstart path, prerequisites, key limits, and links to deeper docs.
  - **Spec**: Scope/non-goals, requirements, invariants, edge cases, interfaces, acceptance criteria, and open questions.
  - **API Docs**: Auth, endpoints/signatures, request/response schemas, types, defaults, pagination/rate limits, idempotency, error taxonomy, and breaking-change notes.
  - **ADR**: Context, decision drivers, considered options, chosen decision, consequences (positive and negative), status, and review trigger.
  - **Runbook**: Symptoms/alerts, severity/escalation, blast radius, pre-checks, exact remediation steps, verification check, rollback path, and post-incident follow-up.

### Accuracy, Usability & Failure Paths
- **Accuracy & Version Pinning**: Pin exact software, API, SDK, runtime, and spec versions where behavior varies across releases. Clearly mark deprecated features, alpha/experimental guarantees, and breaking changes.
- **Executable & Copy-Pasteable Examples**: Provide minimal, realistic, complete examples with explicit inputs and expected outputs. Do not omit imports, required env vars, placeholders that look like real values, or formatting that breaks copy-paste. Distinguish commands the reader runs from output they should see.
- **Failure & Troubleshooting Paths**: Document the most common failure modes, exact error messages, likely root causes, diagnostic commands, and safe recovery or rollback steps—especially for destructive or irreversible operations.

### Hygiene & Lifecycle Maintenance
- **Link & Diagram Hygiene**: Verify internal relative paths, heading anchors, and external URLs resolve. Ensure diagrams (e.g., Mermaid, ASCII, SVG) match the current implementation, carry clear labels and legends, and include a concise text summary for accessibility and diffability.
- **Ownership & Maintenance (Preventing Doc Rot)**: Assign a clear owner or team, a last-verified date or version, a review trigger (e.g., PR touching public API, major release, quarterly audit), and—where feasible—automated checks (link checker, snippet test, schema-to-doc generation, linting). Call out docs that should be archived or deleted rather than left stale.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before finalizing or writing project documentation**:

1. **Present the structured documentation plan**, clearly highlighting:
   - Document type (Diátaxis quadrant or artifact type) and what belongs elsewhere
   - Target audience, prerequisites, and core claims that must stay factually accurate
   - Evidence source for each technical claim (code, schema, test, config, or explicit assumption)
   - Key risks of getting the document wrong (e.g., silent failure, data loss, broken onboarding, incident delay, outdated contract)
   - Ownership, verification plan, and doc-rot prevention strategy
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real ownership—not yes/no confirmation:
   - Who is the exact reader, what are they trying to achieve, and why does this document follow *this* Diátaxis mode instead of another?
   - Which specific claims, flags, defaults, or invariants in this doc would break a user or mislead an on-call engineer if they drifted out of date?
   - If a reader runs your main example on a clean machine or wrong version, what fails first—and how does the doc guide them out?
   - Where do the source of truth and the documentation live, and what concrete event triggers updating or deleting this doc?
   - What is deliberately omitted or simplified, and could that omission cause security, reliability, or contractual harm?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the audience, structure, factual basis, failure paths, risks, and maintenance plan in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help, follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the agreed scope, version target, owner, and verification plan before writing or updating files. Record the `Last verified` version/date, owner, and source-of-truth reference directly in the document header or repository metadata (or in a lightweight `explanation-to-human/` note) so future maintainers know when to trust or revise it.
