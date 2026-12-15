# 4. Models

Rayu discovers available hosted models dynamically from your account's live
catalog so new releases and capability updates appear immediately without a CLI
update.

---

## Choosing a model

Inside an interactive session:

```text
/model                           # open the interactive model picker (searchable)
/model deepseek-v4.1-flash-cloud # switch immediately by exact model id
/refresh-model-list              # bypass the catalog cache and fetch new models
```

Inside the `/model` picker:

- Press `Ctrl+O` to set the selected model as your default.
- Press `Ctrl+N` to toggle a model as a favorite (favorites pin to the top).
- Press `Ctrl+Tab` / `Ctrl+Shift+Tab` (configurable via `[keybindings]`) to cycle models.

> **Note on `Shift+Tab`:** In the TUI, `Shift+Tab` cycles **permission modes**
> (`Full Manage → Plan → Ask → Auto-edit → Orchestrator`), not models.

From the command line:

```bash
rayu --model deepseek-v4.1-flash-cloud
rayu model list                # every model id you can pass to --model
rayu model list --json         # machine-readable catalog output
rayu model list --verbose      # include the provider selection summary
```

In **RayuCode Desktop** and **VS Code**, pick any discovered model directly from
the Composer's model dropdown; selection and per-role defaults sync cleanly with
the engine.

---

## Model ids vs labels

Pickers show human-friendly labels (such as `DeepSeek V4.1 Flash` or `Grok 4.7`),
while CLI flags, `config.toml`, and API calls take the exact `id` reported by
`rayu model list` or `GET /v1/models`:

| Model id | Typical strengths |
|---|---|
| `deepseek-v4.1-flash-cloud` | Fast everyday coding, 1M context, thinking |
| `deepseek-v4.1-flash-1017-cloud` | Pinned snapshot of the same family |
| `deepseek-v4-pro` | Deeper reasoning for architecture and tough bugs |
| `us.anthropic.claude-sonnet-4-6` | Balanced speed and coding precision |
| `us.anthropic.claude-opus-4-6` | Heavy architectural planning and synthesis |
| `grok-4.7` | High-throughput thinking and synthesis |
| `longcat-2.5` | Extra-long context and large codebase passes |

Short aliases like `sonnet` or `opus` are not accepted on raw `--model` flags or
[API calls](./15-api-keys.md); always pass an `id` from `rayu model list`.

---

## Reasoning effort

For models that support adjustable reasoning effort (such as `low`, `medium`,
`high`, or `max`), control how hard the model thinks before answering:

```text
/effort               # cycle or pick the current effort level
/effort high          # raise reasoning depth for complex debugging
/effort low           # minimize latency on quick edits
```

Higher effort uses more output/thinking tokens per turn and increases quality on
hard planning or multi-file refactors. You can also set the default per surface
or in `~/.rayu/config.toml` (`effort` / `thinking`).

---

## Context windows and compaction

Each catalog entry declares its supported context window (for example 200K or 1M
tokens). When an interactive conversation approaches the compaction threshold,
Rayu automatically summarizes earlier turns so work continues seamlessly, or you
can manage it explicitly with `/compact`, `/compact mode semantic`, and `/context`.
See [Sessions & checkpoints](./24-sessions-and-checkpoints.md).

---

## Vision and file attachments

Models marked with vision support accept images pasted directly from your
clipboard (`Ctrl+V` / `Alt+V` in TUI, drag-and-drop or paste in Desktop/VS Code)
or attached via `@path/to/image.png`. Use `@file` anywhere in a prompt to attach
source files with autocomplete.

---

## Per-role models

You do not have to run your fastest or most expensive model for every background
job. Configure separate model defaults for swarm workers, subagents, review,
judging, auto-memory, and ambient cycles in `~/.rayu/config.toml` or via
`/agents` and `/subagent-model`:

```toml
[agents]
swarm_model = "deepseek-v4.1-flash-cloud"  # spawned workers ("" or "inherit" matches parent)
subagent_model = "deepseek-v4.1-flash-cloud"
review_model = ""
judge_model = ""
memory_model = "deepseek-v4.1-flash-cloud"
ambient_model = ""
autoselect = true                            # choose per-role defaults from catalog
```

See [Subagents & the swarm](./28-subagents-and-orchestrator.md) for role tuning
and worker allowlists.

## Next

Next: [Configuration →](./05-configuration.md)
