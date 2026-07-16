# Layers and dependency rule

Distilled from Clean Architecture theory and a practical FastAPI module layout
(see also educational write-ups on domain/application/infrastructure/presentation).

## Dependency rule

Dependencies in **source code** point inward:

`presentation → application → domain ← infrastructure`

- **domain** depends on nothing from other layers (stdlib + typing only; optionally
  a stable modeling lib — see tradeoffs).
- **application** depends on domain only.
- **infrastructure** implements domain/application ports; may use SQLAlchemy, httpx, etc.
- **presentation** wires everything; may depend on application/domain (exceptions)
  and, at the composition root only, infrastructure implementations.

**Control flow** is different: request enters presentation → application →
(via ports) infrastructure → back out. Dependencies still point inward.

## What each layer contains

### Domain

| Component | Role |
|-----------|------|
| `entities/` | Aggregate roots / business objects with identity and behavior |
| `value_objects/` | Immutable validated values (Money, Sku, Ids) |
| `interfaces/` / `repositories/` | Ports: repository and gateway contracts (ABC/Protocol) |
| `dtos/` | Domain-owned transfer shapes for scenarios you control |
| `exceptions/` | Business failures (`NotFound`, `InsufficientStock`) |
| `events/` | Optional facts that already happened |
| `services/` | Rare domain services when logic does not fit an entity |

### Application

| Component | Role |
|-----------|------|
| `use_cases/` (or command/query handlers) | One scenario orchestration |
| `services/` | Reusable application logic over domain ports |
| `mappers/` | DTO ↔ entity |
| `ports/` | Extra ports that are application concerns (clock, idempotency store, event bus) |
| `dtos/` / `commands/` / `queries/` | Inputs/outputs of use cases |

### Infrastructure

Concrete adapters: SQLAlchemy models + repos, Redis, gRPC/HTTP clients,
TaskIQ registration, S3, external API **schemas you do not own**.

### Presentation

FastAPI routers, request/response schemas, middlewares, `dependencies/`
(composition root). Keep routers thin.

## Module layout example

```
products/
├── domain/
│   ├── entities/
│   ├── interfaces/
│   ├── exceptions/
│   └── dtos/
├── application/
│   ├── use_cases/
│   ├── services/
│   └── mappers/
├── infrastructure/
│   ├── models/
│   ├── repositories/
│   └── clients/
├── presentation/
│   ├── api/
│   ├── schemas/
│   └── dependencies/
└── tests/
```

Shared technical modules (`core/`, `db/`) are fine **outside** feature slices as
long as feature domain/application do not import infra libs from them directly.

## Three levels of DTOs (do not break the dependency rule)

1. **domain/application** — shapes you own for business scenarios.
2. **infrastructure** — shapes owned by an external API (map inward to domain DTOs/entities).
3. **presentation** — HTTP form/body schemas that convert to primitives/commands
   before entering a use case; do not leak into domain.

## Testing pyramid aligned with layers

| Kind | Scope |
|------|-------|
| Unit | Domain entities/VOs/services — pure Python |
| Functional | Use cases with fakes implementing ports |
| Integration | Repos / real Postgres (testcontainers) |
| Contract | FastAPI TestClient against schemas |
| E2E | Critical paths only |

Provide fakes/stubs that implement domain interfaces — do not mock ORM internals
in unit tests of use cases.
