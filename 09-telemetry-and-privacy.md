# 9. Telemetry & privacy

Rayu builds around simple defaults: **never collect code, prompts, or secrets by
default**, and make every diagnostic toggle visible and easy to turn off.

---

## What is collected vs never collected

| Data category | Default in release builds | Default in source/debug builds | What happens |
|---|---|---|---|
| **Usage & crash metrics (`usage_metrics`)** | On (opt-out) | Off unless `RAYU_TELEMETRY=1` | Records command health, latencies, model/tool error rates, and CLI version against a random UUID (`~/.rayu/telemetry_id`) so broken routes get caught |
| **Code, prompts & files** | **Never sent** | **Never sent** | Default usage telemetry contains zero file paths, file contents, user prompts, assistant replies, tool arguments, or secrets |
| **Full session transcripts** | **Off (strict opt-in)** | **Off (strict opt-in)** | Shared **only** if you explicitly opt in via onboarding or `/telemetry`. Client-side secret scrubbing replaces keys/tokens with `[REDACTED_SECRET]`, caps compressed uploads at **8 MiB**, and expires stored objects after **30 days** |
| **User feedback (`/feedback`)** | User-initiated only | User-initiated only | Submitted only when you run `/feedback` |

---

## Check or change your telemetry setting

### Inside an interactive session

Run:

```text
/telemetry
```

Inspect current settings and toggle usage metrics or optional transcript sharing.

### From the CLI

```bash
rayu telemetry status          # inspect current state (never creates an id when checking)
rayu telemetry status --json   # machine-readable check
rayu telemetry enable          # opt in to usage telemetry
rayu telemetry disable         # persistently disable all telemetry
```

---

## Hard opt-outs (environment variables & marker file)

Any of the following overrides telemetry immediately across every command and
surface — taking precedence over saved preferences:

- Set `RAYU_NO_TELEMETRY=1` in your shell profile or CI environment.
- Set `DO_NOT_TRACK=1` (standard Do Not Track convention).
- Create the marker file `~/.rayu/no_telemetry` (`touch ~/.rayu/no_telemetry`).

```bash
export RAYU_NO_TELEMETRY=1
```

Running `rayu telemetry disable` also writes the persistent opt-out cleanly so
no telemetry events are sent afterward.

## Next

Next: [Troubleshooting →](./10-troubleshooting.md)
