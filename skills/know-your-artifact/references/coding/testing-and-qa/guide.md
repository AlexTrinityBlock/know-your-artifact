# Testing & QA Guide

> Read this guide before designing a test suite, adding or refactoring test infrastructure, fixing a non-trivial bug, or modifying critical behavior. Do **not** generate suites of speculative tests, delete failing tests, weaken assertions, or ship changes without agreed verification criteria until the human understands the testing trade-offs and passes the verification examination.

## 1. Core Principle: Risk-Based Confidence, Not Checkboxes

Tests exist to **prevent regressions and give fast, trustworthy feedback on real behavior**—not to hit an arbitrary coverage number or mirror every line of implementation. Every test has a carrying cost (runtime, flakiness, maintenance during refactors). Write tests where the cost of failure outweighs the cost of keeping the test healthy.

## 2. Required Coverage Checklist

Systematically walk through every area that applies to the project or change and ensure the human consciously agrees on what is tested—and **why** or **why not**:

### Testing Strategy & Test Pyramid
- **Unit Tests**: Fast, isolated tests for pure domain logic, calculations, state transitions, parsers, and tricky edge cases. Ideal for high branching complexity.
- **Integration Tests**: Verify real collaboration across boundaries (database queries, ORM mappings, migrations, serialization, HTTP middleware, auth checks, queue consumers). Prefer real ephemeral dependencies (e.g., containerized DB or in-memory equivalent that matches production semantics) over heavily mocked persistence layers.
- **Contract Tests**: Verify that API producers and consumers (services, SDKs, frontend/backend, webhooks) agree on request/response schemas, status codes, and error formats—preventing drift without running full E2E environments.
- **End-to-End (E2E) Tests**: Slow, high-fidelity tests reserved for a small number of critical user journeys (signup/login, core business transaction, billing/checkout). Do not duplicate every unit-level permutation in E2E.
- **Property-Based & Snapshot Testing Trade-offs**:
  - *Property-based testing* shines for invariants (round-trip encode/decode, idempotency, monotonicity, parser robustness) and uncovers edge cases humans miss, at the cost of extra setup and shrinking triage.
  - *Snapshot testing* helps catch unintended drift in small, stable outputs (serialized wire formats, generated configs), but becomes rubber-stamped noise when applied to large UI trees or volatile data.
- **Choosing the Shape**: Avoid the "ice-cream cone" (too many slow, brittle E2E tests and few fast tests) and avoid the "mock-heavy unit pyramid" (100% green units with broken real integrations).

### What to Test vs. What NOT to Test
- **Test**:
  - Public contracts, observable behavior, and side effects that matter to users or callers.
  - High-risk business invariants (money, permissions, tenant isolation, data integrity, concurrency/idempotency).
  - Non-trivial branching, state machines, and boundary conditions.
  - Serialization/deserialization and backward compatibility of persisted or wire formats.
- **Do NOT Test (or Minimize)**:
  - Private helper internals or exact internal call order when refactoring would break the test while behavior stays identical.
  - Trivial framework glue, getters/setters, or third-party library behavior already guaranteed upstream.
  - Brittle layout/styling minutiae or exact wording of non-contractual error strings.
  - False-confidence tests that assert mock return values you just hardcoded.

### Mocking Discipline (Fakes vs. Stubs vs. Mocks)
- **Stubs**: Return canned data for inputs. Useful for isolating a slow/external dependency you do not own (e.g., time, randomness, third-party HTTP APIs).
- **Fakes**: Working lightweight implementations (e.g., in-memory repository, local SMTP sink). Higher fidelity than stubs and survive refactors better.
- **Mocks**: Assert exact interactions (call counts, argument shapes). Reserve mocks strictly for *side-effect boundaries* you cannot otherwise observe (e.g., verifying a payment capture or email dispatch is called once).
- **Over-Mocking Traps**: Never mock the database driver to test SQL logic, never mock internal domain classes just to satisfy a unit-test label, and never verify ten internal method calls when one observable output assertion proves the behavior.

### Edge Cases & Negative Paths
- **Boundary Values**: Empty collections, zero, negative numbers, max lengths, Unicode/emoji, timezone/DST transitions, leap years, and floating-point precision (especially currency).
- **Failure & Rejection Paths**: Invalid/malformed inputs, missing required fields, unauthorized vs. forbidden access, duplicate requests/retries (idempotency), timeouts, partial failures, and downstream 4xx/5xx responses.
- **Cross-Tenant & Security Paths**: Verify that user/tenant A explicitly *cannot* read or mutate user/tenant B's resources, and verify rate-limit/lockout or sanitization behavior on untrusted boundaries.

### Determinism & Flake Control
- **Control Nondeterminism**: Inject or freeze clocks, seed PRNGs, generate isolated test data/IDs per test, and avoid relying on wall-clock `sleep` calls (poll/await explicit conditions with bounded timeouts).
- **Test Isolation**: Ensure tests do not share mutable global state, database rows, files, ports, or environment variables. Each test must pass whether run alone, in parallel, or in random order.
- **Quarantine & Root-Cause Policy**: Never normalize flaky tests by blindly adding retries or ignoring red builds. Investigate root causes (race conditions, shared state, leaking handles, external network calls); quarantine temporarily only with a tracked owner and removal deadline.

### Regression Tests for Bugs
- **Reproduce First**: For every bug fix, write a failing test that reproduces the exact user-visible symptom *before* applying the fix.
- **Fix & Lock In**: Confirm the test fails before the fix and passes after. Generalize carefully if the bug represents a class of failure (e.g., off-by-one, missing tenant filter) rather than only hardcoding one example.

### Coverage Limitations
- **What Coverage Measures**: Line/branch coverage only tells you which code *executed* during tests—not whether assertions were meaningful, whether edge cases were checked, or whether requirements were met.
- **Mutation Testing / Review Sanity**: High coverage with weak assertions (or snapshot-everything tests) creates dangerous false confidence. Review *what is asserted*, not just the percentage.
- **What Remains Untested**: Explicitly call out gaps that automated tests cannot cover cheaply (visual polish, production load characteristics, real third-party outages, manual UX flows) and decide whether manual QA, staging checks, or synthetic monitoring fills them.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before writing the test suite, deleting/weakening tests, or declaring verification complete**:

1. **Present the test plan** clearly before coding:
   - Risk map: which behaviors and failure modes carry the highest cost of breakage
   - Chosen test layers (unit / integration / contract / E2E / property / snapshot) and why
   - Boundary strategy: what uses real dependencies, fakes, stubs, or mocks
   - Explicitly excluded tests (what we are *not* testing and why)
   - Determinism controls and known coverage gaps
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—not yes/no confirmation:
   - *Why* is this behavior placed at its chosen test layer (e.g., integration instead of mocked unit, or unit instead of E2E), and what breaks if you move it up or down?
   - Which parts of the test suite would give *false confidence* if we over-mocked them or relied on line coverage alone?
   - Give a concrete example of an implementation-coupled test we should avoid here—and how to assert observable behavior instead.
   - What are the 2–3 most important negative paths or edge cases for this feature?
   - If a test starts flaking in CI tomorrow, how do you diagnose it instead of blindly retrying?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the test pyramid trade-offs, boundary/mocking choices, key edge cases, and coverage limits in their own words. Proceed only with the approved scope.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help (such as test pyramid trade-offs, fake vs. stub vs. mock comparisons, or why coverage ≠ confidence), follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the agreed verification plan before editing files. Record lasting testing conventions—expected test layers, ephemeral dependency setup, flake policy, regression-test rules, and explicit non-goals—in project documentation (for example, `CONTRIBUTING.md`, an ADR, or `explanation-to-human/` summary) so future changes preserve signal-to-noise ratio.
