---
name: fastapi-clean-arch
description: >
  Clean Architecture for Python FastAPI backends: dependency rule, layer layout,
  repository/UoW boundaries, I/O-outside-transaction invariant, flush-only repos,
  durable DAG/background tasks, modular-monolith boundaries, import-linter.
  Use when creating or reviewing backend modules, use cases, repositories,
  sync/workers, gRPC clients, or layering debates in FastAPI/SQLAlchemy projects.
license: MIT
metadata:
  author: fancyman00
  version: "1.0.0"
  compatibility: Claude Code, Cursor, Codex CLI, Agent Skills open standard
---

# FastAPI Clean Architecture (production-hardened)

Portable skill for coding agents. Distills Clean Architecture theory + layout
conventions and **production lessons** from a multi-service FastAPI SaaS
(async SQLAlchemy, TaskIQ, Redis, Postgres/PgBouncer, gRPC).

Progressive disclosure — read references only when needed:
- [layers-and-dependency-rule.md](references/layers-and-dependency-rule.md)
- [transaction-io.md](references/transaction-io.md)
- [background-tasks.md](references/background-tasks.md)
- [boundaries-and-lint.md](references/boundaries-and-lint.md)
- [conventions-and-tradeoffs.md](references/conventions-and-tradeoffs.md)
- [checklist.md](references/checklist.md)

---

## 0. Application policy (read first)

Architecture is a **vector**, not a rewrite mandate.

| Situation | Strictness |
|-----------|------------|
| **New module / greenfield feature** | Full CA: layers, ports, short transactions, observability |
| **Extend existing module** | Match local module style; nudge toward CA where cheap |
| **Bugfix in old code** | Minimal change. No “purity refactor” without an explicit plan |

Evolutionary rule: each new feature slightly cleaner than the last. Large rewrites
only with an agreed plan.

Ideal patterns (CQRS, Outbox, Domain Events everywhere) are **optional** unless
the module already uses them or a plan requires them. Do not force them into
legacy modules “for cleanliness.”

---

## 1. Layers and dependency rule

```
presentation → application → domain ← infrastructure
```

| Layer | Owns | Must NOT |
|-------|------|----------|
| **domain** | entities, value objects, interfaces/ports, domain exceptions, domain DTOs | import FastAPI, SQLAlchemy, httpx, Redis, TaskIQ |
| **application** | use cases / handlers, app services, mappers, app ports | import infrastructure libs or presentation |
| **infrastructure** | SQLAlchemy repos/models, HTTP/gRPC/S3 clients, TaskIQ wiring | define business rules |
| **presentation** | routers, Pydantic API schemas, DI composition root | contain business logic |

**Control flow** starts outside and goes in, then out. **Source dependencies**
always point inward. Infrastructure implements domain/application ports.

Module skeleton (feature slice):

```
{module}/
├── domain/          # entities, interfaces, exceptions, dtos
├── application/     # use_cases, services, mappers
├── infrastructure/  # models, repositories, clients, tasks
├── presentation/    # api, schemas, dependencies
└── tests/
```

Details + DTO placement rules → [layers-and-dependency-rule.md](references/layers-and-dependency-rule.md).

---

## 2. Iron rule: no external I/O inside an open DB transaction

> At any `await` to an external system (HTTP API, LLM, gRPC, S3, email),
> there must be **no open DB session/transaction**.

Flow:

```
READ (short session) → commit/close
I/O  (no session)
WRITE (short session) → commit/close
```

Why: Postgres `idle_in_transaction_session_timeout` (often ~120s) kills backends
when a transaction sits idle during long external calls → `connection is closed`.

Two legitimate implementations:
1. **Factory** — `session_factory` + repo factories; each READ/WRITE phase gets its own short session.
2. **Commit boundaries** — bound repos that only `flush`; `commit_shared_sessions(...)` **before** long I/O.

**Repositories are flush-only.** `commit` belongs to UoW / HTTP `get_db` / explicit sync phase — never inside `*/repositories/*.py`.

Details → [transaction-io.md](references/transaction-io.md).

---

## 3. Presentation (FastAPI)

- Router is thin: parse → Depends(use case) → await → map domain exceptions to HTTP.
- API schemas (Pydantic) stay in presentation; no business rules.
- Composition root lives in `presentation/dependencies/` (wire session, repos, ports).
- Prefer one structured error envelope (`code`, `message`, `request_id`).

---

## 4. Background work and durable DAG

- Prefer a **port/adapter** over queue framework leakage into use cases.
- Treat long workflows as a **persistent state machine in Postgres**; workers are disposable.
- LEAF tasks must be **idempotent under redelivery and concurrency**:
  - natural unique key in DB + `INSERT ... ON CONFLICT` (upsert)
  - never rely on read-then-create alone
- Unified retry/backoff/DLQ at middleware — not ad-hoc loops per task.
- Prefer hardening TaskIQ/Postgres/Redis over adopting Temporal unless you need
  multi-hour deterministic replay, heavy sagas, or human-in-the-loop workflows.

Details → [background-tasks.md](references/background-tasks.md).

---

## 5. Boundaries: modular monolith honesty

- Co-deployed workers sharing one codebase/DB are a **module**, not a remote microservice.
- Enforce boundaries with **import-linter** (forbid infra libs in domain/application;
  forbid business modules importing worker packages directly).
- Baseline known debt in `ignore_imports`; shrink the list over time — do not delete
  enforcement because of debt.
- Shared generic engines (DAG runner, gRPC helpers) belong in a shared package;
  business `definitions/` and DB ownership stay in the host service.

Details → [boundaries-and-lint.md](references/boundaries-and-lint.md).

---

## 6. Observability and resilience (minimum for new code)

- `request_id` / correlation-id through HTTP → gRPC → workers.
- Structured JSON logs with stable fields.
- Prometheus metrics with a consistent prefix and suffix convention.
- gRPC/HTTP clients: timeout + exponential backoff retry + metrics.
- DB timeouts by workload role (HTTP fail-fast; long sync workers longer `statement_timeout`; always keep I/O outside transactions).
- Idempotency required for money / mutating external writes / TaskIQ leaves that mutate.

---

## 7. Pragmatic tradeoffs (allowed with eyes open)

Documented compromises that keep delivery speed without gutting CA:

- Pydantic models in domain (stable dependency, like dataclasses) — OK if no DB/HTTP leaks.
- Interfaces primarily in `domain/interfaces` — OK; app-only ports may live in application.
- External API schemas live in **infrastructure** (you don't own their shape).
- HTTP status on domain exceptions — pragmatic for web apps if mapped consistently.
- Generators/CRUD helpers outside CA — OK for throwaway admin surfaces; keep them out of core domains.

When violating a rule intentionally: `# ARCH_VIOLATION: <reason>`.

Details → [conventions-and-tradeoffs.md](references/conventions-and-tradeoffs.md).

---

## 8. Agent workflow

1. Classify work: new / extend / bugfix → pick strictness from §0.
2. Place code in the correct layer; wire only at presentation/dependencies.
3. If any external I/O exists — verify §2 (READ → I/O → WRITE).
4. Repos: flush only; commit at boundary.
5. Leaves/workers: idempotent upserts + unique constraints.
6. Add/adjust tests: unit for domain, at least one happy-path + one edge for the use case.
7. Run checklist → [checklist.md](references/checklist.md).

**Do not** propose Kafka for a work queue, Temporal by default, or splitting a shared-DB
worker into gRPC “microservices” without a clear ownership boundary and plan.
