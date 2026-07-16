# Agent checklist

Copy and tick while implementing or reviewing.

## Scope

- [ ] Classified as new / extend / bugfix; matched strictness
- [ ] No drive-by rewrite of unrelated modules

## Layers

- [ ] New business logic is not in the router
- [ ] domain/application have no sqlalchemy/httpx/redis/taskiq imports
- [ ] Infrastructure implements ports; presentation only wires them
- [ ] External API schemas live in infrastructure and are mapped inward

## Transactions / I/O

- [ ] No external await inside an open DB transaction
- [ ] Flow is READ → close → I/O → WRITE (or factory equivalent)
- [ ] Repositories flush only; commit at UoW/HTTP/sync boundary
- [ ] Timeouts appropriate for workload role

## Background / sync

- [ ] Leaves idempotent under redelivery **and** concurrency
- [ ] Natural key has unique constraint + upsert where needed
- [ ] Retries/backoff not reinvented ad hoc
- [ ] Cancel/heartbeat considered for long leaves

## Boundaries

- [ ] Did not invent a microservice for a co-deployed module
- [ ] import-linter (or equivalent) still green / baseline only shrunk intentionally
- [ ] Shared engine vs host adapters split correctly

## Observability / safety

- [ ] correlation/request id present
- [ ] structured log fields on the hot path
- [ ] metrics for new endpoint or task type
- [ ] timeout + retry on outbound gRPC/HTTP
- [ ] idempotency for money / mutating external writes

## Tests

- [ ] Unit coverage for new domain behavior
- [ ] Use case happy path + one edge case
- [ ] Integration test if touching repo transaction boundaries or DAG recovery

## Explicit debt

- [ ] Any ARCH_VIOLATION commented with reason
- [ ] Allowlist/TODO linked if CI baseline updated
