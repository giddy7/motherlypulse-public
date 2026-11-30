# Technical Documentation

## Runtime and Entry Points

The core application uses Python 3.10 or newer and standard-library modules for the bot, API, SQLite persistence, HTTP calls, JSON, and deterministic safety logic. Optional evaluation and risk-prediction tooling uses the packages in `requirements.txt`.

```bash
python -m motherlypulse_app.cli
python -m motherlypulse_app.server
python -m motherlypulse_app --serve 8080
python run_telegram_bot.py
```

The HTTP API exposes `GET /health` and `POST /api/chat`. The Telegram entry point requires `TELEGRAM_BOT_TOKEN`. The default AI backend is disabled and does not require model weights or an inference server.

## Configuration

Supported configuration is documented in `.env.example` and includes `TELEGRAM_BOT_TOKEN`, `MOTHERLYPULSE_DB_PATH`, `AI_MODEL_BACKEND`, `AI_MODEL_ENDPOINT`, `AI_MODEL_API_FORMAT`, `AI_MODEL_API_KEY`, and `AI_MODEL_TIMEOUT`. Secrets must be provided through the environment or an operator-managed secret store.

## Persistence and Deletion

`UserStore` creates SQLite tables for users and reminders, enables foreign keys and WAL mode, stores consent and profile state, and exposes deletion methods. The Telegram `/delete` workflow asks for confirmation before deleting the user and associated reminders. This is application-level deletion; retention in backups, logs, or external services depends on deployment configuration.

## Testing Boundaries

The `motherlypulse_app/tests/` suite covers deterministic logic, Telegram workflows, API behavior, fallbacks, reminders, and model connector behavior with mocks. Offline model CSVs evaluate a fixed benchmark. Neither test suite is a clinical trial, native-speaker certification, or proof of production uptime.

## Licensing and Third-Party Components

The repository's original code is MIT-licensed. Gemma, Hugging Face model artefacts, Telegram, Docker images, clinical source documents, and any external datasets have separate terms. Maintainers should verify those terms before redistributing weights, derived data, or deployment images.
