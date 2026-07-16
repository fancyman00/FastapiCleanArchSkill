# Background tasks and durable DAG

Principles for TaskIQ (or similar) under Clean Architecture — without forcing Temporal.

## Anchor principle

> A long-running workflow is a **persistent finite-state machine in Postgres**.
> Workers are disposable. Nothing important lives only in a Python process stack
> or only in Redis.

Business node logic should depend on ports (`ITaskDefinition`, enqueuer, repo,
metrics, cancel signal) — not on broker internals.

## Prefer port/adapters over framework leakage

- Register `@broker.task` in infrastructure.
- Use cases enqueue via an interface.
- DAG runner / recovery / retry policy live behind a shared engine package when
  reusable; **business definitions** stay in the host service.
- DB table ownership (`tasks`) stays with the service that owns migrations.

## Substrate hardening (before buying Temporal)

1. **Durable delivery** — broker with ack + redelivery (e.g. Redis Streams consumer groups), not fire-and-forget list queues alone.
2. **Unified retry/DLQ** — exponential backoff, max attempts, terminal permanent failure + alert. Distinguish transient vs permanent errors. Kill per-file ad-hoc retry loops.
3. **Resume, don't only poll** — idempotent status transitions; startup reconciler for READY nodes.
4. **One durable scheduler** with leader election — avoid “run everything on every boot”.
5. **Backpressure** — per-tenant / per-API-key concurrency limits.
6. **Compensation seam** — optional `on_compensate` on definitions (noop by default).

## When Temporal (or similar) is justified

Keep TaskIQ/Postgres if you can get ~90% durability guarantees with the list above.
Revisit Temporal when you truly need:

- multi-hour/day deterministic replay
- compensation sagas as the normal path
- strict workflow versioning while runs are in flight
- heavy human-in-the-loop waits

If the engine is behind a port, swapping later does not rewrite business leaves.

## Idempotency checklist for LEAF tasks

On redelivery, `execute()` runs again with the same payload. Safety depends on
what the leaf writes:

| Pattern | Safe? |
|---------|-------|
| Upsert / `ON CONFLICT` by natural key | Yes |
| Replace-set by parent id | Usually yes |
| Pure GET external + upsert local | Yes |
| read-then-create without unique index | **No** (race under concurrency) |
| Enqueue child jobs without stable dedupe key | **No** (duplicate work) |
| Non-idempotent external POST (“add budget”) | **No** — needs idempotency key / dedupe store |

Rule learned the hard way: idempotency must hold **under concurrency**, not only
sequential retry. Unique index is the arbitrator.

## What not to shove into the DAG engine

Periodic fire-and-forget control loops (cheap cron checks without progress trees)
can stay scheduled tasks until they become multi-step compensatable workflows.

## What not to adopt by default

- Kafka as a **work queue** (event log semantics ≠ ack/visibility/cancel/ETA queue).
- Splitting co-deployed workers that share DB/session/repos into gRPC microservices
  “for architecture” — that creates a distributed monolith without ownership wins.
