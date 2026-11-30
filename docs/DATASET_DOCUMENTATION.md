# Dataset Documentation

## Corpus Accounting

The main conversational corpus contains 200 unique scenario IDs and 600 language-expanded records. The physical JSONL files contain 420 training records, 60 validation records, and 120 held-out test records. The 15 fixed prompts are additional independent evaluation items. The combined held-out model benchmark is therefore 135 items, not a replacement for the 600-record corpus.

| Quantity | Meaning |
| ---: | --- |
| 200 | Unique scenarios, split at scenario level |
| 600 | Language-expanded records across the three JSONL splits |
| 420 | Training records |
| 60 | Validation records |
| 120 | Held-out test records |
| 15 | Additional fixed benchmark prompts |
| 135 | Combined evaluation benchmark: 120 plus 15 |

## Sources and Review

The source register identifies WHO antenatal, postnatal, and emergency obstetric guidance; Nigerian Federal Ministry of Health guidance; UNICEF community health material; NPHCDA immunization information; and Ondo State facility sources. The conversational records are project-curated and language-expanded from these health references. Automated integrity checks verify required fields, split disjointness, fixed-prompt separation, and selected safety properties. Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team. The repository does not establish completed independent clinical validation.

## Synthetic Risk Dataset

The standalone risk-prediction module uses 30,000 synthetic ANC records. They are generated data for software and model experimentation, not patient records and not evidence that the predictor has clinical predictive validity. The module is not integrated into the Telegram assistant.

The risk-prediction direction was explored separately from the conversational assistant and deliberately kept standalone. Its synthetic data and model metrics are insufficient for a clinical prediction claim, and integration would require independent clinical review, prospective validation, and a safety case that are not present in this project evidence.

See [DATASET_CARD.md](../DATASET_CARD.md), `scripts/validate_dataset_splits.py`, and `MotherlyPulse_Data/01_Sources/` for supporting evidence.
