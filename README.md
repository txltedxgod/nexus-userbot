# Nexus Userbot

[English](README.md) · [Українська](README.uk.md)

Modular **Telethon** Telegram userbot (`main.py` -> `nexus.client.NexusClient`) with SQLite KV storage, dynamic module loading, and 13 command modules.

---

## Modules

Includes 13 modules under `nexus/modules/`: `admin`, `ai_assistant`, `automation`, `core` (`.reload`), `crypto`, `dev`, `info`, `media`, `notes`, `security`, `stealth`, `text_tools`, `utility`.

> **Note**: `ai_assistant` requires `GEMINI_API_KEY` for live LLM queries (otherwise returns local fallback responses), and `media` re-uploads media without `ffmpeg` transcoding.

## Quick Start

```bash
pip install -r requirements.txt
cp .env.example .env
# Set API_ID and API_HASH in .env
python main.py
```

## Testing

```bash
python -m unittest discover tests
```

## License

[MIT](LICENSE)
