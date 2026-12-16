# Nexus Userbot

[English](README.md) · [Українська](README.uk.md)

Модульний Telegram-юзербот на **Telethon** (`main.py` -> `nexus.client.NexusClient`) із SQLite KV-сховищем, динамічним завантаженням модулів і 13 модулями команд.

---

## Модулі

Містить 13 модулів у `nexus/modules/`: `admin`, `ai_assistant`, `automation`, `core` (`.reload`), `crypto`, `dev`, `info`, `media`, `notes`, `security`, `stealth`, `text_tools`, `utility`.

> **Примітка**: Модуль `ai_assistant` потребує `GEMINI_API_KEY` для живих запитів до LLM (без нього повертає локальні заглушки), а `media` надсилає медіа без перекодування через `ffmpeg`.

## Швидкий старт

```bash
pip install -r requirements.txt
cp .env.example .env
# Вкажіть API_ID та API_HASH у .env
python main.py
```

## Тестування

```bash
python -m unittest discover tests
```

## Ліцензія

[MIT](LICENSE)
