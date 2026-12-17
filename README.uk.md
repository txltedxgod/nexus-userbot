# nexus-userbot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/nexus-userbot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/nexus-userbot/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Модульний Telegram-юзербот на **Telethon** (`main.py` -> `nexus.client.NexusClient`) із SQLite KV-сховищем, динамічним завантаженням модулів і 13 модулями команд.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `MODULES.md`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
MODULES.md
assets/ (demo.gif, demo.mp4)
main.py
nexus/ (__init__.py, client.py, config.py, database.py...)
pyproject.toml
requirements.txt
tests/ (test_admin.py, test_ai_assistant.py, test_crypto.py, test_database.py...)
```

## Швидкий старт

```bash
pip install -r requirements.txt
python main.py
```

## Тестування

```bash
python -m unittest discover tests
```

## Ліцензія

[MIT](LICENSE)
