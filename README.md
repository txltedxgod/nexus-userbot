# nexus-userbot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/nexus-userbot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/nexus-userbot/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Modular **Telethon** Telegram userbot (`main.py` -> `nexus.client.NexusClient`) with SQLite KV storage, dynamic module loading, and 13 command modules.

## Highlights

- **Focused Python codebase** — structured around `MODULES.md`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
MODULES.md
assets/ (demo.gif, demo.mp4)
main.py
nexus/ (__init__.py, client.py, config.py, database.py...)
pyproject.toml
requirements.txt
tests/ (test_admin.py, test_ai_assistant.py, test_crypto.py, test_database.py...)
```

## Quick start

```bash
pip install -r requirements.txt
python main.py
```

## Testing

```bash
python -m unittest discover tests
```

## License

[MIT](LICENSE)
