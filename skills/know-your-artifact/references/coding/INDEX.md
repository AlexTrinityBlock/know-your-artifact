# Coding Reference Index

Select the guide that matches the current stage or component of the coding project.

| Stage / Component | Guide | When to Read |
| --- | --- | --- |
| Tech Stack Selection | [`tech-stack-selection/guide.md`](./tech-stack-selection/guide.md) | At project start or before introducing/replacing databases, middleware, vector stores, caches, CI/CD, or security infrastructure |
| Project Structure, Design Patterns & Architecture | [`design-patterns/guide.md`](./design-patterns/guide.md) | When choosing or refactoring project layouts (with cited language conventions), module boundaries, architectural styles, idiomatic patterns, state machines, concurrency models, or structural enforcement (`ls-lint`, boundary linters) |
| Database | [`database/guide.md`](./database/guide.md) | When designing schemas, writing queries/indexes, handling transactions/isolation, planning migrations, or defining backups/RPO/RTO |
| API Design | [`api-design/guide.md`](./api-design/guide.md) | When choosing protocols, defining contracts, versioning, pagination, error semantics, idempotency, or rate limits |
| Security | [`security/guide.md`](./security/guide.md) | When handling authN/authZ, user input, secrets, cryptography, third-party dependencies, CVEs, or runtime defenses |
| Testing & QA | [`testing-and-qa/guide.md`](./testing-and-qa/guide.md) | When designing test strategy, selecting test types, mocking dependencies, writing regression tests, or auditing coverage |
| CI/CD & Deployment | [`cicd-and-deployment/guide.md`](./cicd-and-deployment/guide.md) | When configuring pipelines, environments, rollout/rollback strategies, CI secrets/OIDC, IaC, or post-deploy verification |

## Teaching & Explanation Support

Whenever the human does not understand a technology, trade-off, license, security mechanism, or architectural concept encountered during coding work, read [`../explanation-to-human/guide.md`](../explanation-to-human/guide.md) for recommended methods to teach the human clearly—including generating lightweight visual/textual explainers under `<project-root>/explanation-to-human/`.
