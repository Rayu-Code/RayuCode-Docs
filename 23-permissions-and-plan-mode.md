# 23. Permissions & safety

Rayu separates **interactive modes**, **destructive command checks**, **tool
allow/deny profiles**, and **background approvals** so you can move quickly on
safe edits while keeping hard guardrails where damage is irreversible.

---

## The five permission modes

Press `Shift+Tab` in the TUI (or choose from the Composer mode selector in
[RayuCode Desktop](./08-desktop-app.md) and [VS Code](./17-vscode-extension.md))
to switch between the five built-in modes:

| Mode | Cycle / Config id | What it does |
|---|---|---|
| **Ask** | `Default` (`default`) | Conservative baseline: prompts before risky or state-changing actions depending on surface approval policy |
| **Auto-edit** | `AcceptEdits` (`acceptEdits`) | Applies workspace file edits automatically while checking shell commands |
| **Plan** | `Plan` (`plan`) | Read-only research & planning: inspects files, searches code, and produces an implementation plan without modifying files |
| **Full Manage** | `FullManage` (`fullManage`) | Fast autonomous local execution (only the destructive-command gate and `pre_tool` hooks apply) |
| **Orchestrator** | `Orchestrator` (`orchestrator`) | Main agent focuses on planning, contracts, and coordinating workers via `swarm`; workers execute parallel edits cleanly |

Inside a chat turn, `/plan <goal>` also produces a structured plan card for
review before you switch back to implementation.

---

## The destructive-command gate

Even in **Full Manage**, destructive shell patterns (for example `rm -rf /`,
`git reset --hard`, `git push --force` to protected branches, or dropping
databases) pass through a built-in safety gate before execution.

When a turn is driven remotely from [Telegram](./16-telegram.md), every file edit
or bash command explicitly waits for an **Allow / Deny** tap in your private
Telegram chat (timing out after 2 minutes if unanswered).

---

## Stricter policies with `pre_tool` hooks

Want custom repository guardrails — such as blocking edits to `.env` or `prod/`,
forbidding unapproved dependencies, or requiring clean lint before commits? Add a
[`pre_tool` hook](./29-hooks.md) in `~/.rayu/config.toml` or `./.rayu/config.toml`:

```toml
[hooks]
pre_tool = "~/bin/rayu-tool-policy"
pre_tool_timeout_ms = 5000
```

Your script receives JSON describing the tool call on stdin. Returning **exit
code `2`** blocks the tool immediately and sends your stderr message back to the
model so it adjusts safely.

---

## Restricting available tools (`[tools]` and CLI flags)

Lock down which tools a run sees at all:

```bash
rayu --tool-profile coding            # coding toolset only
rayu --tools read,glob,agentgrep      # read-only investigation
rayu --disabled-tools bash            # disable shell execution entirely
rayu --disable-base-tools run "summarize this markdown"
```

Or persist defaults in `config.toml`:

```toml
[tools]
profile = "full"      # full | coding | acp | minimal | lite | none
enabled = []          # explicit allowlist ([] uses profile)
disabled = ["bash"]   # subtracted after profile
```

---

## Reviewing edits, undoing, and ambient permissions

- **`/changes` (`Alt+R`)**, **`/keep`**, **`/undo`**, and **`/redo`** let you
  inspect, accept, or revert file modifications tracked during the session.
- **`/rewind`** restores conversation state to an earlier message.
- **`rayu permissions`** reviews queued permission requests raised by background
  [Ambient mode](./11-remote-ssh-and-bridges.md#ambient-background-mode) runs.

## Next

Next: [Sessions & checkpoints →](./24-sessions-and-checkpoints.md)
