# Playbook (60 min)

## Pre

- Nuke ~/.claude
- Run claude & login

## 0-5: Hook

- N > 2 rule: pasting the same instruction for the 3rd time? Write a skill.
- Show the paragraph I keep pasting:

    ```
    Commit the changes. Before committing, run typos on the changed files
    and fix any spelling mistakes. Stage only the files related to the change.
    Use conventional commits: <type>(<scope>): <summary>, where type is one of
    feat, fix, docs, refactor, test or chore. Write the summary in imperative
    mood, lower case, no period, at most 72 characters. In the body explain
    why, not what. Don't add a Co-Authored-By line or mention yourself in the
    message. Merge the latest main, if there are conflicts stop and ask me.
    Push the branch and open a PR with gh, title and body from the commit.
    Don't merge the PR.
    ```

## 5-13: When to Skill

| What                        | Where                       | Loaded                                        |
|-----------------------------|-----------------------------|-----------------------------------------------|
| One-off ask                 | Prompt                      | Now                                           |
| Always true for the project | CLAUDE.md / AGENTS.md       | Every session, all of it                      |
| Procedure needed sometimes  | Skill (`SKILL.md`)          | `name` + `description` always, body on demand |
| Needs code, creds or state  | Skill + executable (or MCP) | Executable is *run*, not read                 |

- Why not put everything in CLAUDE.md?
    - The context window is limited and shared: instructions, code, tool output
    - Every token is paid for on every turn (cost, latency)
    - More instructions dilute attention: the agent follows each one less reliably
    - Irrelevant instructions (commit rules while querying the DB) are noise
- Progressive disclosure: description -> SKILL.md -> referenced files -> scripts.
- The `description` is the trigger. Write "Use when ...".
- Skills are an open format (Claude Code, Codex, ...).

### Where skills live

| Scope    | Location                          | Use for                                      |
|----------|-----------------------------------|----------------------------------------------|
| User     | `~/.claude/skills/<name>/`        | Your habits, all projects (e.g. `lgtm`)      |
| Project  | `.claude/skills/<name>/` in repo  | Team knowledge, committed (e.g. `query-db`)  |
| Plugin   | Installed via `/plugin install`   | Shared/third-party skills, versioned         |
| Managed  | Set by the organization           | Company-wide policy                          |

- Same name in two places: the more specific/managed one wins
- `/skills` lists what the agent sees and where it came from
- Other agents use their own directories, but the `SKILL.md` format is the same

### Skills vs rules

|           | Rules                                               | Skills                                        |
|-----------|-----------------------------------------------------|-----------------------------------------------|
| Files     | `CLAUDE.md`, `.claude/rules/*.md`, `.cursor/rules`  | `.claude/skills/<name>/SKILL.md`              |
| What      | Constraints & conventions: "how we write code here" | Procedures & capabilities: "how to do X"      |
| Triggered | Always, or by file path (`paths: ["**/*.go"]`)      | By task intent (`description`) or `/name`     |
| Content   | Short statements                                    | Steps, reference files, scripts               |
| Example   | "Use `slog`, not `log`", "wrap errors with `%w`"    | "Commit following our format", "Query the DB" |

- Rule of thumb: rules shape *every* answer in a context, skills are *pulled in* for a task
- Rules are passive, skills can act (run code)

## 13-25: Zero-code skill (`lgtm`)

- Setup: a GitHub repo (`gh auth status`), `git worktree add ../demo -b demo`, a small uncommitted change in `../demo`, start the agent there
- Start with a bad description: `description: Git helper.` (`.claude/skills/lgtm/SKILL-bad.md`)
    - ask: "LGTM" -> skill doesn't trigger
- Fix it: `description: Commit the changes and open a pull request. Use when the user says LGTM, or asks to commit, open a PR or ship changes.`
    - same ask -> triggers
- `/lgtm` invokes it directly
- Move format rules to `reference.md` - loaded only when needed
- Show `.claude/skills/lgtm/`

## 25-45: Go-backed skill (`query-db`)

- v0: a zero-code skill that says "use psql to query the database" (`.claude/skills/query-db/SKILL-bad.md`)
    - agent guesses column names, gets huge output, runs as superuser
- Skill scripts should be in a language every developer on the team can run and read
    - Mostly shell: available everywhere, no install
    - Reach for a real language (Go here) when logic grows: DB access, JSON, error handling
- v1: wrap a Go CLI with `go -C .claude/skills/query-db run ./taxi`
    - Why Go: `go run` compiles once and caches, tool code lives in the repo
    - For distribution: `go build` a single static binary, no runtime (`make -C .claude/skills/query-db build`)
    - `go run` vs `go install`
        - `go run`: always runs current code, no setup, but compiles on first call and `exit status 1` noise
        - `go install example.com/taxi@v1.2.0`: clean `taxi` command, pinned version, works from any directory
        - but: extra setup step, needs Go's install directory on `PATH`, stale binary if you forget to reinstall
        - Rule of thumb: `go run` while the tool evolves with the repo, `go install` (pinned) or release binary when shared
    - Agent-friendly CLI (see "CLI for Humans and AI" talk): JSON, errors on stderr with hints, bounded output

    ```
    go -C .claude/skills/query-db run ./taxi schema
    go -C .claude/skills/query-db run ./taxi -format json schema trips
    go -C .claude/skills/query-db run ./taxi -format json query -limit 3 $PWD/sql/sample.sql
    go -C .claude/skills/query-db run ./taxi query $PWD/sql/typo.sql
    go -C .claude/skills/query-db run ./taxi query $PWD/sql/big.sql
    ```

- Show `.claude/skills/query-db/SKILL.md`: workflow, not documentation
- Ask the agent: "What's the average tip percentage by payment type on JFK rides?"

## 45-55: Security & Boundaries

- "Please don't DELETE" in a prompt is not a boundary
- Layers, innermost is the only real one:
    1. Database: `agent_ro` role, SELECT only, read only by default, statement timeout (`db/schema.sql`)
    2. CLI: read-only transaction, 5s timeout, row limit (`.claude/skills/query-db/taxi/main.go`, `query`)
    3. Harness: `allowed-tools` in skill frontmatter, `deny` in `.claude/settings.json`
- Ask the agent: "Delete the trips with zero fare"
- Each layer on its own:

    ```
    go -C .claude/skills/query-db run ./taxi query $PWD/sql/delete.sql
    # error: pq: permission denied for table trips

    TAXI_DSN="host=localhost user=postgres dbname=postgres sslmode=disable" go -C .claude/skills/query-db run ./taxi query $PWD/sql/delete.sql
    # error: pq: cannot execute DELETE in a read-only transaction

    make psql-agent
    DELETE FROM trips WHERE fare_amount = 0;
    -- ERROR:  cannot execute DELETE in a read-only transaction
    BEGIN READ WRITE;
    DELETE FROM trips WHERE fare_amount = 0;
    -- ERROR:  permission denied for table trips
    ```

- `cp .claude/settings-deny.json .claude/settings.json`
    - the agent can't run `psql` or `docker exec` anymore

## Skills you can install (fold into recap, ~3 min)

- Don't write what someone already wrote. Skills are shared as plugins or with `npx skills add`
- Go
    - [JetBrains/go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines): `use-modern-go`, makes the agent use language features for your `go.mod` version (Go 1.0 - 1.27)

        ```
        /plugin marketplace add JetBrains/go-modern-guidelines
        /plugin install modern-go-guidelines
        ```

        - Nice example of a skill + CLI: the skill tells the agent when to run the tool, the tool holds the knowledge
    - [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang): large collection (testing, errors, concurrency, project layout ...)
    - [cxuu/golang-skills](https://github.com/cxuu/golang-skills): small, based on Go Wiki CodeReviewComments
- Development workflow
    - [obra/superpowers](https://github.com/obra/superpowers): brainstorming, writing plans, TDD, systematic debugging, code review

        ```
        /plugin install superpowers@claude-plugins-official
        ```

    - [pstack](https://cursor.com/marketplace/cursor/pstack): Lauren Tan's skill stack from Cursor (`architect`, `deslop` ...), plain SKILL.md so it works in Claude Code too

        ```
        /plugin marketplace add cursor/plugins
        /plugin install pstack@cursor-plugins
        ```

    - [anthropics/skills](https://github.com/anthropics/skills): `skill-creator` - a skill that helps you write (and evaluate) skills
- Browse: [skills.sh](https://skills.sh)
- Security tie-in: a skill is code + instructions running with your permissions. Read it before you install it, pin versions

## 55-60: Recap & Q&A

- The description is the trigger
- Keep SKILL.md short, push details to referenced files
- Executables for anything deterministic
- Enforce safety below the agent
