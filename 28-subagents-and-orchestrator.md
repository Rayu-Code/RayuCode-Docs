# 28. Subagents & the orchestrator

For small, single-file edits, one session is fastest. When a task splits cleanly
across modules, files, or verification passes, Rayu coordinates **Orchestrator
workers** and **in-process subagents** from one conversation.

---

## Turning Orchestrator mode on

Press `Shift+Tab` in the TUI (or select **Orchestrator** in the Composer mode
picker in [RayuCode Desktop](./08-desktop-app.md) or [VS Code](./17-vscode-extension.md)):

```text
Full Manage → Plan → Ask → Auto-edit → Orchestrator
```

In **Orchestrator** mode, the main agent acts as coordinator: it builds a shared
plan, assigns owned file packets via the `swarm` tool, spawns parallel worker
agents, and monitors results instead of editing files alone.

To inspect live workers, background tasks, and session status at any time:

- Press **`Alt+N`** or run **`/activity`** to open the **Project Activity Dashboard**.
- Run **`/bg`** to jump directly to Background Tasks & Watchers.
- In Desktop and VS Code, open the **Swarm** tab (`rayucode.swarm` auto-opens in VS Code).

> **v3 change:** The old `/swarm` slash-command toggle has been retired in favor of
> switching into **Orchestrator** mode (`Shift+Tab`) and monitoring work with
> `/activity` (`Alt+N`).

---

## How the `swarm` tool works

When orchestrating, the coordinator uses the `swarm` tool to manage todo-lane
workers cleanly (`MAX_SWARM_MEMBERS = 1000`, default live concurrency
`agents.swarm_max_concurrent_agents = 32`, one-level fan-out so workers stay
focused on their own scope):

- **`spawn`** — materializes a task lane and starts a worker in `inline` (default),
  `visible`, `headless`, or `auto` mode. Risky changes can be isolated in
  `~/.rayu/worktrees` and merged cleanly back to your branch.
- **`status` / `plan_status` / `list` / `summary`** — checks live progress and
  completed packet output.
- **`message` / `await_members` / `stop` / `resume` / `retry`** — sends DMs to
  workers, waits on dependencies, or retries stalled tasks.

Custom routing instructions for Orchestrator runs can be viewed or updated with:

```text
/swarm-prompt
```

And replay multi-agent timelines later from the shell:

```bash
rayu replay <session-id> --swarm
```

---

## In-process subagents & review loops

Independent of Orchestrator swarms, you can invoke specialized subagents directly:

| Command | What it does |
|---|---|
| `/subagent` | Manually launch a focused worker subagent |
| `/review` | Run a one-shot headed code review pass on current changes |
| `/judge` | Run a verification judge pass with real test evidence |
| `/autoreview` | Toggle automatic end-of-turn review |
| `/autojudge` | Toggle automatic end-of-turn judging |

---

## Configuring worker & role models

Control which models handle workers, reviews, judging, memory extraction, and
ambient cycles using `/agents`, `/subagent-model`, or `[agents]` in
`~/.rayu/config.toml`:

```toml
[agents]
swarm_model = "deepseek-v4.1-flash-cloud"  # "" or "inherit" follows parent model
swarm_model_selection = false              # let coordinator choose from allowlist
swarm_model_allowlist = []                 # empty = any catalog model
swarm_spawn_mode = "inline"                # inline | visible | headless | auto
swarm_max_concurrent_agents = 32           # 0 = unbounded

subagent_model = ""
review_model = ""
judge_model = ""
memory_model = "deepseek-v4.1-flash-cloud"
ambient_model = ""
autoselect = true
```

## Next

Next: [Hooks →](./29-hooks.md)
