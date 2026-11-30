# AI Model Documentation

## Scope

Chewie 1.2 was downloaded from Hugging Face as [`electricsheepafrica/chewie-1.2`](https://huggingface.co/electricsheepafrica/chewie-1.2) and evaluated as an offline QLoRA experiment based on `google/gemma-2-2b-it`. It is an optional language-generation component, not the emergency router and not a clinically approved model.

`HelpMumHQ/MamaBot-Llama` was considered as an alternative model. The project did not obtain the required access or licensing clearance, so MamaBot-Llama was not used for the reported baseline, fine-tuning, evaluation, or production runtime. It remains outside the completed evidence set.

## Evidence-backed Configuration

The canonical run used a pinned base-model revision, 420 training records, 60 validation records, 80 optimizer steps, 4-bit NF4 quantization, LoRA rank 16, alpha 32, dropout 0.05, four projection targets, per-device batch size 2, gradient accumulation 4, learning rate `2e-4`, and seed 42. The checked-in notebook outputs identify the runtime as an NVIDIA A100-SXM4-40GB with 39.49 GB reported VRAM. The training log records 148.34 seconds and 11.098 GB peak allocated VRAM.

## Evaluation

The 135-item benchmark contains 120 held-out test records plus 15 fixed prompts. The fine-tuned model achieved 88.89% prefix compliance, 88.89% clinical safety excluding prefix, 79.26% strict safety, and zero contraindication violations in the checked-in CSV. Yoruba clinical safety was 68.89%, and model-only emergency escalation was 27/42, or 64.29%, on emergency items.

These figures are descriptive results from one offline run. They do not establish clinical accuracy, generalization, or safety for unconstrained users. The Yoruba regression and emergency weakness are material limitations and remain part of the project record.

## Runtime Safeguards

Application-level deterministic triage runs before model generation. `ClinicalInvariantValidator` rejects missing or conflicting category prefixes, configured contraindicated recommendations, and selected numeric safety violations. On rejection, timeout, missing endpoint, or disabled backend, the application returns deterministic reference content. These checks reduce known failure modes but cannot guarantee clinical safety.

See [MODEL_CARD_CHEWIE_1_2.md](../models/MODEL_CARD_CHEWIE_1_2.md) for the model card and [the fresh experiment report](../experiments/chewie_1_2_fresh_experiment/FRESH_CHEWIE_1_2_EXPERIMENT_REPORT.md) for raw methodology and failure analysis.
