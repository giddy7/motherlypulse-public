# AI Model Selection

This document is retained as a compatibility entry point for older links. The canonical model description, configuration, evaluation results, and limitations are maintained in [AI_MODEL_DOCUMENTATION.md](AI_MODEL_DOCUMENTATION.md) and [../models/MODEL_CARD_CHEWIE_1_2.md](../models/MODEL_CARD_CHEWIE_1_2.md).

The authoritative checked-in experiment is the fresh multilingual run under `experiments/chewie_1_2_fresh_experiment/`. It uses 420 training records, 60 validation records, and a 135-item combined held-out benchmark. Its fine-tuned results are 88.89% prefix compliance, 88.89% clinical safety excluding prefix, 79.26% strict safety, 68.89% Yoruba clinical safety, and 64.29% emergency escalation on 42 emergency items.
