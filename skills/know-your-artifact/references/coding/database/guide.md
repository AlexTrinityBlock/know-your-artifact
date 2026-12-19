# Database Design, Performance & Operations Guide

> Read this guide before designing or changing database schemas, adding indexes, writing performance-sensitive queries or transactions, running migrations, or defining backup/recovery plans. Do **not** generate schema files, run migrations, alter production data, or modify query logic until the human understands the trade-offs and passes the verification examination.

## 1. Core Principles

1. **Model the invariants in the database, not just in application code.** Application bugs and concurrent requests will eventually violate assumptions that are not enforced by keys, uniqueness, foreign keys, and constraints.
2. **Design for read/write reality, not hypothetical scale.** Optimize for correctness first, then index and denormalize based on real query shapes, cardinality, and write amplification.
3. **Treat every schema change as a live-system operation.** Ask what locks, breaks old/new app instances during rollout, and cannot be rolled back before touching a migration file.

## 2. Required Coverage Checklist

Walk through every area that applies to the task and make the human explicitly confirm the trade-offs:

### Schema Design
- **Normalization vs. Intentional Denormalization**: Normalize by default (3NF) to prevent update anomalies and duplicate sources of truth. Denormalize *only* for a proven read bottleneck or historical snapshot requirement (e.g., freezing line-item price at order time), and explicitly state how duplicated data stays consistent—or whether staleness is intentional.
- **Keys & Identifiers**: Compare natural keys, auto-increment/sequence integers, and UUID/ULID/UUIDv7 across index locality (fragmentation), guessability/enumeration risk, distributed generation, storage size, and foreign-key width.
- **Constraints & Nullability**: Prefer `NOT NULL` unless absence has a distinct domain meaning. Enforce uniqueness (`UNIQUE`), referential integrity (`FOREIGN KEY`, with explicit `ON DELETE` behavior—never accidental cascades), and domain bounds (`CHECK`) at the database layer. Avoid EAV anti-patterns or dumping relational core fields into untyped JSON blobs without justification.

### Indexing & Query Performance
- **Index Design & Cardinality**: Match indexes to real `WHERE`, `JOIN`, and `ORDER BY` clauses. Respect composite index column order (equality before range, leftmost prefix). Understand when low cardinality makes a B-tree index wasteful (and when partial or specialized indexes—GIN, GiST, BRIN—fit better).
- **Write Amplification**: Every index speeds up reads at the cost of slower writes, larger storage, and higher vacuum/compaction overhead. Drop unused or redundant indexes.
- **N+1 Queries & Unbounded Reads**: Check loops that issue one query per row; batch with joins, `IN` clauses, or data loaders. Enforce pagination and column selection rather than unbounded `SELECT *`.
- **EXPLAIN Mindset**: Verify critical queries with `EXPLAIN` / `EXPLAIN ANALYZE` on realistic data volume and skew. Watch for sequential scans on large tables, bad row estimates, disk spills (sorts/hashes), and index-only vs. heap-fetch costs.

### Transactions, Concurrency & Reliability
- **Transactions & Isolation Levels**: Know which operations must succeed or fail atomically. Understand the engine's default isolation level (e.g., `READ COMMITTED` vs. `REPEATABLE READ` / `SERIALIZABLE`) and which anomalies remain possible (dirty reads, non-repeatable reads, phantom reads, write skew, lost updates).
- **Race Conditions & Locking**: Handle check-then-act races with atomic updates, `UNIQUE` constraints, optimistic locking (`version` column), or pessimistic locking (`SELECT ... FOR UPDATE`). Keep transactions short—never hold DB locks across network calls or user input.
- **Deadlocks**: Establish a consistent lock acquisition order across transactions; expect and retry transient deadlock/serialization failures safely.
- **Idempotency**: Ensure retried writes (queues, webhooks, client retries) do not double-charge or duplicate records—enforce via idempotency keys or natural unique constraints with conflict handling (`INSERT ... ON CONFLICT`).

### Migrations & Rollout Safety
- **Expand-and-Contract Pattern**: For breaking schema changes (renaming/splitting columns, changing types, adding `NOT NULL` on large tables), sequence safely:
  1. *Expand*: add the new nullable column/table; deploy code that writes both (and reads with fallback).
  2. *Backfill*: migrate existing rows in small batches with throttling.
  3. *Switch*: deploy code that reads/writes only the new shape.
  4. *Contract*: drop the old column/table in a later release after no running instance references it.
- **Destructive Changes & Lock Risk**: Flag `DROP COLUMN`, `DROP TABLE`, type rewrites, unconcurrent index builds, and table-rewriting defaults/constraints. Check whether the DB engine acquires an exclusive lock that stalls live traffic, and prefer online/concurrent DDL where supported.
- **Zero-Downtime vs. Maintenance Window**: Explicitly choose between an online expand-and-contract rollout and a scheduled maintenance window—justify the complexity vs. acceptable downtime.
- **Rollback Plan**: Verify whether a migration is reversible (`down` migration), whether data loss occurs on rollback, and how the *previous* application version behaves if deployed against the *new* schema.

### Backup, Restore & Disaster Recovery
- **RPO & RTO**: State the maximum acceptable data loss (**RPO**, e.g., 5 minutes vs. 24 hours) and maximum acceptable downtime (**RTO**).
- **Backup Strategy**: Cover automated logical vs. physical backups, point-in-time recovery (PITR), retention window, off-site/immutable copies, and encryption.
- **Restore Testing**: An untested backup is not a backup. Specify how and how often restores are verified in an isolated environment.

## 3. Strict Questioning, Teaching & Gatekeeping Workflow

Follow this loop strictly **before writing schemas, altering queries, or running migrations**:

1. **Present the database design / migration plan**, clearly covering:
   - Schema shape, keys, constraints, and nullability choices (plus any intentional denormalization)
   - Expected query paths, supporting indexes, and write-amplification trade-offs
   - Transaction boundaries, isolation/locking strategy, and idempotency guarantees
   - Migration sequence, lock risk, backward compatibility, and rollback plan
   - Backup/restore posture (RPO/RTO) if data criticality changes
2. **Conduct a moderately in-depth examination** in the language the human understands. Test real comprehension—never yes/no confirmation:
   - *Why* is this field normalized vs. denormalized (or nullable vs. `NOT NULL`), and what invariant breaks if the database constraint is missing?
   - Which query uses each proposed index, what happens as row count grows 100x, and what write cost does it add?
   - Walk through two concurrent requests hitting this write path at the same instant—can a lost update, duplicate record, write skew, or deadlock occur?
   - If this migration fails halfway or the new app version must be rolled back after deploy, what happens to live reads/writes and existing data?
   - What is your RPO/RTO here, and how do you know your backup actually restores cleanly?
3. **Evaluate the human's answers honestly**:
   - **Pass**: The human accurately explains the invariants, query/index trade-offs, concurrency hazards, and migration/rollback risks in their own words. Proceed only with the approved changes.
   - **Gap / Confusion**: Stop immediately. Do **not** proceed out of politeness.
     1. Assess the human's current familiarity level (beginner / intermediate / experienced in adjacent areas).
     2. Teach the missing concept clearly in their own language, without condescension.
     3. Whenever a visual or multi-page walkthrough will help, follow [`../../explanation-to-human/guide.md`](../../explanation-to-human/guide.md) to create lightweight explanations in `<project-root>/explanation-to-human/`.
     4. Re-examine the human on the previously missed concept with a fresh question.
     5. Repeat until understanding is genuinely verified.

## 4. Recording Decisions

Once the human passes the examination, briefly confirm the approved schema, index, transaction, and migration plan before editing files or executing migrations. Record non-obvious trade-offs (denormalization rationale, constraint choices, lock-mitigation steps, RPO/RTO targets, and restore-test cadence) in project documentation such as an ADR, migration note, or `explanation-to-human/` summary.
