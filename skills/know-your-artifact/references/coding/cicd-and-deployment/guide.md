# CI/CD & Deployment Guide

> Read this guide before designing or modifying CI pipelines, release workflows, deployment strategies, infrastructure-as-code (IaC), runner permissions, or production monitoring/SLO gates. Do **not** author workflow files, grant CI deploy credentials, apply IaC changes, alter branch protections, or trigger production rollouts until the human understands the blast radius, rollback path, and trade-offs—and passes the verification examination.

## 1. Mandatory Current-Date Platform & Security Check

Before locking in CI/CD actions, runner images, IaC providers, or deployment tooling:

1. **Check the current system date** (do not rely on static training-data assumptions).
2. **Verify current facts as of that date**, including:
   - Deprecated runner OS versions, action majors, or provider APIs.
   - Recent supply-chain advisories affecting CI actions, buildpacks, or deployment tools.
   - Current pricing/minute limits, concurrency quotas, and free-tier constraints on the chosen CI/CD platform.
3. **Evaluate simplicity first.** Explicitly confirm whether a full multi-stage pipeline is justified today or whether a minimal automated gate (lint + test + safe deploy) fits the team size and release cadence better.

## 2. Required Coverage Checklist

Systematically walk through every area that applies to the pipeline or release change and ensure the human consciously understands each trade-off:

### Pipeline Architecture & Quality Gates
- **Stage Ordering (Fast-Fail)**: Order checks from cheapest/fastest to most expensive: formatting/lint -> typecheck -> unit tests -> build -> integration/contract tests -> security scans (SAST/dependency/secret/container) -> artifact publish -> deploy.
- **Artifact Promotion ("Build Once, Deploy Many")**: Produce a single immutable, versioned artifact (container image digest, signed bundle) in CI and promote that exact artifact across environments. Never rebuild separately per environment with drifting dependencies.
- **Branch Protection & Required Checks**: Enforce required status checks, code review, and linear/signed commit policies where risk warrants it. Keep critical deploy workflows scoped to protected branches/tags with environment approval gates when needed.
- **Caching & Concurrency**: Use dependency/build caching carefully (never share poisoned caches between untrusted PRs and privileged release jobs). Cancel superseded PR runs safely; serialize production deployments per environment so two rollouts cannot race.

### Environment Parity (Dev / Staging / Prod)
- **Configuration vs. Code**: Keep the exact same artifact across environments; inject differences via explicit, validated configuration/environment variables.
- **Parity Gaps**: Document where dev/staging inevitably differ from prod (data volume, traffic shape, external sandbox APIs, replica count, managed service tiers). Test *schema migrations* and config validation against realistic staging shapes before prod.
- **Ephemeral vs. Long-Lived Staging**: Evaluate whether a shared staging environment causes bottlenecks/drift compared to ephemeral preview environments per PR (at higher infra cost/cleanup complexity).

### Deployment Strategies
- **Rolling Update**: Replaces instances incrementally. Low resource overhead; requires old and new versions to coexist cleanly (backward-compatible APIs and additive DB migrations).
- **Blue-Green Deployment**: Runs two identical environments and switches traffic over. Fast cutover and instant rollback; doubles compute cost during release and still does not automatically undo destructive DB changes.
- **Canary Release**: Routes a small percentage of traffic to the new version while monitoring error rates/latency before full promotion. Best blast-radius reduction; requires good observability, automated or disciplined promotion criteria, and extra routing setup.
- **Feature Flags (Decouple Deploy from Release)**: Ship dark code behind runtime flags so exposure can be rolled back in seconds without redeploying. Requires flag lifecycle hygiene (ownership, cleanup deadlines) to avoid permanent dead-branch debt.
- **Database Migration Safety**: Prefer expand-and-contract (additive column/table -> dual-write/backfill -> switch reads -> remove old column in a later release) so code rollback never crashes against an incompatible schema.

### Rollback & Forward-Fix Readiness
- **Clear Rollback Trigger & Mechanism**: Define *before deploying* how to revert traffic/artifact version (redeploy previous immutable digest, flip blue-green router, toggle feature flag) and how long rollback takes.
- **Irreversible Side Effects**: Explicitly identify operations that *cannot* be rolled back by reverting code (dropped columns, mutated customer records, sent emails, charged cards). For these, define backup/restore verification or a forward-fix plan.
- **Dry-Run & Rollback Drills**: Verify rollbacks actually work (not just theoretically). Keep previous artifacts retained long enough to revert cleanly.

### Secrets, OIDC & Runner Hardening
- **OIDC Federated Auth Over Static Keys**: Prefer short-lived, workload-federated tokens (e.g., OIDC from CI to cloud provider) scoped tightly by repo, branch, and environment instead of long-lived cloud access keys stored in CI secrets.
- **Least-Privilege Tokens**: Set explicit minimal permissions on CI tokens (e.g., default read-only; grant `contents: write`, `packages: write`, or `id-token: write` only on the single job that needs it).
- **Untrusted PR Isolation**: Never expose production secrets or write tokens to workflows triggered by untrusted forks (`pull_request_target` footguns). Avoid interpolating untrusted PR titles, branch names, or commit messages directly into shell scripts (script injection).
- **Pinning & Runner Security**: Pin third-party CI actions to immutable commit SHAs rather than mutable tags. Consider ephemeral runners over persistent self-hosted runners for untrusted code; isolate build and deploy credentials across separate jobs.

### Infrastructure as Code (IaC) Drift & Blast Radius
- **Reviewable Plans**: Require `plan`/diff output before every `apply`. Review resource *replacements* and *deletions* explicitly—a seemingly small rename can drop a database or recreate a load balancer.
- **State Security & Locking**: Store IaC state remotely with encryption, versioning, and locking so concurrent runs cannot corrupt state or expose embedded secrets.
- **Blast-Radius Segmentation**: Split stateful/foundational resources (networking, DNS, databases, IAM) from frequently changing application resources so a routine app deploy cannot accidentally alter core infrastructure.
- **Drift Detection**: Detect manual console ("click-ops") changes periodically and either codify or revert them before the next urgent apply breaks silently.

### Post-Deploy Verification, SLOs & Error Budgets
- **Health Checks**: Separate *liveness* (is the process stuck?) from *readiness* (can it safely serve traffic right now?). Avoid liveness probes that cascade-restart healthy pods when a downstream DB blips.
- **Smoke Tests & Synthetic Checks**: Run lightweight post-deploy checks against the real deployed endpoint covering core health and critical paths.
- **SLIs, SLOs & Error Budgets**: Track user-facing indicators (availability, latency percentiles, error rate). Tie deployment pace and alert thresholds to SLOs and error budgets rather than noisy CPU/memory alerts alone.
- **Actionable Alerts**: Alert on symptoms requiring human intervention, link directly to runbooks/dashboards, and ensure deploys are observable with release markers/version tags so regressions correlate instantly to a rollout.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before creating/modifying pipeline configs, granting deploy credentials, applying IaC, or rolling out to production**:

1. **Present the pipeline & rollout design** clearly:
   - Exact stages and required gates (including what is intentionally skipped or deferred)
   - Chosen deployment strategy, artifact promotion model, and DB migration plan
   - Rollback mechanism, irreversible side effects, and estimated rollback time
   - Secret/OIDC permission model and untrusted-PR boundary
   - IaC blast-radius boundaries and post-deploy verification signals
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—not yes/no confirmation:
   - *Why* is this deployment strategy (rolling / blue-green / canary / feature flag) the right trade-off here compared to the runner-up?
   - If a release passes CI and deploys cleanly, then causes a 5% error spike in production, how do you detect it, roll it back, and handle any database schema change made during the rollout?
   - Why should this CI workflow use OIDC / least-privilege job tokens instead of a single repo-wide admin secret—and what happens if an untrusted PR triggers the workflow?
   - What is the blast radius if an IaC `apply` goes wrong, and how does the plan/state setup prevent accidental destruction or concurrent corruption?
   - Which post-deploy signal tells you the release is actually healthy for users (not just "container started")?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the pipeline gates, rollout/rollback trade-offs, credential boundaries, IaC blast radius, and verification signals in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help (such as pipeline stage flows, blue-green vs. canary diagrams, expand-and-contract migrations, or OIDC token exchanges), follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the agreed pipeline and deployment plan before editing files. Record lasting operational decisions—deployment strategy, rollback runbook, required CI checks, OIDC/secret scopes, IaC state/blast-radius boundaries, SLO targets, and review date—in project documentation (for example, an ADR, `RUNBOOK.md`, or `explanation-to-human/` summary) so future operators can release and recover safely.
