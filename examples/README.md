# Project configuration example

This project layout gives Codex and Claude Code the same skills and MCP servers.

```text
.
├── .agents/skills/
│   ├── dbhub/SKILL.md
│   └── summarize-diff/
│       ├── SKILL.md
│       └── agents/openai.yaml
├── .claude/skills/
│   ├── dbhub -> ../../.agents/skills/dbhub
│   └── summarize-diff -> ../../.agents/skills/summarize-diff
├── .codex/config.toml
├── .mcp.json
├── dbhub.example.toml
└── skills-lock.json
```

- **Skills.** Both agents use the same [summarize-diff skill](.agents/skills/summarize-diff/SKILL.md) and [upstream DBHub skill](.agents/skills/dbhub/SKILL.md). Try asking, “Use the summarize-diff skill to summarize my staged and unstaged changes.”
- **MCP servers.** Both agents use Context7 over HTTP and Chrome DevTools and DBHub over stdio. See the [Codex config](.codex/config.toml) and [Claude Code config](.mcp.json).

To use the example in another project, keep the relative paths and preserve the skill symlinks.

## Connect Context7

Both agents register the remote OAuth endpoint as `context7-oauth`. On first use, approve the project server if prompted, then start OAuth sign-in.

- **Codex desktop.** Open **Settings → MCP servers** and choose **Authenticate** for `context7-oauth` when it requires sign-in.
- **Codex CLI.** Run `codex mcp login context7-oauth` from `examples/`.
- **Claude Code.** In a session started from `examples/`, open `/mcp`, select `context7-oauth`, and choose **Authenticate**.

Sign in to Context7 in the browser, choose your teamspace, and select **Connect**. The client stores and refreshes its OAuth tokens. The project config only needs the endpoint URL. [Context7 OAuth guide](https://context7.com/docs/howto/oauth)

## Configure DBHub for PostgreSQL

The [DBHub TOML template](dbhub.example.toml) shows a PostgreSQL connection under `[[sources]]` and its MCP tools under `[[tools]]`. It enables `search_objects` for schema inspection and read-only `execute_sql` with a 100-row result limit. The DSN uses placeholders for the username, password, host, port, and database name.

1. To connect your own database, copy the template from the repository root.

   ```bash
   cd examples
   test -f dbhub.toml || cp dbhub.example.toml dbhub.toml
   ```

2. Fill in the placeholders in `dbhub.toml` using a read-only PostgreSQL account where available. Git ignores this local file. See the [DBHub TOML guide](https://dbhub.ai/config/toml).
3. With Node.js 22.20.0 or later and npm available, start `codex` or `claude` from `examples/`. Both agents launch DBHub with `--config ./dbhub.toml`. Trust the project if prompted and approve the DBHub server in Claude Code. Run `/mcp` to check the connection.

Ask “Use the DBHub skill to list the available database schemas” to try schema discovery after connecting.

The checked-in DBHub skill comes from Bytebase. See the recorded source revision and license. [Skills lockfile](skills-lock.json) · [MIT license](.agents/skills/dbhub.LICENSE)
