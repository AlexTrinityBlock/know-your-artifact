# Project Structure, Design Models & Patterns Guide

> Read this guide before choosing or refactoring a project layout, architectural boundaries, design patterns, abstraction layers, or concurrency/state flows. Do **not** scaffold directories, extract modules/services, create interfaces/factories, or rewrite core flows until the human understands the cited conventions, pattern trade-offs, and structural safeguards—and passes the verification examination.

## 1. Core Principles (Conservative by Default)

1. **Prefer established conventions over invention.** Do not invent bespoke folder hierarchies or custom architectural frameworks. Default to battle-tested, widely recognized project structures and idiomatic patterns for the target language and framework.
2. **Start with the problem, not the pattern.** Name the concrete coupling, change frequency, failure mode, or team bottleneck that a structure or pattern solves. If you cannot name it, do not add it.
3. **Compare against the simplest viable alternative**—usually a flat layout, a plain function, or a single module—and state the exact cost of indirection (extra files, cognitive load, harder debugging, slower onboarding).
4. **Prefer reversible boundaries.** Keep structures flat and predictable until real change drivers appear; splitting a clean module later is far cheaper than untangling premature layers or distributed services.
5. **Enforce what you adopt.** A folder convention or design pattern that lives only in documentation will rot under human and AI edits. Pair structural choices with concrete verification or enforcement.

## 2. Mandatory Evidence-Based Research (Use Current System Date)

Before proposing any project layout, architectural style, or design pattern, **search online as of the current system date** (delegating to a dedicated research subagent when available, or running web searches directly). Never rely solely on memory or hand-wave "best practices."

1. **Research Known Project Structures (with Citations)**
   - Look up official framework documentation, language style guides, and widely recognized community layouts for the target language/ecosystem (e.g., Go standard/flat package layouts & `internal/`, Python `src/` layout, Rust Cargo workspace/module conventions, TypeScript/Node/Next.js/NestJS conventions, Java/Spring, C#/.NET).
   - **Always present explicit citations to the human** (source title, author/organization, and URL) explaining *where* the recommended layout comes from, why it is considered standard for this language, and what alternatives exist.
2. **Research Idiomatic Design Patterns & Adherence Criteria**
   - Verify how the candidate design pattern is actually expressed in the target language (a classic Java GoF pattern can be unidiomatic or an anti-pattern in Go, Rust, Python, or functional TypeScript).
   - Check the pattern's required invariants, common misimplementations, and how teams verify that the pattern is genuinely adhered to rather than silently broken.
3. **Research Structural & Architectural Enforcement Tools**
   - Search for actively maintained tools that keep the chosen project structure and architectural boundaries intact as of the current date, covering:
     - **Directory & file-naming linters**: e.g., [`ls-lint`](https://ls-lint.org/) (fast, language-agnostic directory/filename convention linter), `eslint-plugin-check-file`, or equivalent CI checks.
     - **Dependency & layer boundary linters**: e.g., `dependency-cruiser`, `eslint-plugin-boundaries`, Biome/Nx module rules (JS/TS); `import-linter` or `tach` (Python); `ArchUnit` (Java/Kotlin); `NetArchTest` (C#); `depguard`, `go-arch-lint`, and `internal/` packages (Go); Cargo workspace & crate visibility rules (Rust).
     - **Compiler, type-system, and test guards**: visibility modifiers, sealed/discriminated union types, exhaustive checks, and architectural fitness tests.

## 3. Structural Enforcement & Pattern Adherence Plan

Before writing code, agree with the human on **how the project structure and chosen design patterns will stay healthy over time**:

- **Present concrete enforcement options** from your research (for example, configuring `ls-lint` for folder/filename conventions plus a boundary linter or language-native visibility rules to prevent forbidden cross-layer imports).
- **Invite the human to choose or propose an alternative**: Ask whether they want the recommended automated tooling, a lighter alternative (such as native visibility rules + pre-commit hook + PR checklist), or their own enforcement mechanism.
- **Verify effectiveness**: Explicitly confirm what each safeguard catches (e.g., misplaced files, wrong naming casing, circular dependencies, layer skipping, or pattern contract violations) and where it runs (local pre-commit, CI, or compiler).
- **Check pattern adherence**: For every adopted design pattern, define the concrete rule that proves it is actually being followed (e.g., domain layer imports no I/O packages; state transitions only happen through a single transition function; adapters wrap the third-party SDK so no caller imports it directly).

## 4. Required Coverage Checklist

Walk through every area that applies to the task and make the human explicitly confirm **why** each structure, model, or pattern is adopted—or intentionally rejected:

### Project Layout & Architectural Boundaries
- **Language-Idiomatic Project Structure**: Top-level directories, module/package ownership, test placement (colocated vs. mirrored `tests/`), shared code boundaries, and where a new feature or file belongs—backed by the cited references.
- **Modular Monolith vs. Microservices**: Compare deployment unit, network latency, distributed transactions, operational overhead, and team size. Default to a modular monolith with enforced internal boundaries unless independent scaling, fault isolation, polyglot needs, or organizational autonomy genuinely justify microservices.
- **Layered / Clean / Hexagonal Architecture**: Clarify where domain logic lives versus I/O (HTTP, DB, queues, external APIs). Evaluate whether full ports-and-adapters indirection pays for itself or if a conservative two- or three-layer split (`handler -> service/domain -> repository/query`) is clearer without ceremonial DTO mapping.
- **DDD Boundaries & Aggregates**: Identify bounded contexts, core vs. supporting domains, and true transactional invariants (aggregates). Keep aggregates small; avoid sprawling object graphs.

### Code-Level Design & Patterns
- **SOLID & Composition over Inheritance**: Group code by *reasons to change*, not arbitrary line counts. Prefer small composable functions, explicit dependencies, and flat interfaces over deep inheritance hierarchies or speculative abstractions.
- **Idiomatic Patterns (Earned vs. Premature)**: Justify each pattern by the concrete axis of variation it isolates, using the language's natural idioms:
  - *Strategy / Policy*: multiple interchangeable algorithms selected at runtime (not a single implementation behind an interface).
  - *Factory / Builder*: complex construction with invariants or conditional wiring (not wrapping a plain struct/object literal).
  - *Adapter / Facade*: isolating a volatile third-party API or ugly legacy boundary.
  - *Observer / Decorator / Command*: real extensibility, audit/undo trails, or cross-cutting composition—avoid when a direct function call or simple middleware pipeline is clearer.
- **State Machines**: Whenever an entity moves through discrete lifecycle states with illegal transitions (orders, payments, jobs, approvals), evaluate an explicit state transition table or state machine over scattered boolean flags (`isPaid`, `isCancelled`, `isRefunded`) that allow impossible states.

### Communication, Data Flow & Concurrency
- **Synchronous vs. Event-Driven**: Compare direct request/response calls (simpler control flow, immediate consistency, clear stack traces) against asynchronous events/queues (decoupling, load leveling, retries, dead-letter queues, eventual consistency, duplicate delivery, ordering hazards).
- **Concurrency & Data-Flow Models**: Choose the simplest safe model for the workload—sequential, worker pool, async/await I/O concurrency, actor/channel message passing, or batch/streaming pipeline. Cover shared mutable state hazards (race conditions, deadlocks), backpressure, cancellation/timeouts, and graceful shutdown.

## 5. Anti-Overengineering Checklist

Before introducing any directory layer, pattern, or abstraction, verify every item below. When in doubt, stay conservative and choose the simpler option:

- [ ] **No ungrounded bespoke layout**—the project structure follows a cited, recognized convention for the target language/framework (or any intentional deviation is explicitly justified).
- [ ] **No paper-only boundaries**—every critical folder rule or architectural boundary has an agreed enforcement mechanism (e.g., `ls-lint`, boundary linter, compiler/visibility rules, or a human-approved alternative).
- [ ] **No unidiomatic Cargo-Cult patterns**—patterns fit the target language's idioms and their invariants are actively verified.
- [ ] **No single-implementation interfaces** unless actively used for a real external I/O boundary (test double or swappable provider).
- [ ] **No premature microservices**—the problem cannot be solved by clear module boundaries inside one deployable unit.
- [ ] **No speculative generalization**—at least two concrete, *current* use cases exist before extracting a generic framework, base class, or plugin system.
- [ ] **No "pattern tax" on trivial CRUD**—straightforward create/read/update/delete flows do not need CQRS, event sourcing, mediators, or five-layer DTO mappers.
- [ ] **No hidden control flow**—callbacks, reflection, or event buses are not used where a direct, searchable function call would work.
- [ ] **No impossible states via booleans**—if 3+ booleans interact, a single status enum/union or state machine replaces them.
- [ ] **Readability over cleverness**—a new maintainer can trace the happy path and error path in one pass without jumping across six files.

## 6. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before writing, scaffolding, or refactoring code**:

1. **Present the researched proposal** clearly to the human:
   - **Project structure & citations**: Show the proposed directory tree, cite the exact official/community references it comes from, and explain what each folder owns.
   - **Design models & patterns**: Contrast each proposed pattern against the simplest viable alternative, explain how it is implemented idiomatically in this language, and state how adherence will be verified.
   - **Structural enforcement options**: Present researched tools (such as `ls-lint` and language-specific boundary linters) and explicitly ask the human to choose one or propose an alternative safeguard.
   - **What was intentionally kept simple or rejected**—and why.
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—never accept yes/no confirmation:
   - *Where* would you place a new feature, a shared helper, and an external API client in this project structure—and *why* according to the chosen convention?
   - *Why* does each adopted design pattern earn its complexity here instead of a plain module or direct function call, and what breaks if someone implements it halfway?
   - *How* will structural drift or boundary violations be caught (via `ls-lint`, boundary linting, visibility rules, or your chosen alternative), and what happens when someone violates a rule?
   - If a requirement changes next month (e.g., a new provider, a new state, a new consumer), what changes under the chosen design vs. the rejected alternative?
   - What happens on failure—partial execution, duplicate event delivery, invalid state transition, or concurrent mutation—and where is the single source of truth for the core business invariant?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the project layout, citations/rationale, pattern trade-offs, failure modes, and enforcement plan in their own words. Proceed only with the approved design.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help (e.g., directory ownership map, dependency flow diagram, or pattern walkthrough), follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 7. Recording Decisions

Once the human passes the examination, briefly confirm the agreed project structure, patterns, and enforcement rules before creating or modifying project files. When appropriate, record the finalized decisions—including the **cited project-structure references**, chosen patterns and invariants, enforcement configuration (`ls-lint` / boundary linter / alternative), rejected simpler or heavier alternatives, and revisit triggers—in project documentation such as an ADR or `explanation-to-human/` summary so future maintainers (human and AI) preserve the architecture.
