# System Architecture

## Runtime Flow

```text
Telegram / HTTP API / CLI
            |
            v
DynamicTriageClassifier
      | emergency
      v
Fixed escalation guidance and 112 instruction

priority or routine
            |
            v
PassageRetriever -> MotherlyPulseAssistant -> AIModelConnector (optional)
                                      |
                                      v
                           ClinicalInvariantValidator
                              | pass       | fail
                              v            v
                       model response   deterministic passage
```

## Components

| Component | Responsibility | Source |
| --- | --- | --- |
| `DynamicTriageClassifier` | Multilingual keyword and fuzzy-rule urgency classification | `motherlypulse_app/classifier.py` |
| `MotherlyPulseAssistant` | Response orchestration and language-aware fallback flow | `motherlypulse_app/assistant.py` |
| `PassageRetriever` | TF-IDF retrieval over curated passages | `motherlypulse_app/retriever.py` |
| `AIModelConnector` | Disabled, mock, local, and remote model backends | `motherlypulse_app/ai_connector.py` |
| `ClinicalInvariantValidator` | Prefix, contraindication, numeric, and emergency checks | `motherlypulse_app/ai_connector.py` |
| `TelegramBotHandler` | Registration, commands, callbacks, reminders, and Telegram polling | `motherlypulse_app/telegram_bot.py` |
| `UserStore` | SQLite schema, consent, profiles, reminders, and deletion | `motherlypulse_app/user_store.py` |
| `LocationService` | Facility and immunization-centre lookup | `motherlypulse_app/location_service.py` |
| `ReminderEngine` | Appointment, medication, and vaccination scheduling | `motherlypulse_app/reminders.py` |

## Deployment Boundary

The repository contains Docker templates for a bot container and an optional internal `llama.cpp` service. The `.env.example` file defaults to `AI_MODEL_BACKEND=disabled`. Any remote endpoint, Telegram token, database path, backup policy, and access-control configuration is operator-owned and must be supplied outside source control.

The standalone maternal risk predictor is not called by the Telegram assistant. The WhatsApp adapter is a scaffold and is not represented as an operational channel.
