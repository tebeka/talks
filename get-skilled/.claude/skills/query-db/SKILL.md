---
name: query-db
description: Use when answering questions about NYC taxi trips, fares, tips, payments or vendors, or anything that needs data from the taxi database.
allowed-tools: Bash(go -C .claude/skills/query-db run ./taxi:*), Write(/tmp/taxi/**)
---

# Taxi Database

Query the taxi database with `go -C .claude/skills/query-db run ./taxi` (run from the project root).
`-C` runs it inside the skill directory, so always pass absolute file paths.
The database is read only. Do not try to change data.

## Workflow

1. List tables: `go -C .claude/skills/query-db run ./taxi -format json schema`
2. List the columns of a table: `go -C .claude/skills/query-db run ./taxi -format json schema trips`
3. Write a single PostgreSQL `SELECT` statement to a file under `/tmp/taxi/`.
4. Run it: `go -C .claude/skills/query-db run ./taxi -format json query -limit 20 /tmp/taxi/q.sql`

## Notes

- `trips` holds about 4M rows for May 2026. Aggregate in SQL, don't fetch raw rows.
- `vendor`, `rate_code`, `payment_type` and `store_and_fwd` are lookup tables, join them to show names instead of ids.
- Output is JSON lines, the last line is `{"_meta": ...}`. If `truncated` is true, refine the query instead of raising `-limit`.
- Errors are JSON on stderr and may contain a `hint`. Follow it.
- Queries time out after 5 seconds.
