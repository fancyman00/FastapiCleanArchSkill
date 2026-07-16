# Transactions and external I/O

Production-hardened invariant for async SQLAlchemy + Postgres (often behind PgBouncer
transaction pooling).

## Iron invariant

> While awaiting external I/O (HTTP API, LLM, gRPC, S3, SMTP…),
> **no DB transaction may be open**.

Bad:

```text
async with session.begin():
    rows = await repo.load(...)
    data = await external_api.fetch(...)   # holds idle transaction
    await repo.save(...)
```

Good:

```text
# READ phase
async with short_session() as session:
    rows = await repo.load(...)
    await session.commit()

# I/O — no session
data = await external_api.fetch(...)

# WRITE phase
async with short_session() as session:
    await repo.save(...)
    await session.commit()
```

Multiple READ→I/O→WRITE cycles per batch/page are fine.

## Why it fails in production

- Postgres `idle_in_transaction_session_timeout` (commonly 120s) terminates backends
  that sit idle inside a transaction.
- External APIs often take minutes (pagination, rate limits).
- Next SQL/`commit` then raises `connection is closed` / similar asyncpg errors.
- PgBouncer transaction pooling makes long-held server connections especially costly.

## Flush-only repositories

| Layer | Responsibility |
|-------|----------------|
| Repository | `add` / `execute` / `flush` — **never** `commit` |
| Use case / UoW / HTTP session dependency | `commit` at operation boundary |
| Sync / DAG phase | short session → flush in repos → explicit commit / UoW |

Enforce with CI (AST/grep): fail if `await self._session.commit()` appears under
`*/infrastructure/repositories/*.py`.

## Two legitimate patterns

### A. Factory (preferred for new heavy sync / control loops)

Inject `session_factory`, `*_repo_factory(session)`, optional `uow_factory`.
Each READ/WRITE opens a short-lived session. External I/O uses only in-memory DTOs
and ports — no factory calls mid-flight.

### B. Commit boundaries (legacy bound repos)

When repositories already share one session and only flush:

1. Do DB work.
2. `await commit_shared_sessions(repo_a, repo_b, ...)` **before** long I/O.
3. After I/O, open a new session or continue carefully with fresh operations.

## Anti-patterns

- `async with UnitOfWork():` wrapping `await gateway.*` / LLM / S3.
- One long-lived `AsyncSession` across an entire sync job with external calls in the middle.
- Hiding timeout/`connection is closed` with bare `except: pass`.
- Repository self-commit that masks missing commits at the HTTP boundary.

## DB timeout policy (by workload)

Apply timeouts by role, not one global value:

| Workload | `statement_timeout` | `lock_timeout` |
|----------|---------------------|----------------|
| HTTP API | ~30s | ~3s |
| Short workers / schedulers | ~60s | ~5s |
| Long sync workers (DB phases only) | up to ~15min | ~5s |
| Alembic | explicit per migration | explicit per migration |

Still keep external I/O outside transactions. Prefer `CREATE INDEX CONCURRENTLY`
and chunked backfills for large migrations.

## Idempotency under concurrency

If a create path must be safe under worker redelivery **and** parallel workers:

1. DB unique constraint on the natural key.
2. `INSERT ... ON CONFLICT` upsert (or equivalent).

Application-level read-then-create alone leaves a race window regardless of queue ack semantics.
