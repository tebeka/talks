# Get Skilled: Enhancing Your Agentic Workflow with Skills

Code for the webinar, see [description.md](description.md) and [playbook.md](playbook.md) for the flow.

## Setup

You'll need Go, docker and duckdb.

```
make db-start   # Postgres in docker + load NYC taxi data (downloads the parquet file if missing)
```

## Layout

- `.claude/skills/lgtm/` - zero-code skill
- `.claude/skills/query-db/` - Go-backed skill, a self-contained Go module (`go.mod`, `taxi/` CLI, `Makefile` with `vet`, `build`, `install`)
- `.claude/settings.json` - empty, the starting point
- `.claude/settings-deny.json` - deny direct database access for the agent, copy over `settings.json` in the security section
- `db/` - schema (including the read-only `agent_ro` role) and seed
- `sql/` - demo queries

The `taxi` CLI is based on the code from the "CLI for Humans and AI" talk.

## License

[CC BY 4.0](LICENSE) © Miki Tebeka
