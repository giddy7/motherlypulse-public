# MotherlyPulse Dataset Card

## Summary

The MotherlyPulse conversational dataset contains 200 unique maternal and infant health scenarios. Each scenario is expanded into English, Yoruba, and Nigerian Pidgin records, producing 600 language-expanded records. The dataset supports supervised fine-tuning and offline evaluation of urgency-aware health-support responses.

This is a research and software-evaluation dataset. It is not a substitute for clinical guidelines, and automated integrity checks are not clinical validation.

## Counts and Splits

| Set | Records | Description |
| --- | ---: | --- |
| Training | 420 | 140 records per language from 200 scenario IDs |
| Validation | 60 | 20 records per language, used during training monitoring |
| Held-out test | 120 | 40 records per language, kept outside training and validation |
| Fixed benchmark | 15 | 5 independent prompts per language |
| Combined model benchmark | 135 | 120 held-out test records plus 15 fixed prompts |

The 200 unique scenarios and 600 language-expanded records refer to the main corpus. The fixed 15 prompts are an additional benchmark and are not part of the 600 records. The 135-item benchmark is an evaluation composition, not another training split.

## Files

- `data/train_{en,yo,pcm}.jsonl`: training records.
- `data/val_{en,yo,pcm}.jsonl`: validation records.
- `data/test_{en,yo,pcm}.jsonl`: held-out test records.
- `MotherlyPulse_Data/04_Conversation_Data/fixed_15_evaluation_prompts.json`: independent fixed prompts.
- `MotherlyPulse_Data/02_Passages/passages.json`: retrieval passages.
- `MotherlyPulse_Data/01_Sources/`: source register and summaries.

Each JSONL row includes scenario identity, language, urgency level, passage ID, prompt text, target response, user message, and reference passage fields. Scenario-level split checks and fixed-prompt contamination checks are implemented in `scripts/validate_dataset_splits.py`.

## Provenance

Clinical content was assembled from the source register, which identifies WHO, Nigerian Federal Ministry of Health, UNICEF, NPHCDA, and Ondo State materials. The repository preserves source summaries and verification reports. Users of the data should confirm the licence and reuse terms of each underlying source before redistribution outside this repository.

## Review Status

- Automated checks cover file structure, split integrity, required fields, and selected safety invariants.
- The model benchmark is an offline automated evaluation using the checked-in CSV outputs.
- Blinded rating sheets are preserved for review. Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team, but independent clinical sign-off remains outstanding.
- Yoruba performance is a known limitation in the Chewie 1.2 experiment.

## Related Documentation

See [docs/DATASET_DOCUMENTATION.md](docs/DATASET_DOCUMENTATION.md), [EXPERIMENTAL_PROVENANCE_RECONCILIATION.md](EXPERIMENTAL_PROVENANCE_RECONCILIATION.md), and [models/MODEL_CARD_CHEWIE_1_2.md](models/MODEL_CARD_CHEWIE_1_2.md).
