# claude-code-backup

Back up your entire Claude Code configuration (`~/.claude/`) with **automatic secret sanitization** — all tokens, keys, and credentials are replaced with descriptive placeholders before export.

## Why?

- **No official backup/export/sync** exists in Claude Code ([#22648](https://github.com/anthropics/claude-code/issues/22648), 6+ duplicate issues, zero Anthropic response)
- **Config corruption** from concurrent instances is an active bug ([#29004](https://github.com/anthropics/claude-code/issues/29004), [#29395](https://github.com/anthropics/claude-code/issues/29395))
- [claude-code-exporter](https://github.com/developerisnow/claude-code-exporter) only exports conversations, not config
- Manual backup is tedious and error-prone — easy to leak secrets

## Install

```bash
# One-liner: copy the command file
mkdir -p ~/.claude/commands && curl -o ~/.claude/commands/backup.md \
  https://raw.githubusercontent.com/placenameday/claude-code-backup/main/backup.md
```

Or manually copy `backup.md` to `~/.claude/commands/`.

## Usage

In any Claude Code session:

```
/backup
```

Output: `~/Desktop/claude-code-backup-{YYYYMMDD}.tar.gz`

## What Gets Backed Up

| Included | Description |
|----------|-------------|
| `settings.json` | Plugins, MCP servers, hooks, env vars, permissions |
| `config.json` | API key config |
| `.credentials.json` | OAuth tokens (sanitized) |
| `CLAUDE.md` | Global instructions |
| `agents/` | Custom agent definitions |
| `commands/` | Custom slash commands |
| `skills/` | Custom skills |
| `memory/` | Persistent memory files |
| `plugins/*.json` | Installed plugins & marketplace config |

**Skipped** (session/transient data): `debug/`, `session-env/`, `file-history/`, `history.jsonl`, `cache/`, `telemetry/`, `todos/`, `tasks/`, `backups/`, `paste-cache/`, `projects/`, `logs/`, `stats-cache.json`

## Secret Sanitization

Claude dynamically scans your config and replaces secrets with descriptive placeholders:

| Pattern | Example Placeholder |
|---------|-------------------|
| `ghp_*` (GitHub PAT) | `<YOUR_GITHUB_PAT>` |
| `sk-ant-*` (Anthropic tokens) | `<YOUR_CLAUDE_ACCESS_TOKEN>` |
| `Bearer *` (API keys) | `Bearer <YOUR_API_KEY>` |
| `eyJ*` (JWT tokens) | `<YOUR_OAUTH_TOKEN>` |
| Env var secret values | `<YOUR_*_KEY>` (contextual) |

Detection is **dynamic, not hardcoded** — Claude reads your actual config each time and identifies any new secrets that may have been added since last backup.

A verification scan runs before packaging to ensure no real secrets remain.

## Restore

```bash
tar xzf ~/Desktop/claude-code-backup-*.tar.gz -C ~/
```

Then search and replace placeholders (`<YOUR_...>`) with your real secrets.

## How It Works

This is a [Claude Code command](https://docs.anthropic.com/en/docs/claude-code/slash-commands) — a prompt file that Claude reads and executes as a multi-step task:

1. Identifies core config files in `~/.claude/`
2. Copies to a temp directory preserving structure
3. Scans and replaces all secrets with descriptive placeholders
4. Verifies no secrets remain via pattern scan
5. Packages into a timestamped `.tar.gz`
6. Cleans up and reports a summary table

Because it's AI-driven (not a static script), it adapts to config changes — new MCP servers, new env vars, new credential formats are all detected automatically.

## Contributing

Issues and PRs welcome. If you've found additional secret patterns or config files that should be included, please open an issue.

## License

MIT
