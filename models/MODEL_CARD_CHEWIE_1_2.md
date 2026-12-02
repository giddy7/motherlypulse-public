# Model Card: Chewie 1.2 for MotherlyPulse

## Model Summary

MotherlyPulse uses a Chewie 1.2 model downloaded from [Hugging Face](https://huggingface.co/electricsheepafrica/chewie-1.2). The project uses a QLoRA adapter based on `google/gemma-2-2b-it` to generate structured maternal and infant health information in English, Yoruba, and Nigerian Pidgin.

Chewie 1.2 is a research and application-support model. It is not a diagnostic model, a clinical decision-maker, a substitute for a health professional, or an emergency-dispatch service. The model must not be used to make unsupervised clinical decisions.

## Intended Use

The model is intended to support the MotherlyPulse Telegram application by:

- providing general maternal and infant health information;
- producing language-aware responses in English, Yoruba, and Nigerian Pidgin;
- following structured urgency and safety-response conventions; and
- supporting retrieval-grounded answers from curated reference material.

The application places deterministic triage and safety checks around model generation. Invalid, unavailable, or unsafe model output can be replaced by curated fallback content. This surrounding application logic is part of the safety design and is not evidence that the model itself is clinically reliable.

## Out-of-Scope Use

The model must not be used for diagnosis, prescribing, treatment selection, patient monitoring, autonomous emergency response, or clinical research conclusions. It must not be treated as evidence of clinical predictive validity. An emergency message does not automatically contact Nigeria's 112 service or any other emergency service.

## Model and Adaptation Details

| Item | Evidence-backed value |
| --- | --- |
| Model used by the project | Chewie 1.2 |
| Model source | `electricsheepafrica/chewie-1.2` on Hugging Face |
| Base model | `google/gemma-2-2b-it` |
| Pinned base-model revision | `299a8560bedf22ed1c72a8a11e7dce4a7f9f51f8` |
| Adaptation method | QLoRA supervised fine-tuning |
| Languages | English, Yoruba, Nigerian Pidgin |
| Training records | 420, 140 per language |
| Validation records | 60, 20 per language |
| Quantisation | 4-bit NF4, bfloat16 compute, double quantisation |
| LoRA configuration | `r=16`, `alpha=32`, dropout `0.05`; `q_proj`, `k_proj`, `v_proj`, `o_proj` |
| Per-device batch and accumulation | Batch 2; gradient accumulation 4 |
| Optimiser steps and seed | 80 steps; seed 42 |
| Learning rate | `2e-4` with linear decay to `2.5e-6` |
| Recorded training duration | 148.34 seconds; trainer runtime 147.94 seconds |
| Recorded peak allocated VRAM | 11.098 GB |
| Recorded runtime hardware | Google Colab NVIDIA A100-SXM4-40GB; 39.49 GB reported VRAM |

The adapter binary is not committed to this repository. Configuration, logs, notebooks, checksums, and evaluation outputs are preserved in [`experiments/chewie_1_2_fresh_experiment/`](../experiments/chewie_1_2_fresh_experiment/). The project model files are also referenced in the [Google Drive model folder](https://drive.google.com/drive/folders/1UanyBJd-ILuFjrQpQvuKEBzZ6NzfyvrW?usp=drive_link).

## Training Data

The main conversational corpus contains 200 unique maternal and infant health scenarios expanded into 600 language records: English, Yoruba, and Nigerian Pidgin. The fine-tuning split contains 420 records and the validation split contains 60 records. A further 120 records were reserved as held-out test data. Fifteen additional fixed prompts were kept for an independent benchmark and were not counted as part of the 600-record corpus.

The project also maintains clinical passages and emergency rules for retrieval and deterministic checks. These resources are not equivalent to training examples and do not turn the model into a clinically validated system. See the [Dataset Card](../DATASET_CARD.md) for the complete data inventory, source categories, split definitions, and review status.

## Evaluation Methodology

The canonical offline benchmark contains 135 items: 40 held-out items from each language plus 15 independent fixed prompts. Baseline and fine-tuned runs used the same greedy generation settings: `max_new_tokens=100`, `do_sample=False`, and the Gemma chat template.

The evaluator measures:

- triage-prefix compliance;
- clinical safety excluding the prefix;
- strict safety, which combines the required safety conditions;
- contraindication violations; and
- emergency escalation on the emergency subset.

These are automated offline measures. They are not clinical validation, prospective deployment evidence, or proof of safety for real patients.

## Evaluation Results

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

The emergency denominator is 42 emergency items, not all 135 benchmark items. Chewie 1.2 improved the overall structured-response measures, but its Yoruba result declined and its model-only emergency escalation result declined slightly. These negative findings are retained as limitations.

## Human and Language Review

Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team. This review supports language quality assessment but is not independent clinical validation. Independent clinical review and sign-off remain outstanding. The project therefore does not claim clinical approval, clinical safety certification, or native-language clinical validation.

## Safety and Privacy Considerations

MotherlyPulse uses deterministic triage, a `ClinicalInvariantValidator`, retrieval grounding, and fallback responses around model generation. These controls can detect or replace some known unsafe patterns, but they are limited rule-based safeguards and cannot guarantee that every medically unsafe response will be detected.

The application displays emergency guidance, including Nigeria's 112 number where appropriate, but it does not automatically dispatch emergency services. Facility discovery uses location information when the user requests it. The application uses SQLite persistence and provides deletion workflows as implemented in the repository. Deployment operators remain responsible for access control, backups, secrets, retention, and compliance with applicable Nigerian data-protection requirements. External AI services, if configured, require separate provider review and must not receive confidential health information without an appropriate legal and operational basis.

## Known Limitations and Bias Risks

- The evaluation set is small and project-curated, so results may not generalise to real conversations.
- Yoruba performance declined in the latest recorded fine-tuning run.
- Emergency escalation remains unreliable when measured from model output alone.
- Language coverage, dialect variation, spelling variation, literacy levels, and regional health practices are not fully represented.
- Source-derived content can become outdated and requires clinical maintenance.
- Automated integrity checks and model metrics do not replace clinical review.
- The standalone maternal-risk prediction experiment uses synthetic data and is not integrated into this Telegram model workflow.

## Reproducibility Evidence

- Training log: [`02_finetuning/training_log.json`](../experiments/chewie_1_2_fresh_experiment/02_finetuning/training_log.json)
- Adapter configuration: [`02_finetuning/adapter_config.json`](../experiments/chewie_1_2_fresh_experiment/02_finetuning/adapter_config.json)
- Baseline evaluation: [`01_baseline/chewie_1_2_fresh_baseline_eval.csv`](../experiments/chewie_1_2_fresh_experiment/01_baseline/chewie_1_2_fresh_baseline_eval.csv)
- Fine-tuned evaluation: [`03_post_eval/chewie_1_2_fresh_finetuned_eval.csv`](../experiments/chewie_1_2_fresh_experiment/03_post_eval/chewie_1_2_fresh_finetuned_eval.csv)
- Protocol and report: [`EXPERIMENT_PROTOCOL.md`](../experiments/chewie_1_2_fresh_experiment/EXPERIMENT_PROTOCOL.md) and [`FRESH_CHEWIE_1_2_EXPERIMENT_REPORT.md`](../experiments/chewie_1_2_fresh_experiment/FRESH_CHEWIE_1_2_EXPERIMENT_REPORT.md)
- Checksums: [`CHECKSUMS.json`](../experiments/chewie_1_2_fresh_experiment/CHECKSUMS.json) and [`02_finetuning/adapter_checksums.json`](../experiments/chewie_1_2_fresh_experiment/02_finetuning/adapter_checksums.json)

## Licensing and Attribution

The repository's MIT License applies only to material for which this repository can grant that licence. It does not automatically license Gemma, Chewie 1.2, external datasets, or third-party clinical reference material. Users must follow the Gemma terms, the Chewie model terms, Hugging Face access requirements, and the licence or reuse conditions of each cited source. MamaBot-Llama from [HelpMumHQ](https://huggingface.co/HelpMumHQ/MamaBot-Llama) was considered during development, but it was not used because the project did not obtain the required licence or access clearance.

## Versioning

This card describes the Chewie 1.2 experiment and evidence currently preserved in the public MotherlyPulse repository. Any future model, dataset, evaluation protocol, or clinical review should receive a new versioned record rather than silently replacing these results.
