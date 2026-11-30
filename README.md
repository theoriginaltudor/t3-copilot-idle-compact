# t3-copilot-idle-compact

Automatically triggers `/compact` on idle **GitHub Copilot CLI** threads in **[T3 Code](https://t3.codes)** after **3.5 minutes of inactivity**—while the 5-minute prompt cache is still warm.

Zero external dependencies. Cross-platform (**macOS**, **Windows**, and **Linux**) using Node.js built-in `node:sqlite`.

---

## Why This Exists

When you keep long T3 Code threads (~150k–1M context) open and step away for >5 minutes (meetings, context-switching), the 5-minute prompt cache expires. Your very next message pays a massive **cold cache write** across the full context.

- **Claude Code** already handles this natively (`CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` / T3 Code's built-in `IdleCompactionService`).
- **GitHub Copilot CLI** only auto-compacts by context percentage (`80%` / `95%`), not on an idle timer—and T3 Code's built-in `IdleCompactionService` currently only targets `claudeAgent`.

`t3-copilot-idle-compact` closes that gap without forking T3 Code.

---

## How It Works

1. Polls T3 Code's local SQLite state (`~/.t3/userdata/statev2.sqlite`, opened strictly **read-only** and closed after each sweep so WAL checkpointing is never blocked).
2. Auto-detects enabled GitHub Copilot CLI provider instances from `~/.t3/userdata/settings.json` (`acpRegistry` instances with `agentId: "github-copilot-cli"`, `copilot` executable, or Copilot instance ID).
3. Prefers run-matched billed token counts from Copilot CLI's `~/.copilot/session-store.db` (`assistant_usage_events`, main-agent non-compaction rows) with automatic fallback to T3 Code's `provider_threads` (`contextUsage.usedTokens`) and `provider_turns`, avoiding T3 `contextUsage` undercounting on models like Gemini.
4. Anchors the 5-minute prompt cache timer to the **start of the last LLM API request** (`created_at - duration_ms` from `assistant_usage_events`, covering post-tool-call requests and long response generation) with automatic fallback to T3 Code's `completed_at`.
5. For each top-level Copilot thread, sends `/compact` via the official `t3 thread send <threadId> /compact` CLI **only if all guards pass**:
   - Context size `>= 150,000` tokens (configurable)
   - Cache age **`3m30s`–`4m45s`** (`210s`–`285s`) since the start of the last API request — leaves headroom for dispatch and never compacts after the 5m cache has already gone cold (e.g., after sleep/restart)
   - Latest run is `completed` with no active, queued, or waiting runs
   - No pending approval/user-input requests, active subagents, or pending merge-backs (stale `turn_items` left in `running` state from completed or moved runs do not block compaction)
   - Not archived, deleted, settled, or snoozed
   - Latest turn was **not** already `/compact`, latest session usage event was **not** already an internal `compaction`, **and** this `(threadId, latestRunId)` hasn't already been compacted (persisted across restarts to prevent loops)
6. Enforces a single running watcher instance per T3 home directory so duplicate watchers exit cleanly.

---

## Requirements

- **Node.js `>= 22.5.0`** (uses built-in `node:sqlite` — no `npm install` needed)
- **T3 Code** installed with the `t3` CLI (`~/.t3/bin/t3` on macOS/Linux, `%USERPROFILE%\.t3\bin\t3.exe` or `t3.cmd` on Windows)
- **GitHub Copilot CLI** configured as a provider in T3 Code

---

## Quick Start

```bash
git clone https://github.com/theoriginaltudor/t3-copilot-idle-compact.git
cd t3-copilot-idle-compact

# Inspect detected Copilot threads, token counts, and eligibility
node ./bin/t3-copilot-idle-compact.mjs --status

# Dry-run one sweep (logs what would be compacted without sending /compact)
node ./bin/t3-copilot-idle-compact.mjs --once --dry-run --verbose

# Run interactively in the foreground
node ./bin/t3-copilot-idle-compact.mjs
```

### Before Sleep / On-Demand Compaction

If you're about to close your laptop lid or put it to sleep right after finishing a big thread, the background timer won't run while the machine is asleep. Run `compact-now` to immediately compact every warm thread (`>= 150k` tokens and still under the 5-minute cache limit) in parallel and wait until finished:

```bash
# Compact all warm threads >= 150k right now and wait until safe to sleep
npm run compact-now
# or: node ./bin/t3-copilot-idle-compact.mjs --now

# Preview which warm threads would be compacted without sending /compact
npm run compact-now -- --dry-run
```

---

## Run in the Background

### macOS (`launchd` LaunchAgent)

```bash
./scripts/install-macos.sh
# View logs
tail -f ~/Library/Logs/t3-copilot-idle-compact.log
# Uninstall
./scripts/uninstall-macos.sh
```

### Windows (Scheduled Task — hidden, no console flash)

Run in PowerShell:

```powershell
.\scripts\install-windows.ps1
# Custom threshold / window example:
.\scripts\install-windows.ps1 -MinTokens 150000 -IdleMinSec 210 -IdleMaxSec 285 -PollSec 15

# View logs
Get-Content "$env:LOCALAPPDATA\t3-copilot-idle-compact\watcher.log" -Wait

# Uninstall
.\scripts\uninstall-windows.ps1
```

### Linux (`systemd --user`)

```bash
./scripts/install-linux.sh
# View logs
journalctl --user -u t3-copilot-idle-compact.service -f
# Uninstall
./scripts/uninstall-linux.sh
```

---

## Configuration

Every option can be passed as a CLI flag or environment variable:

| Flag | Environment Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `--min-tokens <n>` | `T3_COMPACT_MIN_TOKENS` | `150000` | Minimum context tokens before compacting |
| `--idle-min <sec>` | `T3_COMPACT_IDLE_MIN_SEC` | `210` | Minimum cache age in seconds (`3m30s` from last request start) |
| `--idle-max <sec>` | `T3_COMPACT_IDLE_MAX_SEC` | `285` | Maximum cache age in seconds (`4m45s`, skips cold cache) |
| `--poll <sec>` | `T3_COMPACT_POLL_SEC` | `15` | Poll interval in seconds |
| `--providers <csv>` | `T3_COMPACT_PROVIDERS` | auto | Comma-separated T3 `providerInstanceId`s to monitor |
| `--t3-home <dir>` | `T3CODE_HOME` | `~/.t3` | T3 Code data directory |
| `--copilot-home <dir>` | `COPILOT_HOME` | `~/.copilot` | GitHub Copilot CLI home directory |
| `--t3-cli <path>` | `T3_CLI` | auto | Explicit path to the `t3` CLI binary |
| `--state-file <path>` | `T3_COMPACT_STATE_FILE` | `~/.t3/userdata/copilot-idle-compact-state.json` | Persistent dedupe state file |
| `--status` | — | `false` | Print all active Copilot threads & eligibility and exit |
| `--warm` | — | `false` | List warm threads worth compacting right now (`0s..idleMax`, `>= minTokens`) |
| `--now` | — | `false` | Compact all warm threads right now and wait for completion (safe before sleep) |
| `-i`, `--interactive` | — | `false` | With `--now`, prompt `[y/N]` before compacting |
| `--wait` / `--no-wait` | — | auto | Wait for `/compact` to finish (`true` for `--now`, `false` for daemon) |
| `--once` | — | `false` | Run one sweep and exit |
| `--dry-run` | — | `false` | Evaluate and log without sending `/compact` |
| `-v`, `--verbose` | — | `false` | Log skipped threads on every sweep |

---

## Testing

```bash
npm test
```

## Contributing

Pull requests are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for development and PR guidelines.

## License

MIT
