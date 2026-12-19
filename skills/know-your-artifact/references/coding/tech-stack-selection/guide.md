# Tech Stack Selection Guide

> Read this guide at project start—or before introducing or replacing any major technical dependency or infrastructure component. Do **not** scaffold, install packages, generate infrastructure configs, or modify project files until the human understands the trade-offs and passes the verification examination.

## 1. Mandatory Up-to-Date Research (Use Current System Date)

Before recommending any technology:

1. **Check the current system date** (do not rely on static training-data assumptions).
2. **Search for current information as of that date**, covering both:
   - **Latest options**: actively maintained releases, emerging standards, recent license changes, and newly deprecated tools.
   - **Mainstream / battle-tested options**: what production teams commonly adopt right now, ecosystem maturity, and hiring/documentation availability.
3. **Compare at least 2–3 viable candidates** per major component (including "do not add this component yet" when a simpler approach suffices).
4. **Verify volatile facts via search**, especially:
   - Current license terms (and any relicensing history)
   - Current LTS / EOL timelines and release cadence
   - Recent notable CVEs and patch responsiveness
   - Current free-tier / pricing / self-hosting constraints

## 2. Required Coverage Checklist

At project start, systematically walk through every area that applies to the project and make the human consciously aware of whether each component is needed—and **why** or **why not**:

### Core Data & Infrastructure
- **Databases**: Relational (e.g., PostgreSQL, MySQL, SQLite), document, key-value, time-series, or graph. Cover data model fit, ACID/consistency needs, migration burden, backup/restore, and scaling limits.
- **Middleware**: Message queues, event brokers, workflow engines, API gateways, reverse proxies, and background job workers. Clarify whether synchronous calls suffice or async decoupling is actually justified.
- **Vector Databases / Embedding Storage**: Whether semantic search, RAG, or similarity matching is needed; compare integrated extensions (e.g., pgvector-style approaches) versus dedicated vector stores, index trade-offs, and memory/cost impact.
- **Caching**: Whether caching is needed now or is premature optimization; evaluate in-memory vs. distributed caches (e.g., Redis-compatible alternatives), HTTP/CDN caching, invalidation strategy, and stale-data tolerance.
- **Runtime, Framework & Hosting**: Language/runtime version, framework lock-in, serverless vs. container vs. VM, local dev parity, and operational complexity.

### Legal, Vulnerability & Lifecycle Risk
- **Licenses**: Exact license of each chosen component and key dependencies (permissive vs. copyleft vs. source-available/BSL/SSPL/commercial). Explain concrete obligations (attribution, derivative works, SaaS disclosure, redistribution, revenue thresholds, or commercial license triggers).
- **CVEs (Common Vulnerabilities and Exposures)**: Search for recent high/critical CVEs affecting the candidate, common attack surfaces (e.g., unauthenticated exposure, RCE, injection), and how well maintainers respond to disclosures.
- **Patching & Maintenance**: Current EOL/LTS dates, release cadence, backward-compatibility track record, automated update strategy (e.g., Renovate/Dependabot), downtime implications during upgrades, and overall maintainer/community health.

### Delivery & Security
- **Whether to use CI/CD**: Explicitly evaluate the trade-off between adopting CI/CD from day one versus keeping checks manual initially (error risk, team size, deployment frequency, setup overhead).
- **Which CI/CD**: Compare options (e.g., GitHub Actions, GitLab CI, Buildkite, self-hosted runners, platform-native deploys) across cost/minutes, secret isolation, runner security, caching speed, and vendor lock-in.
- **Security Mechanisms**:
  - Authentication & authorization (session/JWT/OAuth/OIDC, RBAC/ABAC, least privilege)
  - Secrets management (env vars vs. dedicated secret store, rotation, never committing secrets)
  - Encryption (TLS in transit, encryption at rest, password hashing)
  - Supply-chain & code security (dependency audits, lockfiles, SBOM, SAST/DAST, signed releases)
  - Runtime defenses (input validation, parameterized queries, rate limiting, CORS/CSRF, network isolation, audit logging)
- **Observability & Recovery**: Structured logging, metrics, error tracking, alerts, backup frequency, and disaster recovery expectations (RPO/RTO).

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before making any modifications**:

1. **Present the structured comparison** for the relevant stack components, grounded in current-date search results. Clearly highlight:
   - What each option solves
   - Key trade-offs and failure modes
   - License, CVE, and patching implications
   - What was rejected and why
   - Operational cost and "hidden complexity"
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—not yes/no confirmation:
   - *Why* is this component necessary (or intentionally omitted) for this project?
   - What concrete failure mode, cost spike, or scaling limit appears first if traffic or data grows?
   - What happens if a license changes, a critical CVE drops tomorrow, or the chosen version reaches EOL?
   - What are the trade-offs of the chosen CI/CD and security setup compared to the runner-up?
   - How would you roll back a bad release or rotate a leaked secret?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the reasoning, trade-offs, and key risks in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help, follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the agreed stack before creating or modifying project files. When appropriate, record the finalized decisions (with rationale, rejected alternatives, license, patching plan, and review date) in the project's documentation (for example, an ADR or `explanation-to-human/` summary) so future maintainers know why each choice was made.
