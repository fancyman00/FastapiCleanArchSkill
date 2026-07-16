# Boundaries and lint

Honest modular monolith + enforceable contracts.

## Module vs microservice

If processes share:

- one Docker image / codebase
- one database and repositories
- bidirectional Python imports

…then you have a **module** (possibly with separate worker processes), not a
network service boundary. Process isolation (separate TaskIQ workers, Redis DB
indexes) is still valuable for load and blast radius — do not confuse it with
service ownership.

Avoid inventing gRPC between packages that must share a transaction/session model
unless you are ready to split data ownership for real.

## Shared libraries

Put **generic** engines (DAG runner, gRPC retry helper, metrics helpers) in a
shared package. Keep in the host service:

- business task definitions
- ORM models + Alembic migrations
- Sentry/composition wiring adapters

Config for shared libs should be injected (`Settings` object), not imported from
a host `src.core.config`.

## import-linter (or equivalent)

Recommended contracts:

| Contract | Intent |
|----------|--------|
| No infra libs in `domain` / `application` | Forbid sqlalchemy/httpx/redis/taskiq imports |
| Layer direction inside a module | application must not import its own infrastructure (except via ports) |
| Worker/ETL package boundary | Business features must not import worker package directly; only wiring layer may |

Use **baseline** `ignore_imports` for known debt. New violations fail CI.
Shrink the ignore list deliberately — never disable the linter to silence debt.

`direct-only` / allow transitive imports through infrastructure is a practical
default: domain may transitively touch infra via implemented ports wired at the edge.

## Cross-service HTTP/gRPC

When you do have real services:

- timeout on every call (default seconds, not minutes unless justified)
- retry with exponential backoff for transient failures
- correlation-id in metadata
- duration metrics
- never hold a DB transaction open across the call

## Auth / gateway ownership

Prefer a single canonical client/gateway for an external vendor API.
Avoid duplicating HTTP adapters across services unless the boundary is intentional
and documented (e.g. auth owns two methods; main owns the full gateway).
