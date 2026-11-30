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

The source register identifies WHO, Nigerian Federal Ministry of Health, UNICEF, NPHCDA, and Ondo State references. Automated integrity checks verify required fields, split disjointness, fixed-prompt separation, and selected safety properties. Blinded rating sheets support a future review process, but the repository does not establish completed independent clinical validation or completed native-speaker sign-off.

## Synthetic Risk Dataset

The standalone risk-prediction module uses 30,000 synthetic ANC records. They are generated data for software and model experimentation, not patient records and not evidence that the predictor has clinical predictive validity. The module is not integrated into the Telegram assistant.

See [DATASET_CARD.md](../DATASET_CARD.md), `scripts/validate_dataset_splits.py`, and `MotherlyPulse_Data/01_Sources/` for supporting evidence.
