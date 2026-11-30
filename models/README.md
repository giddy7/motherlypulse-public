# Models and Model Metadata

This directory contains model documentation and metadata. Large model binaries are excluded from Git.

## Chewie 1.2

Chewie 1.2 is an experimental QLoRA adapter based on `google/gemma-2-2b-it`. The canonical offline results are documented in [MODEL_CARD_CHEWIE_1_2.md](MODEL_CARD_CHEWIE_1_2.md) and [../docs/AI_MODEL_DOCUMENTATION.md](../docs/AI_MODEL_DOCUMENTATION.md).

The source repository includes deployment templates and historical deployment evidence, but a public checkout cannot independently prove the current health or configuration of a private VPS. The safe local default remains `AI_MODEL_BACKEND=disabled`.

## Standalone Maternal Risk Prediction

`model_metadata.json` records metrics for classifiers trained on 30,000 synthetic ANC records, with 6,000 synthetic held-out records. The module under `maternal_risk_prediction/` is not integrated into the Telegram bot and the metrics are not clinical predictive validity.

The MIT License for this repository does not automatically apply to Gemma, external model artefacts, or third-party data and reference material.
