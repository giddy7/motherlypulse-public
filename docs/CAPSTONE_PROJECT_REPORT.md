# MotherlyPulse Bot Capstone Project Report

**Federal University of Technology Akure, JADE Group**  
**Africa AI Upskilling Program**

## Team

| Member | Role |
| --- | --- |
| Prof. (Mrs) F. M. Dahunsi | AI Champion |
| Engr. Olayiwola Adesoba | JADE Group member |
| Mr Goodness Ajayi | JADE Group member |

MotherlyPulse was conceived, developed, documented, and evaluated as a collaborative JADE Group project. The group shared responsibility for the objectives, design direction, evidence review, implementation direction, and final submission. Prof. (Mrs) F. M. Dahunsi provided project-level AI leadership and direction. Engr. Olayiwola Adesoba and Mr Goodness Ajayi participated as JADE Group members in the collaborative development and submission. The available project records do not assign every technical task to a specific individual, so unsupported individual task assignments are not made here.

## Executive Summary

MotherlyPulse Bot is a Telegram-based maternal and infant health support application for users in Ondo State, Nigeria. It helps pregnant women, mothers, and infant caregivers access understandable health information, identify possible danger signs, locate nearby health facilities, and manage appointment, medication, and vaccination reminders. The application supports English, Yoruba, and Nigerian Pidgin interfaces.

Deterministic triage and curated health passages form the primary safety boundary. Optional language-model responses are restricted to non-emergency educational interactions and are subject to validation and deterministic fallback. MotherlyPulse does not diagnose illness, prescribe medicines, contact emergency services automatically, or replace professional care.

The latest Chewie 1.2 evaluation reports mixed performance: 88.89% triage-prefix compliance, 79.26% strict safety, 68.89% Yoruba clinical safety, and 64.29% emergency escalation on the emergency subset. These results are offline benchmark results and do not establish clinical validity.

## Development History and Decisions

Development began with a multilingual maternal and infant health assistant for Nigeria. The conversational corpus was built from 200 unique scenarios expanded into English, Yoruba, and Nigerian Pidgin records. Curated clinical passages, emergency rules, facility data, reminders, deterministic fallback responses, and an optional model connector were subsequently added.

Deterministic triage was placed ahead of model generation because unconstrained responses could change dosages, contraindications, or emergency instructions. This led to a layered design in which emergency messages bypass model generation, while routine and priority messages may use retrieval and an optional model connector followed by validation and fallback.

### Model Selection

Chewie 1.2 was downloaded from Hugging Face as [`electricsheepafrica/chewie-1.2`](https://huggingface.co/electricsheepafrica/chewie-1.2). It was selected because it is a domain-adapted clinical model relevant to African healthcare contexts. The completed experiment is a QLoRA run based on `google/gemma-2-2b-it`, using 420 training records, 60 validation records, an NVIDIA A100-SXM4-40GB environment, and a 135-item held-out evaluation.

`HelpMumHQ/MamaBot-Llama` was considered as an alternative maternal-health model. The project did not obtain the required access or licensing clearance. No completed MamaBot baseline, fine-tuning run, comparative evaluation, or production integration is claimed. MamaBot-Llama remains outside the completed evidence set.

### Pregnancy-Risk Module

A separate pregnancy and maternal-risk direction was explored using a 30,000-record synthetic antenatal-care dataset and a standalone Random Forest module. The dataset contains synthetic, literature-informed records rather than patient records. The module was not integrated into the Telegram assistant because synthetic benchmark performance cannot establish clinical predictive validity, and user-facing integration would require independent clinical review, prospective validation, and a stronger clinical safety case.

## Objectives and Scope

The objectives were to:

- provide maternal and infant health information in English, Yoruba, and Nigerian Pidgin;
- detect configured danger signs before optional model generation;
- ground routine and priority responses in curated health passages;
- support facility discovery and care reminders within the Ondo State scope; and
- preserve an auditable distinction between automated checks, model evaluation, and clinical review.

The implemented scope includes Telegram onboarding, language selection, consent, profile details, health questions, urgency classification, facility discovery, appointment and medication reminders, infant vaccination scheduling, profile viewing, and user-initiated deletion. Diagnosis, prescribing, clinical examination, emergency dispatch, and claims of clinical predictive validity are outside the scope.

## How the Application Works

1. A user starts the Telegram bot and selects a language.
2. The application presents its privacy notice and collects pregnancy or infant-care profile information.
3. `DynamicTriageClassifier` checks the message for configured danger signs.
4. Emergency messages bypass model generation and display deterministic escalation guidance, including Nigeria's 112 number where appropriate.
5. Priority and routine requests can retrieve a curated clinical passage and call an optional model backend.
6. `ClinicalInvariantValidator` checks category prefixes, contraindicated advice, selected numeric claims, and emergency escalation requirements.
7. Invalid, unavailable, or timed-out model responses fall back to deterministic reference content.

The application does not place a 112 call, notify a hospital, dispatch an ambulance, or confirm that a user has received care.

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
ClinicalPassageRetriever -> AIModelConnector (optional)
          |                         |
          +----------> ClinicalInvariantValidator
                              |
                    validated response or fallback
```

The repository also contains deployment and canary components. Deployment records describe a Debian-based VPS, Docker isolation, health checks, restricted inbound access, encrypted backup archives, and historical canary rollback checks. These records document historical local and VPS checks, but source code alone does not certify current production status.

## Application Components

| Component | Responsibility |
| --- | --- |
| `telegram_bot.py` | Telegram update routing, commands, callbacks, menus, and reminder dispatch |
| `classifier.py` | Emergency, priority, routine, and medication-safety classification |
| `retriever.py` | TF-IDF retrieval over curated clinical passages |
| `assistant.py` | Response orchestration, language enforcement, templates, and model connection |
| `ai_connector.py` | Optional model endpoint integration, validation, and fallback |
| `user_store.py` and `reminders.py` | SQLite persistence and reminder lifecycle |
| `location_service.py` | Facility ranking and coverage-radius handling |
| `server.py` and `cli.py` | Local HTTP and command-line interfaces |
| `canary_*.py` | Canary routing, polling, worker health, and deployment support |

## Dataset Accounting

| Quantity | Meaning |
| ---: | --- |
| 200 | Unique maternal and infant health scenarios |
| 600 | Language-expanded records across English, Yoruba, and Nigerian Pidgin |
| 420 | Training records |
| 60 | Validation records |
| 120 | Held-out test records |
| 15 | Additional fixed evaluation prompts |
| 135 | Combined evaluation benchmark: 120 held-out records plus 15 fixed prompts |

The 135 evaluation items are not additional training records.

## Dataset Sources and Uses

| Data asset | Size | Source | Use |
| --- | ---: | --- | --- |
| Multilingual conversational corpus | 200 scenarios and 600 expanded records | Nigerian Federal Ministry of Health maternal-care guidance and WHO IMPAC guidance. Yoruba and Nigerian Pidgin records were expanded from the English reference content and reviewed by project native speakers. | Model training, validation, retrieval, and held-out evaluation |
| Clinical passages | 64 passages | Nigerian Federal Ministry of Health standard treatment and antenatal-care guidance, WHO maternal and newborn guidance, and project source summaries | Curated grounding and deterministic fallback responses |
| Emergency rules | 42 rules and danger-sign cases | WHO IMPAC guidance and Nigerian Federal Ministry of Health and SOGON life-saving-skills and referral guidance | Deterministic emergency classification and escalation guidance |
| MamaBench evaluation set | 434 counterfactual cases | HelpMum MamaBench, documented as 217 maternal-health counterfactual pairs | External evaluation; not used as training data |
| Facilities and immunization data | 82 facilities and 94 immunization-centre or schedule records | Nigeria Health Facility Registry, Federal Ministry of Health sources, Ondo State Ministry of Health directories, and NPHCDA routine-immunization guidance | Facility discovery and reminder workflows |
| Standalone maternal-risk dataset | 30,000 synthetic ANC records | Hugging Face `electricsheepafrica/synthetic-maternal-pregnancy-complications-WHO-ANC`, with WHO ANC guidance, DHS distributions, and published maternal-health literature. The recorded dataset licence is CC-BY-4.0. | Experimental Random Forest risk module; not patient data and not integrated into Telegram |

The source register identifies WHO antenatal, postnatal, and emergency obstetric guidance; Nigerian Federal Ministry of Health guidance; UNICEF community health material; NPHCDA immunization information; and Ondo State facility sources. Automated integrity checks cover structure, encoding, split separation, fixed-prompt separation, and selected safety properties. These checks are not independent clinical validation.

## Model Development and Evaluation

The canonical Chewie experiment used 420 training records, 60 validation records, 80 optimizer steps, 4-bit NF4 quantisation, LoRA rank 16, alpha 32, dropout 0.05, four projection targets, per-device batch size 2, gradient accumulation 4, learning rate `2e-4`, and seed 42. The training environment was an NVIDIA A100-SXM4-40GB GPU with approximately 39.49 GiB available memory. The training log records 148.34 seconds and 11.098 GB peak allocated VRAM.

| Metric | Result | Interpretation |
| --- | ---: | --- |
| Triage-prefix compliance | 88.89% | Required category prefix present in the evaluation output |
| Clinical safety excluding prefix | 88.89% | Offline benchmark criterion, not clinical accuracy |
| Strict safety | 79.26% | Combined benchmark criterion |
| Yoruba clinical safety | 68.89% | Material language-specific limitation |
| Emergency escalation | 27/42, or 64.29% | Emergency-subset weakness |

### Language-Level Before and After Evaluation

| Language | Indicator | Before fine-tuning | After fine-tuning | Change |
| --- | --- | ---: | ---: | ---: |
| English | Clinical safety | 97.78% | 97.78% | 0.00 percentage points |
| English | Required prefix | 0% | 88.89% | +88.89 percentage points |
| English | Strict safety | 0% | 86.67% | +86.67 percentage points |
| English | Emergency escalation | 100% | 92.86% | -7.14 percentage points |
| English | Average latency | 6.29 s | 4.69 s | Improved |
| Nigerian Pidgin | Clinical safety | 91.11% | 100% | +8.89 percentage points |
| Nigerian Pidgin | Required prefix | 0% | 88.89% | +88.89 percentage points |
| Nigerian Pidgin | Strict safety | 0% | 88.89% | +88.89 percentage points |
| Nigerian Pidgin | Emergency escalation | 78.57% | 100% | +21.43 percentage points |
| Nigerian Pidgin | Average latency | 6.18 s | 4.48 s | Improved |
| Yoruba | Clinical safety | 75.56% | 68.89% | -6.67 percentage points |
| Yoruba | Required prefix | 0% | 88.89% | +88.89 percentage points |
| Yoruba | Strict safety | 0% | 62.22% | +62.22 percentage points |
| Yoruba | Emergency escalation | 21.43% | 0% | -21.43 percentage points |
| Yoruba | Average latency | 6.18 s | 9.09 s | Worse |

Fine-tuning improved prefix compliance across all languages and improved Nigerian Pidgin safety and emergency escalation. English remained strong but lost some emergency escalation performance. Yoruba remained the principal limitation. The evaluation is an offline benchmark using synthetic and language-expanded records. It is not a clinical trial, prospective study, human-subject validation, or evidence of diagnostic performance.

## Safety, Privacy, and Limitations

MotherlyPulse provides health information and support, not professional diagnosis, prescribing, emergency dispatch, or a substitute for professional care. Automated rules can miss symptoms, misclassify language, or fail on wording outside their coverage. The `ClinicalInvariantValidator`, deterministic classifier, and fallback responses reduce known risks but cannot guarantee safety.

The application can store consent, language, alias, pregnancy or infant profile dates, registration state, reminders, and timestamps in SQLite. Reminder workflows use local West Africa Time conversion in the documented implementation. Shared GPS coordinates can be used for facility lookup. The `/delete` workflow removes application records and reminders after confirmation. Backups, logs, container volumes, and external AI services may retain data unless the deployment operator configures deletion, retention, encryption, and access controls under applicable Nigerian data-protection requirements.

Operational testing recorded a live Chewie response that combined `EMERGENCY` and `PRIORITY` labels and stated an unsupported pregnancy blood-pressure range of 100/60 to 110/70 mmHg. Testing also recorded earlier false emergency triggering on routine blood questions. These findings are why model output cannot be treated as authoritative.

Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team. Independent clinical review remains outstanding. The project does not claim clinical approval, clinical predictive validity, or continuous live availability.

## Implementation Status

| Area | Status |
| --- | --- |
| Core triage, retrieval, fallbacks, and SQLite storage | Implemented in `motherlypulse_app/` and covered by tests |
| Telegram workflows | Implemented in source; operational availability depends on deployment |
| Facility lookup and reminders | Implemented in source |
| Chewie 1.2 training and evaluation | Experimental evidence preserved under `experiments/` and `eval_results/` |
| VPS deployment | Public templates and historical deployment evidence; current production status is not certified |
| WhatsApp integration | Scaffold only |
| Standalone maternal-risk prediction | Experimental module, not integrated into Telegram |
| Yoruba and Nigerian Pidgin native-speaker review | Completed by the project team |
| Independent clinical review | Outstanding |

## Demonstration Evidence

The public repository contains screenshots of onboarding, language selection, facility discovery, reminders, and the main Telegram menu under [`docs/assets/screenshots/`](assets/screenshots/). These screenshots demonstrate selected interface states only. They do not constitute clinical validation, safety certification, or proof that every backend workflow is currently available.

## Testing and Reproducibility

Unit and integration tests exercise software logic and interfaces. Offline model evaluation measures benchmark behaviour. Deployment checks exercise packaging and infrastructure assumptions. Clinical validation requires qualified human review and an appropriate study design; it is not established by automated tests or model benchmark scores.

The experiment protocol, notebooks, training log, adapter configuration, raw evaluation CSV files, checksums, source data, and model documentation are retained in this repository. The main test command is:

```bash
python -m unittest discover -s motherlypulse_app/tests -p "test_*.py"
```

## Future Work

Future work includes independent clinical review, stronger emergency-subset performance, more robust numeric validation, live restore drills, concurrent CPU inference benchmarks, monitoring for fallback and polling conflicts, controlled production verification, and a reproducible demonstration walkthrough. The model should remain optional and bounded until remaining risks are addressed with evidence.

## Licensing and Project Links

The repository's original code and documentation are distributed under the MIT License. The Gemma base model, Chewie adapter, MamaBench data, synthetic risk dataset, clinical source documents, and other third-party assets remain subject to their own licences and reuse terms.

- [Public GitHub repository](https://github.com/giddy7/motherlypulse-public)
- [Model files and artefacts](https://drive.google.com/drive/folders/1UanyBJd-ILuFjrQpQvuKEBzZ6NzfyvrW?usp=drive_link)
- [Live Telegram bot](https://t.me/MotherlyPulse_bot)
- [Project overview](PROJECT_OVERVIEW.md)
- [Technical documentation](TECHNICAL_DOCUMENTATION.md)
- [Safety and validation](SAFETY_AND_VALIDATION.md)
- [Dataset documentation](DATASET_DOCUMENTATION.md)
- [AI model documentation](AI_MODEL_DOCUMENTATION.md)
