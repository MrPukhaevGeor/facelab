# FaceLab

A small prototype for exposing an AI service through Telegram. The architecture separates the bot, HTTP API and persistent database.

- `api_server/`: FastAPI service and OpenAI adapter.
- `telegram_bot/`: aiogram 3 bot.
- `db_adapter/`: database models and SQLAlchemy integration.
- `common/`: shared configuration and logging.

## Local development

Requirements: Docker with Compose and credentials for the Telegram bot and OpenAI API.

```bash
cp .env.example .env
# Set TELEGRAM_BOT_TOKEN and OPENAI_API_KEY in .env.
docker compose up --build
```

The API health endpoint is http://localhost:8080/healthz. Send `/start` to the bot to check that it responds.

The default mode is polling; a webhook endpoint is available at `POST /bot/webhook`.

## Notes

This is a prototype, not a hardened public service. The Compose configuration is intended for local development. Do not expose the database port or use development credentials in production; keep API keys and bot tokens out of version control.
