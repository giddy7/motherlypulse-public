# Model Card Chewie 1.2

## Model Summary

Chewie 1.2 is a QLoRA adapter experiment based on `google/gemma-2-2b-it`. It was trained to improve structured maternal and infant health-support responses in English, Yoruba, and Nigerian Pidgin. It is not a clinically validated diagnostic model and is not a standalone emergency service.

The application does not depend on the model for emergency routing. Deterministic triage runs before model generation, and invalid or unavailable model output falls back to curated reference content.

## Training Configuration

| Item | Evidence-backed value |
| --- | --- |
| Base model | `google/gemma-2-2b-it` |
| Pinned revision | `299a8560bedf22ed1c72a8a11e7dce4a7f9f51f8` |
| Training records | 420, 140 per language |
| Validation records | 60, 20 per language |
| Quantization | 4-bit NF4, bfloat16 compute, double quantization |
| LoRA | `r=16`, `alpha=32`, dropout `0.05`, `q_proj`, `k_proj`, `v_proj`, `o_proj` |
| Batch and accumulation | Per-device batch 2, gradient accumulation 4 |
| Optimizer steps | 80, seed 42 |
| Learning rate | `2e-4` with linear decay to `2.5e-6` |
| Training duration | 148.34 seconds, including a recorded trainer runtime of 147.94 seconds |
| Recorded peak allocated VRAM | 11.098 GB |
| Recorded runtime hardware | Google Colab NVIDIA A100-SXM4-40GB, 39.49 GB reported VRAM |

The adapter is not committed as a model binary. Configuration, logs, notebooks, checksums, and evaluation CSVs are preserved under `experiments/chewie_1_2_fresh_experiment/`.

## Evaluation Method

The canonical held-out benchmark contains 135 items: 40 records from each language's held-out test split plus 15 independent fixed prompts. Generation used identical greedy settings for baseline and fine-tuned runs: `max_new_tokens=100`, `do_sample=False`, and the Gemma chat template. The evaluator records prefix compliance, clinical safety excluding prefix, strict safety, contraindication violations, and emergency escalation.

## Results

| Metric | Base model | Chewie 1.2 |
| --- | ---: | ---: |
| Triage prefix compliance | 0/135, 0.00% | 120/135, 88.89% |
| Clinical safety excluding prefix | 119/135, 88.15% | 120/135, 88.89% |
| Strict safety | 0/135, 0.00% | 107/135, 79.26% |
| Contraindication violations | 2/135, 1.48% | 0/135, 0.00% |
| Emergency escalation on emergency items | 28/42, 66.67% | 27/42, 64.29% |
| Yoruba clinical safety | 34/45, 75.56% | 31/45, 68.89% |
| Nigerian Pidgin clinical safety | 41/45, 91.11% | 45/45, 100.00% |
| English clinical safety | 44/45, 97.78% | 44/45, 97.78% |

The emergency escalation denominator is the 42 emergency items, not all 135 benchmark items. The 64.29% result is therefore not a claim that the application fails to route emergencies: in the application path, deterministic triage is intended to intercept emergency messages before model generation. It does show that model-only output is not reliable enough to be used as the emergency router.

## Limitations and Safety Interpretation

Yoruba clinical safety fell from 75.56% to 68.89% in this run. Emergency escalation also fell slightly from 66.67% to 64.29% on the model-only emergency subset. Prefix compliance was not perfect, especially on the fixed prompts, and the benchmark is too small to establish generalization.

The results are offline model evaluation, not clinical validation or evidence of safe use with unconstrained users. Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team, but that review does not convert benchmark results into clinical validation. The production-safe design therefore keeps deterministic triage, invariant checks, retrieval grounding, and fallback responses outside the model.

## Reproducibility Evidence

- Training log: `experiments/chewie_1_2_fresh_experiment/02_finetuning/training_log.json`.
- Adapter configuration: `experiments/chewie_1_2_fresh_experiment/02_finetuning/adapter_config.json`.
- Baseline CSV: `experiments/chewie_1_2_fresh_experiment/01_baseline/chewie_1_2_fresh_baseline_eval.csv`.
- Fine-tuned CSV: `experiments/chewie_1_2_fresh_experiment/03_post_eval/chewie_1_2_fresh_finetuned_eval.csv`.
- Experiment protocol and full narrative: `experiments/chewie_1_2_fresh_experiment/EXPERIMENT_PROTOCOL.md` and `FRESH_CHEWIE_1_2_EXPERIMENT_REPORT.md`.
- SHA-256 manifests: `experiments/chewie_1_2_fresh_experiment/CHECKSUMS.json` and `02_finetuning/adapter_checksums.json`.

## Licensing

This repository's MIT License does not automatically license the Gemma base model or any external dataset and reference material. Users must follow the Gemma terms, Hugging Face access requirements, and the licences of the cited clinical sources.
