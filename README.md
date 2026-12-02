# MotherlyPulse

MotherlyPulse is a multilingual maternal and infant health support system for Ondo State, Nigeria. It helps pregnant women, new mothers, and infant caregivers find understandable health information, recognize possible danger signs, locate nearby health facilities, and manage appointment, medication, and vaccination reminders through Telegram.

The project is designed as a safety-scaffolded support tool. It is not a diagnostic service, does not replace a clinician, and does not contact emergency services automatically.

## Project Overview

MotherlyPulse combines deterministic safety rules, curated clinical passages, optional language-model assistance, local facility data, and SQLite-backed user workflows. The default configuration is deterministic-only so the application can run without an AI service. Optional model backends are bounded by validation and deterministic fallback paths.

The complete capstone submission is available in the [`capstone_report/`](capstone_report/) directory, including the [full report](capstone_report/CAPSTONE_PROJECT_REPORT.md), [live Telegram bot](https://t.me/MotherlyPulse_bot), and [Google Drive model folder](https://drive.google.com/drive/folders/1UanyBJd-ILuFjrQpQvuKEBzZ6NzfyvrW?usp=drive_link).

## Problem Statement

Pregnant women and infant caregivers may face delayed recognition of danger signs, language barriers, missed appointments, uncertain access to nearby facilities, and unsafe health information. These problems are especially important when advice is delivered through a general-purpose conversational system without local context or explicit safety controls.

## Project Objectives

- Provide accessible maternal and infant health education in English, Yoruba, and Nigerian Pidgin.
- Detect configured emergency indicators before any generative model call.
- Ground routine and priority responses in a curated passage collection.
- Support facility discovery and care reminders for users in the Ondo State scope.
- Preserve an auditable distinction between automated checks, model evaluation, and clinical review.

## Proposed Solution

The application routes each message through deterministic triage first. Emergency-classified messages receive a fixed escalation response that tells the user to call Nigeria's 112 emergency number or seek urgent in-person care. Other messages can use retrieval and optional model generation, followed by invariant checks. When the model is disabled, unavailable, times out, or fails validation, the system returns a deterministic reference response.

## Key Features

- Telegram onboarding with language selection, consent, pregnancy or infant-care profile details, and deletion controls.
- Three urgency categories: `EMERGENCY`, `PRIORITY`, and `ROUTINE`.
- Curated maternal and infant health passages with deterministic fallback responses.
- Ondo State primary health-centre lookup by town, LGA, or shared coordinates.
- Appointment, medication, and routine infant immunization reminders.
- SQLite persistence with user-initiated profile and reminder deletion.
- Local HTTP API and CLI entry points for development and evaluation.
- Optional remote, local, or mock model backends. `disabled` is the safe default.

## How MotherlyPulse Works

1. A user sends a Telegram, HTTP, or CLI message.
2. `DynamicTriageClassifier` checks the message locally for configured danger signs.
3. Emergency results bypass model generation and return deterministic escalation guidance.
4. Priority and routine requests retrieve relevant passages and may be sent to an optional model backend.
5. `ClinicalInvariantValidator` checks model output for category prefixes, contraindicated advice, and emergency escalation requirements.
6. Invalid, unavailable, or timed-out model responses fall back to deterministic reference content.

## System Architecture

```text
Telegram / HTTP API / CLI
          |
          v
DynamicTriageClassifier
     | emergency
     v
Deterministic 112 escalation

priority or routine
          |
          v
PassageRetriever -> AIModelConnector (optional)
          |                 |
          +------> ClinicalInvariantValidator
                              |
                    validated response or
                    deterministic fallback
```

Detailed component boundaries and data flows are documented in [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md) and [docs/TECHNICAL_DOCUMENTATION.md](docs/TECHNICAL_DOCUMENTATION.md).

## Technology Stack

- Python 3.10 or newer.
- Python standard library for the core bot, API, SQLite storage, HTTP calls, and deterministic safety logic.
- `numpy`, `scipy`, `scikit-learn`, `pandas`, and `psutil` for evaluation and the standalone risk-prediction module.
- Docker and Docker Compose templates for optional VPS deployment.
- `google/gemma-2-2b-it` with a QLoRA adapter for the Chewie 1.2 research experiment.

## AI Model Development and Evaluation

Chewie 1.2 is a QLoRA adapter experiment based on `google/gemma-2-2b-it` at revision `299a8560bedf22ed1c72a8a11e7dce4a7f9f51f8`. The canonical experiment used 420 training records, 60 validation records, 80 optimizer steps, and a 135-item evaluation benchmark. The raw CSVs, notebook outputs, training log, adapter configuration, and checksums are preserved under `experiments/chewie_1_2_fresh_experiment/`.

The latest checked-in results are mixed. Fine-tuning improved triage-prefix compliance to 88.89% and strict safety to 79.26%, while Yoruba clinical safety was 68.89% and emergency escalation was 27/42, or 64.29%, on emergency items. These results do not establish clinical validity. The runtime therefore keeps deterministic triage and fallback logic independent of the model. See [models/MODEL_CARD_CHEWIE_1_2.md](models/MODEL_CARD_CHEWIE_1_2.md) and [docs/AI_MODEL_DOCUMENTATION.md](docs/AI_MODEL_DOCUMENTATION.md).

## Dataset and Data Sources

The conversational corpus contains 200 unique scenarios expanded into 600 language records: 420 training records, 60 validation records, and 120 held-out test records across English, Yoruba, and Nigerian Pidgin. A separate set of 15 fixed prompts is combined with the 120 test records to create the 135-item model benchmark. Clinical reference material includes WHO, Nigerian Federal Ministry of Health, UNICEF, NPHCDA, and Ondo State sources listed in the source register.

The standalone maternal risk-prediction module uses 30,000 synthetic ANC records. Those records are not real patient data and their metrics do not demonstrate clinical predictive validity. See [docs/DATASET_DOCUMENTATION.md](docs/DATASET_DOCUMENTATION.md).

## Implementation Status

| Area | Status | Evidence |
| --- | --- | --- |
| Deterministic triage, retrieval, fallbacks, SQLite storage | Implemented in source | `motherlypulse_app/` |
| Telegram workflows | Implemented and covered by tests | `telegram_bot.py` and `motherlypulse_app/tests/` |
| HTTP API and CLI | Implemented for local use | `server.py`, `cli.py` |
| Facility lookup and reminders | Implemented in source | `location_service.py`, `reminders.py` |
| Chewie 1.2 training and offline evaluation | Experimental evidence preserved | `experiments/`, `eval_results/` |
| VPS deployment | Templates and historical deployment evidence | `deployment/`, `docs/DEPLOYMENT.md` |
| WhatsApp integration | Scaffold only | `whatsapp_adapter.py` |
| Maternal risk prediction in Telegram | Standalone only | `maternal_risk_prediction/` |
| Yoruba and Nigerian Pidgin native-speaker review | Completed by the project team; evidence should be read with the review records | `docs/DATASET_DOCUMENTATION.md` |
| Independent clinical review | Outstanding | `docs/SAFETY_AND_VALIDATION.md` |

## Demonstration

The following user-provided Telegram screenshots demonstrate implemented interface flows. They are presentation evidence only and do not constitute clinical validation, safety certification, or proof that the live bot is continuously available.

### Onboarding and language selection

![MotherlyPulse onboarding](docs/assets/screenshots/motherlypulse-onboarding.jpeg)

The screenshot shows the onboarding language choice and the available English, Yoruba, and Nigerian Pidgin options.

### Facility discovery

![MotherlyPulse facility discovery](docs/assets/screenshots/motherlypulse-facility-discovery.jpeg)

The screenshot shows the facility discovery workflow returning health-facility information for an Ondo State location.

### Reminders

![MotherlyPulse reminders](docs/assets/screenshots/motherlypulse-reminders.jpeg)

The screenshot shows the reminder interaction used for maternal and infant-care scheduling.

### Main menu and language interface

![MotherlyPulse language selection](docs/assets/screenshots/motherlypulse-language-selection.jpeg)

![MotherlyPulse main menu](docs/assets/screenshots/motherlypulse-main-menu.jpeg)

These screenshots show the Telegram menu and language-selection interfaces. The screenshots are retained as supplied evidence and may include a demonstration account name.

## Safety, Privacy and Limitations

MotherlyPulse provides information and support, not diagnosis, prescribing, emergency dispatch, or a substitute for professional care. A detected emergency causes the application to display escalation guidance; it does not place a 112 call or notify a hospital on the user's behalf. Automated rules can miss symptoms, misclassify language, or fail on wording outside their coverage.

The application can store profile fields, consent state, language, dates, and reminders in SQLite. GPS coordinates may be used transiently for facility lookup. `/delete` is implemented to remove a user's stored profile and reminders. Deployment backups, external AI endpoints, credentials, retention, and access controls must be configured by the operator and are not guaranteed by the source repository. See [docs/SAFETY_AND_VALIDATION.md](docs/SAFETY_AND_VALIDATION.md).

## Installation and Usage

```bash
git clone https://github.com/giddy7/motherlypulse-public.git
cd motherlypulse-public
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and configure only the services you intend to run. The default `AI_MODEL_BACKEND=disabled` does not require a model server.

```bash
python -m motherlypulse_app.cli
python -m motherlypulse_app.server
python run_telegram_bot.py
```

Run the core tests with:

```bash
python -m unittest discover -s motherlypulse_app/tests -p "test_*.py"
```

The full evaluation-adapter test also requires the declared `psutil` dependency and optional model packages that are not needed by the core bot.

## Future Work

Priorities are to complete independent clinical review, extend numeric safety checks, improve observability and restore drills for deployments, benchmark concurrent inference under realistic load, and add a reproducible demonstration walkthrough. Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team. See [docs/FUTURE_WORK.md](docs/FUTURE_WORK.md).

## Contributors and Licensing

### Capstone Project Attribution

**Capstone Project Report:** MotherlyPulse Bot
**Institution and group:** Federal University of Technology Akure, JADE Group
**Programme:** Africa AI Upskilling Program

| JADE Group member | Contribution or designation |
| --- | --- |
| Prof. (Mrs) F. M. Dahunsi | AI Champion |
| Engr. Olayiwola Adesoba | JADE Group member |
| Mr Goodness Ajayi | JADE Group member |

The repository is distributed under the MIT License. The MIT License applies to this repository's original code and documentation only. The Gemma base model, QLoRA adapter, external datasets, and third-party reference materials remain subject to their own terms. See [LICENSE](LICENSE) and [docs/TECHNICAL_DOCUMENTATION.md](docs/TECHNICAL_DOCUMENTATION.md).
