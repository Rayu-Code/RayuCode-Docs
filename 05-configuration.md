# 5. Configuration

Rayu stores settings in readable **TOML** at `~/.rayu/config.toml` (relocated by
`RAYU_HOME` or `RAYU_CONFIG_DIR` when set). CLI flags override TOML settings for
a single invocation, and project-level overrides can live in `.rayu/config.toml`.

Inside an interactive TUI session, run `/config` to inspect and edit common
settings without leaving the terminal, or open **Settings (`Cmd/Ctrl+,`)** in
Desktop and VS Code.

---

## Where Rayu stores state

| Location | What lives there |
|---|---|
| `~/.rayu/config.toml` | Global settings (`[agents]`, `[hooks]`, `[tools]`, `[features]`, `[session]`, `[display]`, `[ambient]`, `[keybindings]`, `[compaction]`) |
| `./.rayu/config.toml` | Project-local overrides for this repository |
| `~/.rayu/rayu-auth.json` | CLI Rayu OAuth credentials (`0600`) |
| `~/.rayu/auth/desktop.json` | RayuCode Desktop OAuth credentials |
| `~/.rayu/auth/vscode.json` | RayuCode for VS Code OAuth credentials |
| `~/.config/rayucode/rayu.env` | Optional `RAYU_API_KEY` and `RAYU_FALLBACK_MODEL` env file (`%APPDATA%\rayu\config\rayucode\rayu.env` on Windows) |
| `~/.config/rayucode/nari.env` | Optional `NARI_API_KEY` env file for voice dictation / Nari transcription |
| `~/.rayu/sessions/` | Saved conversation transcripts (shared across CLI, Desktop, VS Code) |
| `~/.rayu/mcp.json` | Global MCP server definitions (`./.mcp.json` or `./.rayu/mcp.json` per project) |
| `~/.rayu/skills/` | Personal global skills (`./.rayu/skills/` per project) |
| `~/.rayu/memory/` | Auto-memory store |

---

## Key sections of `config.toml`

### `[session]` and `[compaction]`

```toml
[session]
hibernation_idle_secs = 1800     # 0 disables idle memory hibernation
hibernation_mode = "caches"      # caches | transcript | exit
wake_mode = "internal"           # internal | external
mobile_push = true               # send mobile push notifications when paired

[compaction]
mode = "reactive"                # reactive | proactive | semantic
reactive_threshold = 0.80        # fraction of context window before compacting
reactive_threshold_tokens = 400000
lookahead_turns = 15
```

### `[features]` and `[display]`

```toml
[features]
memory = true
persist_memory_injections = false
message_timestamps = true
auto_poke = false
update_channel = "stable"        # stable | preview

[display]
theme = "dark"                   # preview interactively with /theme
thinking_display = "current"     # off | full | current
compact_notifications = false
tool_call_details = false
latex = "unicode"                # none | unicode | image
```

### `[tools]`

Control which built-in tools and MCP tools are exposed to the model:

```toml
[tools]
profile = "full"                 # full | coding | acp | minimal | lite | none
enabled = []                     # explicit allow-list ([] = governed by profile)
disabled = []                    # tools hidden after applying profile
mcp_tools = "auto"               # auto | eager | deferred
```

You can override these per run via `--tool-profile`, `--tools`,
`--disabled-tools`, `--disable-base-tools`, and `--mcp-tools`. See
[CLI reference](./06-cli-reference.md).

### `[agents]`

Configure models, worker concurrency, and spawn mode for Orchestrator & subagents:

```toml
[agents]
swarm_model = "deepseek-v4.1-flash-cloud"
swarm_model_selection = false
swarm_model_allowlist = []
swarm_spawn_mode = "inline"      # inline | visible | headless | auto
swarm_max_concurrent_agents = 32 # 0 = unbounded (hard swarm cap: 1000)
subagent_model = ""
review_model = ""
judge_model = ""
memory_model = ""
ambient_model = ""
autoselect = true
```

### `[hooks]`

Run external scripts or inject context at lifecycle points. See [Hooks](./29-hooks.md)
for the complete JSON payload and `RAYU_HOOK_*` environment variable contract.

```toml
[hooks]
session_start = ""
session_end = ""
turn_start = ""
turn_end = ""
pre_tool = ""                    # exit 2 blocks the tool call
post_tool = ""
pre_tool_transform = ""          # rewrite tool inputs on stdout
post_tool_feedback = ""          # stdout appended for the model
session_start_context = ""       # stdout appended at session start
turn_start_context = ""          # stdout appended at each turn start

pre_tool_timeout_ms = 5000
pre_tool_transform_timeout_ms = 500
post_tool_feedback_timeout_ms = 10000
context_timeout_ms = 2000
```

### `[ambient]`

Controls the background maintenance & proactive worker loop (`rayu ambient` — off
by default):

```toml
[ambient]
enabled = false
provider = ""
model = ""
allow_api_keys = false
min_interval_minutes = 5
max_interval_minutes = 120
pause_on_active_session = true
proactive_work = true
work_branch_prefix = "ambient/"
visible = true
```

See [CLI reference → Ambient mode](./06-cli-reference.md#ambient-mode) and
[Remote SSH, ACP & bridges](./11-remote-ssh-and-bridges.md#ambient-background-mode).

### `[claude_bridge]`

Optional slot pinning when bridging Claude Desktop (`rayu --claude-app`) to
non-Claude Rayu models (`[claude_bridge].desktop_routes`):

```toml
[claude_bridge.desktop_routes]
claude-opus-5 = "deepseek-v4-pro"
```

### `[keybindings]` and voice/power/notifications

Customize key combinations (such as `model_switch_next = "Ctrl+Tab"`,
`model_switch_prev = "Ctrl+Shift+Tab"`, `fallback_switch = "Ctrl+Y"`), dictation
commands, and desktop completion alerts. Run `/keys` inside the TUI to audit
terminal keybinding conflicts and `/config` to browse defaults.

---

## Project-level settings

Add `./.rayu/config.toml` inside a repository to tune `[tools]`, `[hooks]`,
`[agents]`, or workspace permissions for that project only. For agent rules and
style instructions, use `AGENTS.md` / `RAYU.md` instead of `config.toml` — see
[Memory & project instructions](./25-memory-and-project-instructions.md).

## Next

Next: [CLI Reference →](./06-cli-reference.md)
