# Design Models & Patterns Guide

> Read this guide before choosing or refactoring architectural boundaries, introducing design patterns, adding abstraction layers, or designing concurrency and state flows. Do **not** scaffold modules, extract services, create interfaces/factories, or rewrite core flows until the human understands the trade-offs and passes the verification examination.

## 1. Core Principles (Before Picking Any Pattern)

1. **Start with the problem, not the pattern.** Name the concrete coupling, change frequency, failure mode, or team bottleneck that a pattern solves. If you cannot name it, you do not need the pattern.
2. **Compare the pattern against the simplest alternative**—usually a plain function, a single module, or direct code—and state the exact cost of indirection (extra files, mental overhead, harder debugging, slower onboarding).
3. **Prefer reversible boundaries.** Extract interfaces, services, or event buses only after real change drivers appear; it is far cheaper to split a well-structured module than to merge prematurely split distributed services.

## 2. Required Coverage Checklist

Walk through every area that applies to the task and make the human explicitly confirm **why** a model or pattern is adopted—or intentionally rejected:

### System Topology & Architectural Boundaries
- **Modular Monolith vs. Microservices**: Compare deployment unit, network latency, distributed transactions, operational overhead (service discovery, tracing, separate CI/CD), and team size. Default to a modular monolith with enforced internal boundaries unless independent scaling, fault isolation, polyglot requirements, or organizational autonomy genuinely justify microservices.
- **Layered / Clean / Hexagonal Architecture**: Clarify where domain logic lives versus I/O (HTTP, DB, queues, external APIs). Evaluate whether full ports-and-adapters indirection pays for itself or if a lightweight two- or three-layer split (`handler -> service/domain -> repository/query`) keeps the codebase easier to navigate without ceremonial DTO mapping at every boundary.
- **DDD Boundaries & Aggregates**: Identify bounded contexts (where the same word means different things), core vs. supporting domains, and true invariants that must be transactionally consistent (aggregates). Keep aggregates small; enforce cross-aggregate consistency via explicit domain logic or eventual consistency rather than sprawling object graphs.

### Code-Level Design & Patterns
- **SOLID & Composition over Inheritance**: Apply Single Responsibility around *reasons to change*, not arbitrary line counts. Prefer small composable functions, explicit dependencies, and flat interfaces over deep inheritance hierarchies, fragile base classes, or speculative abstractions.
- **GoF Patterns (Earned vs. Premature)**: Justify each pattern by the concrete axis of variation it isolates:
  - *Strategy / Policy*: multiple interchangeable algorithms selected at runtime (not a single implementation behind an interface).
  - *Factory / Builder*: complex construction with invariants or conditional wiring (not wrapping a plain struct/object literal).
  - *Adapter / Facade*: isolating a volatile third-party API or ugly legacy boundary.
  - *Observer / Decorator / Command*: real extensibility, undo/audit trails, or cross-cutting composition—avoid when a direct function call or simple middleware pipeline is clearer.
- **State Machines**: Whenever an entity moves through discrete lifecycle states with illegal transitions (e.g., orders, payments, jobs, approvals), evaluate an explicit state transition table or state machine over scattered boolean flags (`isPaid`, `isCancelled`, `isRefunded`) that allow impossible states.

### Communication, Data Flow & Concurrency
- **Synchronous vs. Event-Driven**: Compare direct request/response calls (simpler control flow, immediate consistency, trivial stack traces) against asynchronous events/queues (decoupling, load leveling, retries, dead-letter queues, eventual consistency, duplicate delivery, harder debugging and ordering guarantees).
- **Concurrency & Data-Flow Models**: Choose the simplest safe model for the workload—sequential, thread/worker pool, async/await I/O concurrency, actor/channel message passing, or batch/streaming pipeline. Explicitly cover shared mutable state hazards (race conditions, deadlocks), backpressure, cancellation/timeouts, and graceful shutdown.

## 3. Anti-Overengineering Checklist

Before introducing any pattern or layer, verify every item below. When in doubt, pick the simple function or module:

- [ ] **No single-implementation interfaces** unless actively used for a real external I/O boundary (test double or swappable provider).
- [ ] **No premature microservices**—the problem cannot be solved by clear module boundaries inside one deployable unit.
- [ ] **No speculative generalization**—at least two concrete, *current* use cases exist before extracting a generic framework, base class, or plugin system.
- [ ] **No "pattern tax" on trivial CRUD**—straightforward create/read/update/delete flows do not need CQRS, event sourcing, mediators, or five-layer DTO mappers.
- [ ] **No hidden control flow**—callbacks, reflection, or event buses are not used where a direct, searchable function call would work.
- [ ] **No impossible states via booleans**—if 3+ booleans interact, a single status enum/union or state machine replaces them.
- [ ] **Readability over cleverness**—a new maintainer can trace the happy path and error path in one pass without jumping across six files.

## 4. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before writing, scaffolding, or refactoring code**:

1. **Present the design comparison** for the task, explicitly contrasting the proposed model/pattern against the simplest viable alternative:
   - What concrete problem or change driver it solves
   - Key trade-offs, failure modes, and debugging cost
   - What was intentionally kept simple or rejected—and why
   - How boundaries, invariants, and concurrency hazards are handled
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—never yes/no confirmation:
   - *Why* does this boundary or pattern earn its complexity here instead of a plain module or direct function call?
   - If a requirement changes next month (e.g., a new provider, a new state, a new consumer), what breaks or changes under the chosen design vs. the rejected alternative?
   - What happens on failure—partial execution, duplicate event delivery, invalid state transition, or concurrent mutation?
   - Where is the single source of truth for the core business invariant, and what prevents someone from bypassing it?
   - Which piece of this design would you delete or simplify first if it turned out to be unnecessary?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the reasoning, trade-offs, and failure modes in their own words. Proceed only with the approved design.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help, follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 5. Recording Decisions

Once the human passes the examination, briefly confirm the agreed architecture and patterns before creating or modifying project files. When appropriate, record the finalized decisions (context, chosen model, rejected simpler/heavier alternatives, core invariants, and revisit triggers) in project documentation such as an ADR or `explanation-to-human/` summary so future maintainers know why each boundary exists.
