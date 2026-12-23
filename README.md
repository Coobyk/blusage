<img src="assets/icon.svg" width="64" height="64" alt="">

# rsusage

Token-usage and cost reporting across coding-agent CLIs, rewritten in
[Blood](https://blood-lang.org).

## Install

Install the Blood toolchain first:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

Then build rsusage:

```sh
blood build rsusage.main -o rsusage
```

`blood test` runs the unit tests.

## Usage

```sh
rsusage                 # merged daily report across detected agents
rsusage daily --json    # JSON output (ccusage-compatible envelope)
rsusage weekly          # merged weekly
rsusage monthly         # merged monthly
rsusage session         # per-session report
rsusage blocks          # 5-hour billing blocks (--all: extension agents too)
rsusage blocks --live   # accepted; renders the current block view
rsusage statusline      # compact status line for Claude Code hooks
```

Per-agent reports:

```sh
rsusage claude daily    rsusage codex weekly     rsusage opencode monthly
rsusage devin daily     rsusage zcode daily      rsusage grok session
rsusage kilo daily      rsusage amp daily        rsusage gemini daily
rsusage cursor daily    rsusage zed daily
```

Common flags: `--json`, `--since/--until`, `--timezone`, `--mode
auto|calculate|display`, `--breakdown`, `--offline`, `--no-cost`, `--compact`,
`--last N`, `--sections daily,weekly,...`, `--by-agent`, `--all`
(adds the extension agents — devin, zed, cursor — to merged reports and blocks),
`-w/--start-of-week sunday|monday|...`, blocks: `--active`, `--recent`,
`--token-limit <n|max>`, `--session-length <h>`.

## Data sources

| Agent    | Source                                             | Format  |
|----------|----------------------------------------------------|---------|
| Claude   | `~/.claude/projects/` (or `$CLAUDE_CONFIG_DIR`)    | JSONL   |
| Codex    | `~/.codex/sessions/`                               | JSONL   |
| OpenCode | `~/.local/share/opencode/opencode.db`              | SQLite  |
| Kilo     | `~/.local/share/kilo/kilo.db`                      | SQLite  |
| Devin    | `%APPDATA%\devin\cli\sessions.db` on Windows; `~/.local/share/devin/cli/sessions.db` elsewhere | SQLite |
| ZCode    | `~/.zcode/cli/db/db.sqlite`                        | SQLite  |
| Grok     | `~/.grok/` session `updates.jsonl`                 | JSONL   |
| Amp      | `~/.config/cliamp/`                                | logs    |
| Gemini   | `~/.gemini/`                                       | JSONL   |
| Cursor   | `~/.cursor/ai-tracking/ai-code-tracking.db`        | SQLite  |
| Zed      | `~/.local/share/zed/threads/threads.db`            | SQLite  |

OpenCode reads both the legacy `message` table and the v2
`session_message` schema, deduplicating by message id.

Live SQLite stores are copied to a private temp snapshot before they are read,
so an open agent process cannot block a report.

## Layout

`main.blood` is argument dispatch. `src/cli.blood` owns the command surface;
`src/app.blood` orchestrates loading, filtering, sections, and blocks.
`src/report.blood` aggregates rows and `src/render.blood` emits JSON and tables.
Readers live in `src/jsonl.blood`, `src/sqlite.blood`, and `src/agents.blood`.
Pricing catalogs are embedded by `src/pricing_data.blood` and resolved in
`src/pricing.blood`.

## Compatibility notes

- JSON uses ccusage's report envelope (`{"daily": [...], "totals": {...}}`);
  Codex keeps the legacy `costUSD` / `models` schema for agent-scoped output.
- Merged reports use `agent: "all"` plus `metadata.agents`.
- `--last N` is a period window, not a row slice.
- `--by-agent` adds per-agent slices to merged rows.
- `--offline` is accepted; pricing catalogs are already vendored into the
  binary, and cached catalogs under `~/.cache/rsusage` are used when present.
- Blood is early pre-alpha. The port follows its ownership and typed-effect
  rules, but the compiler and standard library may still change before 1.0.
