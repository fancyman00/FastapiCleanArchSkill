# FastapiCleanArchSkill

Portable **Agent Skill** for Clean Architecture on Python / FastAPI backends.

Works with the [Agent Skills](https://agentskills.io) open standard — install once,
use in **Claude Code**, **Cursor**, and **Codex CLI**.

## What it teaches agents

- Dependency rule and feature-slice layer layout (`domain` / `application` / `infrastructure` / `presentation`)
- Evolutionary policy (new code strict; bugfixes minimal)
- **Iron rule:** no external I/O inside an open DB transaction
- Flush-only repositories + short READ → I/O → WRITE phases
- Durable background DAG principles (TaskIQ/Postgres) without defaulting to Temporal
- Modular-monolith honesty + import-linter style contracts
- Pragmatic tradeoffs (Pydantic in domain, etc.) with eyes open

Theory aligns with classic Clean / Hexagonal / Onion ideas and common FastAPI
teaching layouts. Production rules distill hard failures seen under Postgres
`idle_in_transaction_session_timeout`, PgBouncer, long external API syncs, and
worker redelivery races.

## Layout

```
skills/fastapi-clean-arch/
├── SKILL.md                 # loaded by the agent
└── references/              # progressive disclosure
    ├── layers-and-dependency-rule.md
    ├── transaction-io.md
    ├── background-tasks.md
    ├── boundaries-and-lint.md
    ├── conventions-and-tradeoffs.md
    └── checklist.md
```

## Install

### Claude Code

```bash
# project-level
mkdir -p .claude/skills
cp -R skills/fastapi-clean-arch .claude/skills/

# or user-level
mkdir -p ~/.claude/skills
cp -R skills/fastapi-clean-arch ~/.claude/skills/
```

### Cursor

Cursor discovers Agent Skills from `.cursor/skills/`, `.claude/skills/`, and
`.agents/skills/` (project or user). Example:

```bash
mkdir -p .cursor/skills
cp -R skills/fastapi-clean-arch .cursor/skills/
```

Or: **Cursor Settings → Rules / Skills** and point at this folder.

### Codex CLI

```bash
mkdir -p .agents/skills
cp -R skills/fastapi-clean-arch .agents/skills/
```

User-level: `~/.agents/skills/fastapi-clean-arch`.

### Any agent / API

Attach `SKILL.md` to the system prompt. Let the model open `references/*` on demand.

## When the agent should use it

Triggers: new FastAPI module, repository/use-case design, sync/worker jobs,
SQLAlchemy transaction debates, gRPC client wrappers, “is this Clean Architecture?”,
code review of layering.

## Non-goals

- Not a full project template / cookiecutter
- Not a dump of a private product codebase
- Does not require CQRS/Outbox/Domain Events on every PR

## License

MIT — see [LICENSE](LICENSE).

## Author

[fancyman00](https://github.com/fancyman00)
