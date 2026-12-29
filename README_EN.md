<h1 align="center"><img src="docs/readme/cover.svg" width="100%" alt="JARVIS-OS"/></h1>

<p align="center"><a href="README.md">简体中文</a>　 /　 <b>English</b></p>

<p align="center"><strong>A desktop AI assistant that remembers project preferences, schedules reminders and checks permissions before calling tools.</strong></p>

<p align="center"><a href="#quick-start">Quick start</a> · <a href="#configuration">Configuration</a> · <a href="#architecture">Architecture</a> · <a href="#api-reference">API</a> · <a href="LICENSE">MIT</a></p>

## Demo

![A simulated conversation about pnpm, a reminder and permission to run tests](docs/readme/demo.gif)

*Scripted conversation in the [cockpit UI](ui/cockpit). No model ran and no reminder was scheduled.* [Still image](docs/readme/preview.png)

| Try saying | What to explore |
| --- | --- |
| “Remember that this project uses pnpm.” | How [conversation context](src/conversation) feeds [long-term memory](src/memory). |
| “Remind me to run tests tomorrow at 3 pm.” | How [reminders](src/reminders) and [initiative](src/initiative) determine when to speak up. |
| “Show me the command before running it.” | How the [tool runtime](src/tool-runtime) applies [safety policies](src/safety). |

## Quick start

Install Git, Node.js and pnpm. From a fresh directory, run the following commands.

```powershell
git clone https://github.com/lowpoint01/JARVIS-OS.git
cd JARVIS-OS
pnpm install
pnpm dev:gateway
```

Open the [cockpit](http://127.0.0.1:31888/) and check [gateway readiness](http://127.0.0.1:31888/readyz). If the UI loads but chat stalls, check [model status](http://127.0.0.1:31888/models/status) and the provider settings below.

> The gateway listens on the local machine by default. External models and speech services can receive request data. Review your provider settings before using private information.

## Configuration

For Kimi chat and Doubao embeddings, set `JARVIS_MOONSHOT_API_KEY` and `JARVIS_VOLCENGINE_API_KEY` in your environment. Alternatively, copy `configs/secrets.local.yaml.example` to `configs/secrets.local.yaml` or enable local OpenClaw configuration import in `configs/config.yaml`.

```yaml
moonshotApiKey: sk-...
volcengineApiKey: ...
asrCudaDllDirs: []
```

On Windows, set `asrCudaDllDirs` or `JARVIS_ASR_CUDA_DLL_DIRS` if faster-whisper cannot find the CUDA libraries. Keep credentials in the ignored local file or environment. Never commit provider keys, private memories, recordings or model caches.

<details>
<summary>PowerShell service controls and diagnostic commands</summary>

Choose commands individually. The service and voice scripts use PowerShell.

```powershell
pnpm service:start
pnpm service:status
pnpm service:stop
pnpm voice:start
pnpm voice:status
pnpm voice:stop
pnpm check:runtime
pnpm check:backend
pnpm check:full
pnpm check:enterprise
```

```powershell
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/readyz
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/health
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/perception/status
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/models/status
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/voice/status
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/voice/devices
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/briefing
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/self/model
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/enterprise/readiness
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:31888/tools/list
```

</details>

## Architecture

```mermaid
flowchart LR
  UI[Desktop cockpit] <--> G[HTTP and WebSocket gateway]
  G --> C[Conversation]
  C <--> M[Long-term memory]
  C --> L[Model router]
  C --> P[Safety checks]
  P --> T[Tool runtime]
  R[Reminders] --> I[Initiative]
  I --> G
  V[Voice] <--> G
```

| Path | How it works |
| --- | --- |
| Chat | The gateway accepts text, the conversation layer recalls context and the model router selects a provider. Events stream back to the cockpit. |
| Memory | The assistant redacts and classifies incoming information, generates embeddings and keeps a local index with Markdown mirrors. |
| Voice | Speech capture feeds local faster-whisper transcription. Text goes through the conversation pipeline and can be read aloud. |
| Proactive tasks | Reminders, current context and initiative rules inform when to notify the user. |
| Maintenance | Preflight checks, diagnostics and repair plans expose component status. The world model links entities and reflection records past decisions. |

Browse the [source tree](src), [gateway](src/gateway), [voice pipeline](src/voice), [self-checks](src/self) and [design notes in Chinese](docs).

## API reference

Use `http://127.0.0.1:31888` as the HTTP base URL.

| Area | Endpoints |
| --- | --- |
| Chat | `POST /chat` |
| Embeddings | `POST /embeddings` |
| Store memory | `POST /memory/store` |
| Recall memory | `POST /memory/recall` |
| Model status | `GET /models/status` |
| Probe models | `POST /models/probe` |
| Voice status | `GET /voice/status` |
| Audio devices | `GET /voice/devices` |
| Speak | `POST /voice/speak` |
| Transcribe audio | `POST /voice/transcribe?language=zh-CN` |
| Listen once | `POST /voice/listen` |
| Briefing | `GET /briefing` |
| Diagnostics | `GET /self/diagnose` |
| Self model | `GET /self/model` |
| Preflight | `GET /self/preflight` |
| Repair plan | `GET /self/repair-plan` |
| Readiness | `GET /enterprise/readiness` |
| Recent events | `GET /events/recent` |
| Live events | `ws://127.0.0.1:31888/events` |


## Tools

Inspect `GET /tools/list` before calling a tool through `POST /tools/call`. Review file and shell operations carefully before approving them.

<details>
<summary>Tool names by subsystem</summary>

- `memory.vault_status`
- `initiative.status`
- `initiative.tick`
- `files.search`
- `files.read`
- `files.backup`
- `powershell.run`
- `world.upsert_entity`
- `world.find`
- `world.link`
- `world.snapshot`
- `reflection.record`
- `reflection.find`
- `reflection.list`
- `model.status`
- `model.probe`
- `self.model`
- `self.preflight`
- `self.repair_plan`
- `voice.status`
- `voice.devices`
- `voice.transcribe_audio`
- `voice.speak`
- `voice.tts_probe`
- `voice.listen_once`
- `maintenance.status`
- `maintenance.prune_full_check`
- `briefing.generate`
- `enterprise.readiness`

</details>

## License

[MIT](LICENSE)
