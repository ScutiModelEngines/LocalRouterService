# LocalRouterService

Docker Compose stack for the LocalRouter model router. Built from `../LocalRouter`, with optional `ollama` and `bitnet` sidecars behind one published port `29656`.

## Commands (from this folder)

- Start the router only: `docker compose up -d --build`
- With Ollama sidecar: `docker compose --profile ollama up -d --build`
- With bitnet.cpp sidecar: `docker compose --profile bitnet up -d --build`
- Both sidecars: `docker compose --profile ollama --profile bitnet up -d --build`
- Everything that runs on a CPU (Ollama, bitnet and every CPU worker): `docker compose --profile cpu up -d --build`
- Everything, with an NVIDIA GPU: `docker compose -f docker-compose.yml -f docker-compose.gpu.yml --profile cpu --profile gpu up -d --build`
- One worker only: `docker compose --profile whisper up -d --build` (profiles `whisper`, `moonshine`, `piper`, `paradee`, `tesseract`, `paddle`; GPU only: `embed`, `rerank`, `kitten2`, `tem`, `audio8`, `ming3`, `sglang`)
- Stop: `docker compose --profile cpu --profile gpu --profile bitnet down`

`run.bat` offers the same as a menu. Copy `.env.example` to `.env` and edit before the first start. Health is `GET /health` on port `29656` without auth.

## Hosting: the same stack on four kinds of machine

The router reads the machine it runs on and refuses what does not fit: a build that needs more memory, a GPU or a CPU flag the host lacks cannot be downloaded (HTTP 409), and the admin Models page shows why. So the same files serve every host.

| Host | Start | What runs |
|---|---|---|
| Server or PC **without** a GPU | `--profile cpu` | Chat and decision through Ollama on the CPU, bitnet, transcription, speech and OCR CPU workers |
| Server or PC **with** an NVIDIA GPU | `-f docker-compose.gpu.yml --profile cpu --profile gpu` | The above, Ollama on the GPU, plus the GPU workers (profile `gpu`) |

Rules and limits:

- **GPU hosts need the NVIDIA driver and Container Toolkit** (Linux), or Docker Desktop with WSL2 and the NVIDIA driver (Windows). Check with `docker run --rm --gpus all python:3.12-slim nvidia-smi`. Without the GPU override, the router sees no GPU and blocks GPU builds.
- **Windows PC memory.** Docker Desktop gives containers the WSL2 VM's memory, by default half of the PC. The router measures that, not the whole PC. Raise it in `%UserProfile%\\.wslconfig` (`memory=`) if a build is refused for memory.
- **Ollama on the host instead of in a container** (PC with Ollama already installed): skip the `ollama` profile and set the Ollama URL on the admin Settings page to `http://host.docker.internal:11434`.
- **Several slots share the machine.** The router adds up every filled slot against total memory (and VRAM) and refuses an activation that would not fit.
- **Only one published port**, `29656`. Workers talk to the router over the compose network.
- **Native run without Docker** (development): `uv run python -m localrouter` from `../LocalRouter`; workers still run in Docker, and their addresses are set on the Settings page.

## First run

1. Copy `.env.example` to `.env`.
2. Run `docker compose --profile ollama up -d --build`.
3. Open `http://localhost:29656/health`.
4. The admin page is served by the router at `/`. First-run setup code prints to the router log (`docker compose logs router`).

## Claude Code and Codex setup

Create an API token on the admin page (Tokens; it is shown once). The chat slot needs a model that supports tools.

**Claude Code.** The base URL has no `/v1`. Every model name must be `chat`, or background calls get 404.

```powershell
$env:ANTHROPIC_BASE_URL = "http://localhost:29656"
$env:ANTHROPIC_AUTH_TOKEN = "lr_..."
$env:ANTHROPIC_MODEL = "chat"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL = "chat"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL = "chat"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "chat"
claude
```

**Codex.** In `~/.codex/config.toml`, and set `LOCALROUTER_TOKEN` to the token:

```toml
model = "chat"
model_provider = "localrouter"

[model_providers.localrouter]
name = "LocalRouter"
base_url = "http://localhost:29656/v1"
env_key = "LOCALROUTER_TOKEN"
wire_api = "responses"
```

## Ports

`29656` is the next free port in the other AI-related block (`29600–29899`).

## Deploy

`run.bat` option 4 copies the source to a server. Put `HOST=user@host` and `DEST=/path/on/server` in `deploy.local.ini` (git-ignored) first.
