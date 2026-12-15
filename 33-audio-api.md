# 33. Audio API: STT, TTS, Realtime & Live Translation

This guide shows how to call RayuCode's hosted audio models from your own
application using a **Rayu API key** (`rayu_sk_live_…`) — covering batch
Speech-to-Text (STT), Text-to-Speech (TTS), live streaming STT, Realtime Voice,
and simultaneous Live Translation.

You use the **same Rayu API key** that works for chat models. If you have not
created a key yet, see [API keys and the Rayu API](./15-api-keys.md#create-an-api-key).

## Quick overview

All audio requests go to the Rayu gateway with your API key in the
`Authorization: Bearer` (or `x-api-key`) header:

| Setting | Value |
|---|---|
| **Gateway base URL** | `https://gateway.rayucode.com` |
| **OpenAI-compatible base** | `https://gateway.rayucode.com/v1` |
| **Realtime WebSocket** | `wss://gateway.rayucode.com/v1/realtime` |
| **API key format** | `rayu_sk_live_…` |
| **Authentication (HTTP)** | `Authorization: Bearer $RAYU_API_KEY` or `x-api-key: $RAYU_API_KEY` |
| **Authentication (WebSocket)** | Single-use ticket from `POST /v1/realtime/ticket` (`?ticket=…`) |
| **Billing unit** | Per second of audio (input, output, or both depending on operation) |

```bash
export RAYU_API_KEY="rayu_sk_live_your_key_here"
```

### Audio endpoints & operations

| Operation | Surface | Catalog filter | Metered direction |
|---|---|---|---|
| `stt_batch` | `POST /v1/audio/transcriptions` | `GET /v1/models?modality=audio&operation=stt_batch` | Input seconds |
| `tts_batch` | `POST /v1/audio/speech` | `GET /v1/models?modality=audio&operation=tts_batch` | Output seconds |
| `stt_realtime` | `POST /v1/realtime/ticket` → `WS /v1/realtime` | `GET /v1/models?modality=audio&operation=stt_realtime` | Input seconds |
| `speech_to_speech` | `POST /v1/realtime/ticket` → `WS /v1/realtime` | `GET /v1/models?modality=audio&operation=speech_to_speech` | Input + Output seconds |
| `live_translation` | `POST /v1/realtime/ticket` → `WS /v1/realtime` | `GET /v1/models?modality=audio&operation=live_translation` | Input + Output seconds |

> **Provider-agnostic by design:** Your client always speaks one unified Rayu
> contract — regardless of whether an admin configured OpenAI, Groq, xAI, Smean
> Speech v2.5, or another compatible upstream provider behind a model id.

---

## Discover available audio models

Call `GET /v1/models?modality=audio` with your API key to list every audio model
your plan and key allowlist can use, along with its exact per-second price,
duration/size ceilings, accepted codecs, and available voices.

```bash
# List every audio model available to this API key
curl "https://gateway.rayucode.com/v1/models?modality=audio" \
  -H "Authorization: Bearer $RAYU_API_KEY"

# Or filter by a single operation (stt_batch | stt_realtime | tts_batch | speech_to_speech | live_translation)
curl "https://gateway.rayucode.com/v1/models?modality=audio&operation=live_translation" \
  -H "Authorization: Bearer $RAYU_API_KEY"
```

```python
import os
import requests

resp = requests.get(
    "https://gateway.rayucode.com/v1/models",
    params={"modality": "audio"},
    headers={"Authorization": f"Bearer {os.environ['RAYU_API_KEY']}"},
    timeout=15,
)
resp.raise_for_status()
for m in resp.json()["data"]:
    print(m["id"], m["operation"], m["creditsPerInputSecond"], m["creditsPerOutputSecond"])
```

```ts
const res = await fetch("https://gateway.rayucode.com/v1/models?modality=audio", {
  headers: { Authorization: `Bearer ${process.env.RAYU_API_KEY}` },
});
if (!res.ok) throw new Error(`HTTP ${res.status}: ${await res.text()}`);
const { data } = await res.json();
for (const m of data) {
  console.log(m.id, m.operation, {
    inPerSec: m.creditsPerInputSecond,
    outPerSec: m.creditsPerOutputSecond,
    voices: m.voices,
  });
}
```

Example response item:

```json
{
  "id": "rayu-stt-smean",
  "object": "model",
  "owned_by": "rayu",
  "label": "Rayu Transcribe (Smean Khmer/Multilingual)",
  "modality": "audio",
  "operation": "stt_batch",
  "creditsPerInputSecond": 0.01,
  "creditsPerOutputSecond": 0,
  "maxDurationSeconds": 5400,
  "maxBytes": 209715200,
  "inCodecs": ["mp3", "m4a", "wav", "aac", "flac", "ogg", "opus", "webm"],
  "outCodec": null,
  "voices": []
}
```

Always pass the exact `id` from `GET /v1/models?modality=audio` in your `model`
field. If your API key has a `allowedModels` allowlist configured in the
dashboard, include the audio model id(s) in that allowlist or leave the
allowlist empty.

---

## Speech-to-Text (Batch) — `POST /v1/audio/transcriptions`

Upload an audio file as `multipart/form-data` and receive a normalized JSON
transcript (plus optional timestamped/diarized `segments` and `speakers` when
the upstream provider returns them).

### Request fields (`multipart/form-data`)

| Field | Required | Description |
|---|---|---|
| `file` | Yes | Raw audio file. Container type is sniffed from file magic bytes (`wav`, `mp3`, `ogg`, `flac`, `m4a`/`mp4`, `webm`, `aac`). Hard upload cap is 200 MB (narrowed further by each model's `maxBytes` and `maxDurationSeconds`). |
| `model` | Yes | An `stt_batch` model id from `GET /v1/models?modality=audio&operation=stt_batch`. |
| `language` | No | Optional BCP-47 language hint (for example `en`, `km-KH`, `ja`). |
| `stream` | No | Set `true` to receive normalized SSE transcript deltas on models whose provider supports batch streaming. Synchronous-only models (such as Smean batch STT) reject `stream=true` with `400 audio_streaming_not_supported` — use `stt_realtime` on `/v1/realtime` for live streaming instead. |

### Examples

The endpoint matches the OpenAI Audio Transcriptions shape, so official OpenAI
SDKs work by changing only `base_url` and `api_key`:

```bash
curl -X POST "https://gateway.rayucode.com/v1/audio/transcriptions" \
  -H "Authorization: Bearer $RAYU_API_KEY" \
  -F "model=rayu-stt-openai" \
  -F "language=en" \
  -F "file=@./recording.mp3"
```

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["RAYU_API_KEY"],
    base_url="https://gateway.rayucode.com/v1",
)

with open("recording.mp3", "rb") as audio_file:
    transcript = client.audio.transcriptions.create(
        model="rayu-stt-openai",
        file=audio_file,
        language="en",
    )

print(transcript.text)
```

```ts
import fs from "node:fs";
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.RAYU_API_KEY,
  baseURL: "https://gateway.rayucode.com/v1",
});

const transcript = await client.audio.transcriptions.create({
  model: "rayu-stt-openai",
  file: fs.createReadStream("recording.mp3"),
  language: "en",
});

console.log(transcript.text);
```

### Batch STT response

```json
{
  "text": "Hello everyone, welcome to the meeting.",
  "model": "rayu-stt-smean",
  "usage": {
    "inputSeconds": 12.4,
    "billableTokens": 124,
    "tokensPerCredit": 1000
  },
  "segments": [
    {
      "startSeconds": 0.68,
      "endSeconds": 4.76,
      "text": "Hello everyone,",
      "speaker": "speaker_0"
    },
    {
      "startSeconds": 4.9,
      "endSeconds": 12.4,
      "text": "welcome to the meeting.",
      "speaker": "speaker_1"
    }
  ],
  "speakers": ["speaker_0", "speaker_1"]
}
```

- `segments` and `speakers` are included automatically whenever the provider
  returns timestamped or diarized segments, normalized to seconds.
- The response also sets the `x-rayu-billable-tokens` header.
- When `stream=true` is used on a streaming-capable batch STT model, the
  response is `text/event-stream` with normalized events:
  - `event: transcript.delta` — `{"delta": "…"}`
  - `event: transcript.done` — `{"text": "…", "model": "…", "usage": {…}}`
  - `event: transcript.error` — `{"message": "…", "rayu_code": "…"}`

---

## Text-to-Speech (Batch) — `POST /v1/audio/speech`

Send JSON with the text to speak and receive **raw audio bytes** directly in the
response body so you can play or save them immediately.

### Request fields (`application/json`)

| Field | Required | Description |
|---|---|---|
| `model` | Yes | A `tts_batch` model id from `GET /v1/models?modality=audio&operation=tts_batch`. |
| `input` | Yes | The text to synthesize (`text` is also accepted as an alias). Maximum request body size is 1 MB. |
| `voice` | No | Voice id from the model's `voices` list (for example `alloy`, `nova`, `shimmer`). Omit to use the model's first configured voice. Unknown voices return `400 audio_unknown_voice`. |
| `response_format` | No | Output container (`mp3`, `opus`, `aac`, `flac`, `wav`, `pcm`). Defaults to the model's configured `outCodec` (typically `mp3`). |

### Examples

```bash
curl -X POST "https://gateway.rayucode.com/v1/audio/speech" \
  -H "Authorization: Bearer $RAYU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "rayu-tts-openai",
    "voice": "nova",
    "response_format": "mp3",
    "input": "Hello from RayuCode Text-to-Speech."
  }' \
  --output speech.mp3
```

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["RAYU_API_KEY"],
    base_url="https://gateway.rayucode.com/v1",
)

with client.audio.speech.with_streaming_response.create(
    model="rayu-tts-openai",
    voice="nova",
    response_format="mp3",
    input="Hello from RayuCode Text-to-Speech.",
) as response:
    response.stream_to_file("speech.mp3")
```

```ts
import fs from "node:fs";
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.RAYU_API_KEY,
  baseURL: "https://gateway.rayucode.com/v1",
});

const response = await client.audio.speech.create({
  model: "rayu-tts-openai",
  voice: "nova",
  response_format: "mp3",
  input: "Hello from RayuCode Text-to-Speech.",
});

const buffer = Buffer.from(await response.arrayBuffer());
fs.writeFileSync("speech.mp3", buffer);
```

### TTS response headers

Because the body contains raw binary audio, duration and billing metadata are
returned in HTTP response headers:

| Header | Meaning |
|---|---|
| `Content-Type` | MIME type for the produced container (`audio/mpeg`, `audio/wav`, `audio/opus`, `audio/aac`, `audio/flac`, or `audio/pcm`). |
| `x-rayu-audio-output-seconds` | Measured duration of the generated audio in seconds (e.g. `3.420`). |
| `x-rayu-billable-tokens` | Exact billable tokens settled for this request. |

---

## Realtime Audio & Live Translation — `/v1/realtime`

Live streaming STT (`stt_realtime`), bidirectional Realtime Voice
(`speech_to_speech`), and simultaneous **Live Translation** (`live_translation`)
all share one unified WebSocket protocol on `/v1/realtime`.

### Why a two-step ticket handshake?

Browsers cannot attach custom `Authorization` headers to a WebSocket upgrade,
and placing an API key in a query string leaks credentials into server and proxy
logs. Instead:

1. **Your server** (or CLI/backend) calls `POST /v1/realtime/ticket` using
   `Authorization: Bearer $RAYU_API_KEY` to mint an opaque, single-use,
   **30-second** ticket.
2. **Your client** (browser, mobile app, or backend) opens
   `wss://gateway.rayucode.com/v1/realtime?ticket=<ticket>`, which redeems the
   ticket atomically once.

> **Security rule for web & mobile apps:** Always mint `/v1/realtime/ticket` on
> your own backend server and return only the short-lived `ticket` to the
> browser. Never ship `rayu_sk_live_…` in frontend code.

### Step 1: Mint a realtime ticket (`POST /v1/realtime/ticket`)

| Field | Required | Description |
|---|---|---|
| `model` | Yes | A realtime model id (`stt_realtime`, `speech_to_speech`, or `live_translation`). |
| `sourceLanguage` | No | Optional BCP-47 spoken input language (e.g. `km-KH`, `en-US`, ≤32 chars). `language` and `source_language` are accepted as aliases. |
| `targetLanguage` | No | Optional BCP-47 target language for `live_translation` (e.g. `en`, `km-KH`, `ja`, ≤32 chars). `target_language` is also accepted. |
| `instructions` | No | Optional custom session instructions (≤2000 chars). When omitted on a `live_translation` model, the gateway automatically generates a strict simultaneous-interpreter prompt for the source/target languages. |
| `sampleRate` | No | Optional PCM16 mono sample rate in Hz (`8000`–`96000`). Validated against the model's adapter before minting (e.g. `16000` for Smean live STT). |
| `voice` | No | Optional voice id for spoken output (`speech_to_speech` / `live_translation`), validated against the model's `voices`. |

```bash
curl -X POST "https://gateway.rayucode.com/v1/realtime/ticket" \
  -H "Authorization: Bearer $RAYU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "rayu-translate-live",
    "sourceLanguage": "km-KH",
    "targetLanguage": "en",
    "voice": "alloy"
  }'
```

```python
import os
import requests

ticket_res = requests.post(
    "https://gateway.rayucode.com/v1/realtime/ticket",
    headers={"Authorization": f"Bearer {os.environ['RAYU_API_KEY']}"},
    json={
        "model": "rayu-translate-live",
        "sourceLanguage": "km-KH",
        "targetLanguage": "en",
        "voice": "alloy",
    },
    timeout=15,
)
ticket_res.raise_for_status()
ticket_data = ticket_res.json()
ws_url = f"wss://gateway.rayucode.com{ticket_data['url']}?ticket={ticket_data['ticket']}"
```

```ts
const ticketRes = await fetch("https://gateway.rayucode.com/v1/realtime/ticket", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.RAYU_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "rayu-translate-live",
    sourceLanguage: "km-KH",
    targetLanguage: "en",
    voice: "alloy",
  }),
});
if (!ticketRes.ok) throw new Error(await ticketRes.text());
const { ticket, url } = await ticketRes.json();
const wsUrl = `wss://gateway.rayucode.com${url}?ticket=${ticket}`;
```

Ticket response:

```json
{
  "ticket": "8f3c…(64-hex-chars)",
  "expiresInSeconds": 30,
  "model": "rayu-translate-live",
  "operation": "live_translation",
  "url": "/v1/realtime"
}
```

### Step 2: Unified WebSocket event protocol

Audio travels as **base64-encoded 16-bit signed little-endian PCM mono
(`pcm16`)** inside JSON text frames. Use the `sampleRate` reported in
`session.ready` (typically `16000` Hz for `stt_realtime` or `24000` Hz for
`speech_to_speech` / `live_translation`).

#### Client → Gateway events

| `type` | Payload | Purpose |
|---|---|---|
| `session.configure` | `{"type":"session.configure","voice":"alloy","sourceLanguage":"km-KH","targetLanguage":"ja","instructions":"…"}` | Optional mid-session update (for example switching `targetLanguage` or `voice` without reconnecting). |
| `input.audio` | `{"type":"input.audio","audio":"<base64-pcm16>"}` | Stream a chunk of caller microphone PCM16 audio (recommended 100–250 ms per chunk). |
| `input.commit` | `{"type":"input.commit"}` | Signal end of an utterance (flushes the buffer / requests a response or final transcript). |
| `session.close` | `{"type":"session.close"}` | Gracefully finish and settle the session. |

#### Gateway → Client events

| `type` | Payload | Meaning |
|---|---|---|
| `session.ready` | `{"type":"session.ready","model":"…","sessionId":"…","operation":"live_translation","sampleRate":24000,"language":"km-KH","targetLanguage":"en","supportsPartials":true}` | Upstream session is open and ready to receive `input.audio`. |
| `transcript.delta` | `{"type":"transcript.delta","delta":"…"}` or `{"type":"transcript.delta","delta":"…","isPartial":true,"replace":true}` | Incremental text delta. When `isPartial: true` and `replace: true`, **replace** the current provisional caption line instead of appending. |
| `transcript.done` | `{"type":"transcript.done","text":"…"}` | Committed final text for an utterance. |
| `output.audio` | `{"type":"output.audio","audio":"<base64-pcm16>"}` | Synthesized / translated PCM16 audio chunk to play back (`speech_to_speech` & `live_translation`). |
| `output.done` | `{"type":"output.done"}` | Upstream finished speaking for the current turn. |
| `usage` | `{"type":"usage","inputSeconds":15.2,"outputSeconds":8.4,"billableTokens":640}` | Periodic running usage & final summary emitted before close. |
| `error` | `{"type":"error","message":"…","rayuCode":"…"}` | Non-fatal or session error with a stable machine code. |

---

### Complete example: Live Translation (Node.js & Python)

This example mints a ticket for a `live_translation` model, streams a 16-bit
mono PCM file (or microphone chunks), receives translated text and translated
PCM16 audio, and switches `targetLanguage` mid-session:

```ts
import fs from "node:fs";
import WebSocket from "ws";

const API_KEY = process.env.RAYU_API_KEY!;
const GATEWAY_HTTP = "https://gateway.rayucode.com";
const GATEWAY_WS = "wss://gateway.rayucode.com";

async function runLiveTranslation(pcmFilePath: string) {
  // 1. Mint a single-use ticket (keep API_KEY server-side)
  const ticketRes = await fetch(`${GATEWAY_HTTP}/v1/realtime/ticket`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "rayu-translate-live",
      sourceLanguage: "km-KH",
      targetLanguage: "en",
      voice: "alloy",
    }),
  });
  if (!ticketRes.ok) throw new Error(await ticketRes.text());
  const { ticket, url } = await ticketRes.json();

  // 2. Connect to the unified Rayu realtime WebSocket
  const ws = new WebSocket(`${GATEWAY_WS}${url}?ticket=${ticket}`);
  const outputChunks: Buffer[] = [];

  ws.on("message", (raw) => {
    const ev = JSON.parse(raw.toString());
    switch (ev.type) {
      case "session.ready": {
        console.log("Session ready:", ev);
        // Stream PCM16 audio in ~200ms chunks (24kHz * 2 bytes * 0.2s = 9600 bytes)
        const pcm = fs.readFileSync(pcmFilePath);
        const chunkBytes = Math.floor((ev.sampleRate ?? 24000) * 2 * 0.2);
        for (let offset = 0; offset < pcm.length; offset += chunkBytes) {
          const slice = pcm.subarray(offset, offset + chunkBytes);
          ws.send(JSON.stringify({ type: "input.audio", audio: slice.toString("base64") }));
        }
        ws.send(JSON.stringify({ type: "input.commit" }));
        break;
      }
      case "transcript.delta":
        if (ev.isPartial && ev.replace) {
          process.stdout.write(`\r[partial] ${ev.delta}`);
        } else {
          process.stdout.write(ev.delta);
        }
        break;
      case "transcript.done":
        console.log("\n[final]", ev.text);
        break;
      case "output.audio":
        outputChunks.push(Buffer.from(ev.audio, "base64"));
        break;
      case "output.done":
        fs.writeFileSync("translated-output.pcm", Buffer.concat(outputChunks));
        // Optional: switch target language mid-session without reconnecting:
        // ws.send(JSON.stringify({ type: "session.configure", targetLanguage: "ja" }));
        ws.send(JSON.stringify({ type: "session.close" }));
        break;
      case "usage":
        console.log("Usage:", ev);
        break;
      case "error":
        console.error("Realtime error:", ev.rayuCode, ev.message);
        break;
    }
  });

  ws.on("close", (code, reason) => {
    console.log("Closed:", code, reason.toString());
  });
}

runLiveTranslation("input-24k-pcm16.pcm");
```

```python
import asyncio
import base64
import json
import os
import requests
import websockets

API_KEY = os.environ["RAYU_API_KEY"]
GATEWAY_HTTP = "https://gateway.rayucode.com"
GATEWAY_WS = "wss://gateway.rayucode.com"


async def run_live_translation(pcm_path: str) -> None:
    # 1. Mint a single-use ticket (keep API_KEY server-side)
    res = requests.post(
        f"{GATEWAY_HTTP}/v1/realtime/ticket",
        headers={"Authorization": f"Bearer {API_KEY}"},
        json={
            "model": "rayu-translate-live",
            "sourceLanguage": "km-KH",
            "targetLanguage": "en",
            "voice": "alloy",
        },
        timeout=15,
    )
    res.raise_for_status()
    ticket = res.json()
    ws_url = f"{GATEWAY_WS}{ticket['url']}?ticket={ticket['ticket']}"

    output_audio = bytearray()

    async with websockets.connect(ws_url) as ws:
        async for raw in ws:
            ev = json.loads(raw)
            ev_type = ev.get("type")

            if ev_type == "session.ready":
                sample_rate = ev.get("sampleRate", 24000)
                chunk_bytes = int(sample_rate * 2 * 0.2)  # 200 ms of PCM16 mono
                with open(pcm_path, "rb") as f:
                    while chunk := f.read(chunk_bytes):
                        await ws.send(json.dumps({
                            "type": "input.audio",
                            "audio": base64.b64encode(chunk).decode("ascii"),
                        }))
                await ws.send(json.dumps({"type": "input.commit"}))

            elif ev_type == "transcript.delta":
                if ev.get("isPartial") and ev.get("replace"):
                    print(f"\r[partial] {ev['delta']}", end="", flush=True)
                else:
                    print(ev["delta"], end="", flush=True)

            elif ev_type == "transcript.done":
                print(f"\n[final] {ev['text']}")

            elif ev_type == "output.audio":
                output_audio.extend(base64.b64decode(ev["audio"]))

            elif ev_type == "output.done":
                with open("translated-output.pcm", "wb") as out:
                    out.write(output_audio)
                await ws.send(json.dumps({"type": "session.close"}))

            elif ev_type == "usage":
                print("Usage:", ev)

            elif ev_type == "error":
                print("Realtime error:", ev.get("rayuCode"), ev.get("message"))


asyncio.run(run_live_translation("input-24k-pcm16.pcm"))
```

### Complete example: Live Streaming STT (`stt_realtime`, e.g. Smean Realtime)

To stream live microphone transcription (captions only, no spoken output),
mint the ticket with an `stt_realtime` model such as `rayu-stt-smean-stream`
and `sampleRate: 16000`:

```ts
import fs from "node:fs";
import WebSocket from "ws";

const ticketRes = await fetch("https://gateway.rayucode.com/v1/realtime/ticket", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.RAYU_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "rayu-stt-smean-stream",
    language: "km-KH",
    sampleRate: 16000,
  }),
});
if (!ticketRes.ok) throw new Error(await ticketRes.text());
const { ticket, url } = await ticketRes.json();

const ws = new WebSocket(`wss://gateway.rayucode.com${url}?ticket=${ticket}`);

ws.on("message", (raw) => {
  const ev = JSON.parse(raw.toString());
  if (ev.type === "session.ready") {
    const pcm = fs.readFileSync("speech-16k-pcm16.pcm");
    const chunkBytes = 16000 * 2 * 0.25; // 250ms chunks at 16 kHz PCM16LE mono
    for (let i = 0; i < pcm.length; i += chunkBytes) {
      ws.send(JSON.stringify({
        type: "input.audio",
        audio: pcm.subarray(i, i + chunkBytes).toString("base64"),
      }));
    }
    // Single-shot streaming STT models finalize after input.commit
    ws.send(JSON.stringify({ type: "input.commit" }));
  } else if (ev.type === "transcript.delta" && ev.isPartial && ev.replace) {
    process.stdout.write(`\r${ev.delta}`);
  } else if (ev.type === "transcript.done") {
    console.log(`\nFinal: ${ev.text}`);
  } else if (ev.type === "usage") {
    console.log("Usage:", ev);
  }
});
```

> **Single-shot `stt_realtime` note:** Some streaming STT providers (including
> Smean Speech v2.5) finalize the stream when you send `input.commit`. Sending
> more `input.audio` after `input.commit` returns an error event with
> `rayuCode: "realtime_session_finalized"` without charging you — open a new
> session for the next recording.

### WebSocket close codes

| Close code | Meaning | Recommended client action |
|---:|---|---|
| `1000` | Normal close (`session.close` or upstream clean end) | Session complete. |
| `4001` | Account ran out of credits mid-session | **Do not retry** until credits are topped up. |
| `4002` | Session reached its maximum duration limit | Open a new ticket/session to continue. |
| `4003` | Closed due to inactivity (idle timeout) | Open a new ticket/session when audio resumes. |
| `4004` | Upstream provider failed | Retry with exponential backoff. |

---

## Billing, limits, and error codes

### How audio is billed

- Every audio model is priced **per second** (separate `creditsPerInputSecond`
  and `creditsPerOutputSecond` rates published in `GET /v1/models?modality=audio`).
- **Batch STT** probes the audio header before calling upstream, holds an
  estimate, and settles against the provider's authoritative duration once
  finished. Failed requests settle `0`.
- **Batch TTS** estimates duration from input text length, then settles against
  the actual generated audio duration.
- **Realtime (`/v1/realtime`)** bills continuously in periodic ticks based on
  exact PCM16 byte counts (`bytes / (sampleRate * 2)`), emitting `usage` events
  as the session runs and a final `usage` summary before closing.
- Each account may hold up to **3 concurrent realtime sessions** at once
  (exceeding it returns `429 realtime_too_many_sessions`).

### Audio & realtime error codes

In addition to the standard `401`, `403`, and `429` limits documented in
[API keys and the Rayu API](./15-api-keys.md#error-codes), audio endpoints return
stable machine codes:

| HTTP | Code | Meaning |
|---:|---|---|
| `400` | `audio_unsupported_type` | Uploaded file magic bytes are not a supported audio container. |
| `400` | `audio_codec_not_supported` | Container is not accepted by this specific model (`inCodecs`). |
| `400` | `audio_streaming_not_supported` | Model does not support `stream=true` on `/v1/audio/transcriptions`; omit `stream` or use an `stt_realtime` model. |
| `400` | `audio_unknown_voice` | Requested `voice` is not in the model's configured `voices` list. |
| `400` | `audio_wrong_operation` | You sent an STT model to `/v1/audio/speech` (or vice versa / batch model to `/v1/realtime/ticket`). |
| `400` | `realtime_invalid_sample_rate` | `sampleRate` is outside `8000`–`96000` Hz or unsupported by the model's provider. |
| `400` | `realtime_invalid_target_language` | `targetLanguage` exceeds 32 characters. |
| `400` | `realtime_invalid_instructions` | `instructions` exceeds 2000 characters. |
| `401` | `realtime_bad_ticket` | Realtime ticket is unknown, expired (>30s), or already redeemed. |
| `403` | `audio_model_unavailable` | Model is outside your plan or outside this API key's `allowedModels`. |
| `413` | `audio_file_too_large` / `audio_too_long` | File exceeds the model's `maxBytes` or `maxDurationSeconds` limit. |
| `429` | `realtime_too_many_sessions` | Account is already at the 3 concurrent realtime session cap. |

## Related

- [API keys and the Rayu API](./15-api-keys.md) — creating keys, allowlists, rate limits, and chat SDKs
- [Credits and limits](./19-credits-and-limits.md) — allowances, pacing, and pay-as-you-go top-ups
- [Media generation](./32-media-generation.md) — image and video generation guides
