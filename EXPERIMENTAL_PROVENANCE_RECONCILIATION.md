# Experimental Provenance Reconciliation

This record explains which checked-in evidence is authoritative for the public Chewie 1.2 description. Earlier internal summaries reported a different GPU profile and different prefix and safety totals. Those summaries are retained as historical evidence under `experiments/historical_unverified/` and must not override the fresh run.

## Canonical Run

The authoritative run is the fresh multilingual experiment in `experiments/chewie_1_2_fresh_experiment/`:

- Hardware recorded in the executed notebooks: NVIDIA A100-SXM4-40GB with 39.49 GB reported VRAM.
- Training: 420 records, with 60 validation records, 80 optimizer steps, and 148.34 seconds elapsed.
- Evaluation: 120 held-out test records plus 15 fixed prompts, for 135 total items.
- Fine-tuned results: 120/135 prefix compliance, 120/135 clinical safety excluding prefix, 107/135 strict safety, and 0/135 contraindication violations.
- Emergency escalation on the 42 emergency items: 27/42, or 64.29%.
- Yoruba clinical safety: 31/45, or 68.89%.

These values are reproduced from the two fresh evaluation CSVs and the training log. The raw evidence is more authoritative than summaries written before the fresh run.

## Dataset Accounting

The underlying corpus contains 200 unique scenarios expanded into 600 language records: 420 training, 60 validation, and 120 held-out test. The fixed 15 prompts are additional evaluation items. The model benchmark is therefore 135 items, not a 135-record training split.

## Interpretation

The model-only benchmark exposes weaknesses in Yoruba and emergency escalation. The application is designed to run deterministic triage before model generation, but that architecture does not convert the model benchmark into clinical validation. Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team. Independent clinical review and broader external validation remain incomplete.

See [models/MODEL_CARD_CHEWIE_1_2.md](models/MODEL_CARD_CHEWIE_1_2.md), [docs/AI_MODEL_DOCUMENTATION.md](docs/AI_MODEL_DOCUMENTATION.md), and [the fresh experiment report](experiments/chewie_1_2_fresh_experiment/FRESH_CHEWIE_1_2_EXPERIMENT_REPORT.md).
