# AI YouTube Media Manager

A self-hosted YouTube media manager with AI-powered semantic search, natural language chat, and 320kbps music downloads. Runs entirely on your machine — no subscriptions, no cloud lock-in.

![Docker](https://img.shields.io/badge/Docker-ready-blue) ![Podman](https://img.shields.io/badge/Podman-compatible-purple) ![License](https://img.shields.io/badge/license-MIT-green)

---

## Features

- **Download** YouTube videos and playlists in any format
- **YouTube Music** — download playlists and tracks as 320kbps MP3 with embedded artwork and ID3 tags
- **Library** with built-in playback, resume positions, and metadata
- **YouTube Search** with one-click download
- **Channel Subscriptions** with optional auto-download
- **AI Semantic Search** — find content by meaning, not just keywords
- **AI Chat** — ask natural language questions: *"What Python tutorials do I have?"*
- **"More like this"** — vector similarity to surface related content
- **Runs 100% locally** — Ollama + Mistral 7B by default, or plug in Gemini / OpenAI / Anthropic

---

## Requirements

- **Docker** (Desktop on Mac/Windows, Engine + Compose on Linux) **or Podman** — both work identically
- 8 GB+ RAM (Mistral 7B needs ~5 GB; use a smaller model on tighter hardware)
- ~5 GB disk for AI models on first run (downloaded automatically)

> **Podman users:** substitute `podman compose` for `docker compose` in every command below.

---

## Quick Start

```bash
# 1. Grab the two config files
curl -O https://raw.githubusercontent.com/Senor-Espana-Consulting/ai-youtube-media-manager/main/docker-compose.yml
curl -O https://raw.githubusercontent.com/Senor-Espana-Consulting/ai-youtube-media-manager/main/.env.example

# 2. Create your local config
cp .env.example .env
# Open .env and set LLM_PROVIDER + any API keys you want to use

# 3. Start everything
docker compose up -d
```

The first run downloads the Ollama AI models (~4.3 GB total). Watch progress with:

```bash
docker compose logs ollama-init -f
```

Once `Models pulled successfully` appears, open **http://localhost:5173**.

---

## LLM Provider Options

The app supports four AI providers. Set `LLM_PROVIDER` in your `.env`:

| Provider | `LLM_PROVIDER` value | API key required | Notes |
|---|---|---|---|
| Ollama (local) | `ollama` | No | Default — fully private, runs on your machine |
| Google Gemini | `gemini` | Yes | Free tier available at aistudio.google.com |
| OpenAI | `openai` | Yes | GPT-4o-mini recommended for cost |
| Anthropic | `anthropic` | Yes | Claude Haiku for speed, Sonnet/Opus for quality |

You can also set `LLM_FALLBACK_PROVIDER` to a second provider that kicks in automatically if the primary is unavailable.

---

## Access

| Service | URL |
|---|---|
| App | http://localhost:5173 |
| API docs | http://localhost:8000/docs |
| Qdrant UI | http://localhost:6333/dashboard |
| Ollama | http://localhost:11434 |

---

## Data

All downloads and database files are stored in `./data/` next to your `docker-compose.yml`. This directory is never touched by updates — your library persists across restarts and version upgrades.

```
./data/
├── downloads/   — video and audio files
├── db/          — SQLite database
├── qdrant/      — vector search index
└── ollama/      — AI model weights
```

---

## Pinning a Specific Version

By default `docker compose up` pulls the `latest` images. To lock to a specific release:

```bash
APP_VERSION=v1.0.0 docker compose up -d
```

All available versions: [GitHub Releases](https://github.com/Senor-Espana-Consulting/ai-youtube-media-manager/releases)

---

## Updating

```bash
docker compose pull          # fetch latest images
docker compose up -d         # restart with new images
```

Your `./data/` directory is untouched.

---

## GPU Acceleration (Linux)

Uncomment the GPU block in `docker-compose.yml` under the `ollama` service:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| App won't load | Wait for `ollama-init` to finish: `docker compose logs ollama-init -f` |
| AI features broken | Check: `docker compose logs backend \| grep -i rag` |
| Port already in use | Edit the left-hand port numbers in `docker-compose.yml` (e.g. `"8080:8000"`) |
| Out of disk space | Downloads are in `./data/downloads/` — delete files there directly |
| Reset AI index | `docker compose down && rm -rf ./data/qdrant && docker compose up -d` |
| Start completely fresh | `docker compose down && rm -rf ./data && docker compose up -d` |

---

## Architecture

```
Browser → React (5173) → FastAPI (8000) → SQLite + Qdrant (6333)
                                        ↘ Ollama (11434) or cloud LLM API
```

Five containers, zero external dependencies beyond the LLM API key of your choice.

---

*Built by [Senor Espana Consulting](https://github.com/Senor-Espana-Consulting)*
