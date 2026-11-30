# Deployment

## Public Deployment Assets

The repository includes sanitized templates for a Docker deployment:

- `Dockerfile` builds a non-root Python 3.11 container.
- `docker-compose.example.yml` describes a bot container, an optional internal `llama.cpp` service, persistent data, and model mounts.
- `.dockerignore` excludes environment files, databases, model binaries, and Git metadata.
- `deployment/` contains setup, service, backup, and inference-server templates. Some scripts reflect older bare-metal workflows and are not the canonical Compose path.

These files are examples. They do not contain credentials, private host paths, or a live production `.env`.

## Configuration

`.env.example` defaults to `AI_MODEL_BACKEND=disabled`, which is the recommended starting point for local evaluation. A remote backend requires an operator-managed endpoint and, where applicable, an API key. Never commit `.env`, Telegram tokens, Hugging Face tokens, database files, or backups.

## Runtime Topology

```text
Telegram API <-> bot container <-> internal llama.cpp container
                         |
                         v
                    SQLite volume
```

The bot performs triage, validation, retrieval, facility lookup, reminders, and SQLite access. The optional model service is not the emergency router. If it is unavailable or fails validation, the bot should return deterministic reference content.

## Data and Backups

SQLite is configured for WAL mode and stores user profiles and reminders. The repository contains backup helpers and example volume paths, but backup encryption, off-site retention, restore drills, permissions, and deletion from backups are operator responsibilities. A source checkout cannot prove the state of a private VPS or its current backup policy.

## Deployment Evidence

Historical reports describe VPS and canary experiments, including rollbacks and resource observations. Those records are preserved as evidence, not as a guarantee that the same deployment is currently live. Any formal submission should identify the exact commit, image digest, configuration, and test date for a deployment claim.

## Limitations

- Telegram permits only one active poller for a bot token; operators must prevent duplicate polling.
- CPU model inference can be slow and may time out under load.
- `/compare` requires a separate dual-model endpoint and is not guaranteed by the single-model Compose template.
- The WhatsApp adapter is a scaffold, not a production webhook.
- The standalone maternal risk predictor is not part of the Telegram deployment.
