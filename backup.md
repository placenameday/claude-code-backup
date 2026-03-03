Backup Claude Code configuration with secrets replaced by placeholders.

## Steps

1. **Identify core config files** in `~/.claude/`:
   - `settings.json` (plugins, MCP servers, hooks, env vars, permissions)
   - `config.json` (API key config)
   - `.credentials.json` (OAuth tokens)
   - `CLAUDE.md` (global instructions)
   - `agents/` (custom agent definitions)
   - `commands/` (custom slash commands)
   - `skills/` (custom skills)
   - `memory/` (persistent memory files)
   - `plugins/installed_plugins.json` and `plugins/known_marketplaces.json`
   - Skip: `debug/`, `session-env/`, `file-history/`, `history.jsonl`, `cache/`, `telemetry/`, `todos/`, `tasks/`, `backups/`, `paste-cache/`, `projects/`, `logs/`, `stats-cache.json`

2. **Copy files to a temp directory**, preserving directory structure.

3. **Auto-detect and replace ALL secrets/tokens/keys** in the copied files with descriptive placeholders:
   - Scan for patterns: `ghp_*`, `sk-ant-*`, `Bearer *`, JWT tokens (`eyJ*`), API keys, any env var values that look like secrets
   - Replace each with a descriptive placeholder like `<YOUR_GITHUB_PAT>`, `<YOUR_METASO_API_KEY>`, etc.
   - Be thorough: check settings.json env vars, MCP server headers/auth, credentials.json OAuth tokens, and any new secrets that may have been added since last backup

4. **Verify** no real secrets remain by scanning the temp directory for secret patterns.

5. **Package** into `~/Desktop/claude-code-backup-{YYYYMMDD}.tar.gz`.

6. **Clean up** temp directory.

7. **Report** what was backed up and which placeholders were used, in a summary table.

Restore: `tar xzf ~/Desktop/claude-code-backup-*.tar.gz -C ~/`, then replace placeholders with real secrets.
