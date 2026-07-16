# Conventions and tradeoffs

Pragmatic agreements that preserve Clean Architecture without cargo-cult pain.

## Naming and consistency

Across modules, keep the same folder vocabulary (`domain`, `application`,
`infrastructure`, `presentation`) and the same dependency direction. Consistency
beats local cleverness for onboarding speed.

Prefer:

- `use_cases/` for application scenarios (handlers/commands also fine if consistent)
- `interfaces/` or `repositories/` for ports in domain
- `helpers` for scenario-bound helpers; `utils` for context-free pure functions

## Interfaces location

Default: ports that multiple layers need live in **domain**.
Application-only ports (idempotency store, clock, event bus) may live under
`application/ports/`.
Infrastructure-only contracts that never leave infra may stay in infrastructure.

## Entities / VOs / DTOs packaging

Starting with flat files is an OK simplification. Split into directories when the
module grows. Prefer directories early if you expect frequent moves between modules.

## Pydantic in domain

Strict CA forbids framework types in domain. In Python FastAPI codebases it is a
common deliberate tradeoff: Pydantic is treated like a stable modeling tool
(similar to dataclasses) for validation/serialization speed.

Still forbidden in domain/application:

- SQLAlchemy models/sessions
- httpx/aiohttp clients
- FastAPI `Request` / `Depends`
- Redis/TaskIQ objects

## Exceptions and HTTP status

Carrying HTTP status codes on application/domain exceptions is a **web pragmatism**:
developers know them; presentation can map 1:1. Purest alternative is internal
error codes + presentation mapper. Either is fine if consistent.

Always map to a single JSON error envelope at the edge.

## Utils generators / admin CRUD

Code generators that mix ORM + routers violate CA. Acceptable for throwaway admin
or prototyping surfaces. Keep them out of money paths and core domains.

## Intentional violations

If you must break a rule:

```python
# ARCH_VIOLATION: temporary bridge — commit before WB call until factory refactor (ticket-123)
```

Do not silent-pass. Prefer a tracked allowlist for AST/CI guards.

## Metrics naming (suggested)

- Prefix with product/service name
- Use Prometheus suffix conventions (`_total`, `_seconds`, `_inprogress`)
- Stable low-cardinality labels (`endpoint`, `task_type`, `status`)
- Register near the instrumentation site; avoid duplicate metric names across modules

## Security notes for CA services

Orthogonal to layering but required for production backends:

- asymmetric JWT (RS/ES) when multiple services verify tokens
- secrets not in images; encrypt third-party API keys at rest
- rate-limit auth endpoints at the reverse proxy
- Alembic as an explicit deploy step — never auto-migrate on every container start race
