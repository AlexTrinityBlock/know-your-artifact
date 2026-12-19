# Security Guide

> Read this guide before designing or changing authentication, authorization, data ingestion, cryptography, secrets handling, third-party dependencies, or network-exposed behavior. Do **not** write security-sensitive code, configure auth providers, add credentials, suppress vulnerability warnings, or ship endpoints until the human understands the threat model, trade-offs, and failure modes—and passes the verification examination.

## 1. Mandatory Current-Date Vulnerability & Advisory Check

Whenever dependencies, cryptographic primitives, auth libraries, frameworks, or protocols are involved:

1. **Check the current system date** (do not rely on static training-data assumptions).
2. **Search for current CVEs and security advisories as of that date**, covering:
   - Known high/critical CVEs affecting the chosen runtime, framework, auth library, ORM, parser, or container base image.
   - Recently deprecated algorithms, protocol versions, or default settings (e.g., weak hash functions, outdated TLS versions, unsafe JWT algorithms).
   - Maintainer security posture: whether a `SECURITY.md` or disclosure channel exists, recent patch turnaround times, and whether upstream releases are still receiving security backports.
3. **Verify claims from primary sources** (vendor advisories, NVD/GHSA/OSV, official docs) rather than blog posts or memorized checklists.
4. **Never silence a finding blindly.** Every ignored alert or accepted risk requires written justification, compensating controls, an owner, and an expiration/review date.

## 2. Required Coverage Checklist

Systematically walk through every area that applies to the change and ensure the human consciously accepts the design and residual risk:

### Threat Modeling
- **Assets**: Identify what is actually worth stealing, corrupting, or disrupting (credentials, PII, financial records, signing keys, compute/billing quotas, service availability).
- **Trust Boundaries**: Map every point where data or control crosses between privilege levels (browser to API, API to database, webhook to worker, CI runner to production, tenant A to tenant B, user prompt to LLM tool call).
- **Attacker Goals & Realistic Actors**: Consider unauthenticated internet scanners, malicious authenticated users, compromised tenant accounts, malicious or compromised dependencies, and insider mistakes.
- **Abuse Cases & Blast Radius**: Ask how a feature can be abused even when used through valid API calls (scraping, enumeration, account takeover, privilege escalation, cost exhaustion), and how far a single compromise spreads.

### Authentication (AuthN) & Authorization (AuthZ)
- **Sessions vs. JWTs**:
  - Server-side opaque sessions allow immediate revocation and simpler security reasoning, at the cost of a session store lookup.
  - Stateless JWTs avoid central lookups per request, at the cost of hard revocation, token bloat, expiration windows, and strict key/algorithm management (never accept `alg: none`; pin expected `alg`, `iss`, `aud`, and `exp`).
  - Refresh tokens must be rotated with reuse detection and stored safely (e.g., `HttpOnly`, `Secure`, `SameSite` cookies in browsers rather than `localStorage` when XSS is a concern).
- **OAuth 2.0 / OIDC**: Use Authorization Code Flow with PKCE for interactive clients. Always validate `state`, `nonce`, and exact redirect URIs. Separate *authentication* (who the user is via ID token) from *authorization* (what the caller may do via scoped access tokens).
- **Access Control Models (RBAC / ABAC / ReBAC)**: Pick the simplest model that captures real ownership and hierarchy rules. Enforce authorization centrally on the server at every state change and read—never rely on hidden UI buttons or client-supplied role/tenant IDs.
- **IDOR & Broken Object-Level Authorization**: Always scope queries by the authenticated principal/tenant (e.g., `WHERE id = $1 AND tenant_id = $2`). Prefer unguessable IDs as defense-in-depth, never as a substitute for ownership checks.
- **Least Privilege**: Default-deny every endpoint, database role, service account, and cloud IAM policy. Separate read-only, write, and admin credentials.

### Input Validation & Injection Defense
- **Validation & Canonicalization**: Validate type, format, length, range, and allowed enum values on the server using strict allowlists. Reject unexpected fields on mass-assignment paths. Parse data once in one consistent representation before checking it.
- **SQL Injection (SQLi)**: Always use parameterized queries / prepared statements. For dynamic identifiers (table names, sort columns), map user input through a strict allowlist—never interpolate strings.
- **Cross-Site Scripting (XSS)**: Rely on context-aware output encoding (HTML, attribute, JS, URL). Avoid raw HTML sinks (`dangerouslySetInnerHTML`, `innerHTML`, unescaped templates); when rich HTML is required, sanitize with a maintained allowlist sanitizer. Deploy a strict Content Security Policy (CSP) as defense-in-depth.
- **Server-Side Request Forgery (SSRF)**: Never fetch arbitrary user-supplied URLs directly from internal networks. Allowlist schemes (`https`), hosts, and ports; resolve DNS and block loopback, link-local, RFC 1918, and cloud metadata IPs (`169.254.169.254`) before connecting; watch out for HTTP redirects and DNS rebinding.
- **Command & Template Injection**: Avoid shell invocation (`sh -c`, `shell=True`). Pass explicit argument arrays directly to executables. Never evaluate untrusted input in `eval`, `exec`, dynamic regexes (ReDoS), or server-side template engines.
- **Unsafe Deserialization & Path Traversal**: Do not deserialize untrusted binary/pickle/YAML/object graphs directly; use safe data formats (JSON) with schema validation. Canonicalize file paths and assert they stay within an intended root directory.

### Secrets & Cryptography
- **Never Hardcode Secrets**: Keep API keys, private keys, signing secrets, and passwords out of source code, git history, Docker layers, client bundles, and logs. If a secret is ever committed, treat it as compromised immediately—rotate and revoke it before rewriting history.
- **Secret Storage & Rotation**: Inject secrets from a dedicated secret manager or ephemeral workload identity (OIDC/IAM roles). Design rotation so two keys/secrets can overlap briefly (dual-key / kid-tagged verification) without causing outages. Document who can rotate and how fast revocation propagates.
- **Password Hashing**: Use a modern, memory-hard password hashing algorithm (e.g., Argon2id, or scrypt/bcrypt with appropriately tuned parameters) with a unique per-user salt. Never use fast hashes (SHA-256, MD5) or reversible encryption for passwords.
- **Transport & At-Rest Encryption**: Enforce TLS 1.2+ (prefer 1.3) with proper certificate validation (never disable verification in production). Use authenticated encryption (AEAD, e.g., AES-GCM, ChaCha20-Poly1305) for sensitive data at rest via vetted libraries—never invent custom cryptography or reuse nonces/IVs.

### Supply-Chain Security
- **Lockfiles & Reproducible Builds**: Always commit lockfiles and install deterministically in CI (e.g., `npm ci`, frozen lockfiles). Pin base images and CI actions to immutable digests/SHAs where feasible.
- **Dependency Auditing & SBOM**: Run automated dependency vulnerability scans in CI and generate an SBOM (Software Bill of Materials) for shipped artifacts so you can answer "are we affected?" immediately when a new CVE breaks.
- **Minimize Dependency Surface**: Audit necessity, maintenance status, install scripts, and transitive dependencies before adding a package. Watch for typosquatting and abandoned packages.
- **CVE Triage & Patching SLA**: Prioritize by *reachability and exploitability* (exposed network surface, known active exploitation, auth required?)—not raw CVSS score alone. Define clear patching SLAs by severity (e.g., critical actively exploited: immediate/24h; high: 7 days; medium: 30 days) and automate routine updates (e.g., Dependabot/Renovate).

### Runtime Defenses
- **Rate Limiting & Abuse Protection**: Protect auth endpoints, password resets, expensive queries, and file uploads with per-IP and per-account rate limits, payload size limits, and timeouts.
- **CSRF & CORS**: For cookie-authenticated state-changing requests, require CSRF protection (`SameSite` cookies plus anti-CSRF token or strict `Origin`/`Referer` checks). Configure CORS with explicit allowed origins—never reflect arbitrary `Origin` headers or combine `*` with credentials.
- **Security Headers & Network Isolation**: Set appropriate headers (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `frame-ancestors`/CSP). Keep databases, queues, and internal admin surfaces off the public internet.
- **Audit Logging**: Log security-relevant events (login successes/failures, privilege changes, key rotations, exports, admin actions) with actor, target, timestamp, and request ID. Never log passwords, tokens, session IDs, or raw sensitive PII.
- **Safe Error Messages**: Return generic, non-leaking errors to clients (no stack traces, SQL errors, internal paths, or user-existence oracle leaks on login/reset). Log detailed diagnostic context server-side only.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before writing security-sensitive code or shipping the design**:

1. **Present the security analysis** grounded in current-date CVE/advisory checks where applicable. Clearly highlight:
   - Core assets, trust boundaries, and top 3–5 concrete threats
   - Chosen mitigations and why simpler alternatives were rejected
   - Residual risks that remain intentionally accepted
   - Operational obligations (key rotation, patching SLA, monitoring/audit logs)
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—not yes/no confirmation:
   - What is the most valuable asset here, where are the trust boundaries, and what is the most likely attack path?
   - *Why* did we choose this auth/session model (e.g., opaque sessions vs. JWT) over the alternative, and how do you revoke access immediately if a token leaks?
   - How does this design prevent a malicious authenticated user from accessing another user's or tenant's object (IDOR)?
   - Which input validation or injection defense stops an attacker on the riskiest boundary (SQLi, XSS, SSRF, command injection, or deserialization)?
   - If a secret is accidentally committed or a critical CVE drops in a dependency tomorrow, what are the exact steps to contain, rotate/patch, and verify?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the threat model, chosen controls, trade-offs, and incident response steps in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help (such as trust-boundary diagrams, OAuth/PKCE sequences, or session vs. JWT trade-offs), follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the agreed security controls before editing files. Record significant decisions—threat model summary, accepted residual risks, secret rotation procedure, CVE patching SLAs, and next review date—in project documentation (for example, an ADR, `SECURITY.md`, or `explanation-to-human/` summary) so future maintainers know what invariants must not be broken.
