# Data Card: MotherlyPulse Health-Support Data

This Data Card follows the project data-card format used in the DeepMind learning materials: input and output, classification problem, labelling, data creation, web-collection ethics, bias and representation, and values and community alignment. It is a living record and should be updated when the data, sources, review status, or intended use changes.

## 1. Input Versus Output

The principal dataset input is a maternal or infant health-support scenario represented as a user message, language, urgency category, scenario identifier, and linked reference passage. The principal output is a structured target response intended to provide general information, appropriate urgency guidance, and a referral or escalation recommendation where required.

The project also stores separate supporting resources:

| Resource | Purpose | Used for fine-tuning? |
| --- | --- | --- |
| 200 unique scenarios expanded to 600 records | Multilingual conversational fine-tuning and evaluation | Yes, split into training, validation, and held-out records |
| 15 fixed prompts | Independent benchmark prompts | No |
| 64 clinical passages | Retrieval-grounded reference content | Not as direct conversational training records |
| 42 emergency rules | Deterministic triage and safety checks | No |
| 434 MamaBench cases, organised as 217 counterfactual pairs | Additional evaluation and safety analysis | No |
| 82 healthcare facilities | Facility discovery and referral support | No |
| 94 immunisation records | Infant and maternal immunisation reference support | No |
| 30,000 synthetic ANC risk records | Standalone experimental risk-prediction work | No; not integrated into the Telegram application |

The 30,000-record ANC risk dataset is synthetic and must not be described as real patient data or as evidence of clinical predictive validity.

## 2. Classification Problem

The conversational data supports urgency-aware response generation and safety classification for maternal and infant health questions. Scenarios are organised around response requirements such as routine information, prompt referral, or emergency guidance. The task is not a validated disease classifier and does not estimate a patient's clinical risk for real-world care.

The 135-item combined benchmark consists of 120 held-out conversational items and 15 fixed prompts. It is an evaluation composition, not a separate dataset or training split.

## 3. Labelling

Labels and target-response requirements were created from scenario definitions, urgency categories, reference passages, emergency rules, and response-safety requirements. Records include scenario identity, language, urgency level, passage identifier, prompt text, target response, user message, and reference passage fields.

The project applies automated checks for required fields, file structure, split integrity, duplicate or contaminated scenario IDs, and selected safety invariants. These checks verify data and evaluation consistency; they do not verify clinical correctness.

Blinded review sheets are preserved for language and safety review. Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team. Independent clinical review and sign-off remain outstanding.

## 4. Data Creation

The main corpus contains 200 unique scenarios. Each was expanded across English, Yoruba, and Nigerian Pidgin to create 600 language-expanded conversational records. The primary split is:

| Split | Records | Definition |
| --- | ---: | --- |
| Training | 420 | 140 records per language |
| Validation | 60 | 20 records per language |
| Held-out test | 120 | 40 records per language |
| Fixed benchmark | 15 | 5 independent prompts per language, outside the 600 records |
| Combined benchmark | 135 | 120 held-out records plus 15 fixed prompts |

Scenario-level split checks are intended to prevent leakage between training, validation, and test sets. The fixed prompts are kept separate to provide an additional check on structured response behaviour.

The clinical passages, emergency rules, facility records, immunisation records, MamaBench cases, and synthetic ANC risk dataset are separate project resources. They should not be counted as additional conversational fine-tuning records.

## 5. Web Collection Ethics and Provenance

The source register identifies the main reference categories as:

- World Health Organization materials on antenatal care, postnatal care, and maternal or newborn guidance;
- Nigerian Federal Ministry of Health and SOGON materials;
- UNICEF maternal, newborn, child-health, and immunisation materials;
- National Primary Health Care Development Agency materials;
- Ondo State Ministry of Health and National Health Facility Registry information for local facility support; and
- project-authored scenario structures, safety rules, evaluation prompts, and synthetic records.

The repository preserves source summaries, verification records, and source identifiers where available. Each source may have different copyright, licence, attribution, and reuse conditions. Before redistributing the data or republishing copied source text, users must verify the terms of the specific source. The repository's MIT License does not automatically cover third-party clinical content, facility data, model weights, or external datasets.

The project did not intend to include identifiable patient records. The dataset should nevertheless be checked before every public release for personal information, confidential infrastructure details, credentials, or copied material that is not permitted for redistribution. Synthetic records are not a substitute for consented clinical data.

## 6. Bias and Representation

The dataset is designed around maternal and infant health support in a Nigerian context, but it is not representative of all Nigerian communities or all healthcare situations. Representation risks include:

- limited scenario count and limited demographic coverage;
- variation within Yoruba and Nigerian Pidgin that is not fully captured;
- regional, cultural, literacy, spelling, and dialect differences;
- source and author assumptions in clinical and public-health materials;
- uneven coverage of rare emergencies and complex comorbidities; and
- possible mismatch between written responses and how people communicate in live support conversations.

The latest Chewie 1.2 evaluation shows a known Yoruba limitation: clinical safety decreased from 75.56% before fine-tuning to 68.89% after fine-tuning on the reported Yoruba subset. This result should remain visible to users of the data and model.

## 7. Values and Community Alignment

MotherlyPulse is intended to improve access to understandable health information, support earlier referral, and provide language-aware assistance. It must be used as health information and support, not diagnosis or emergency dispatch. Users should be directed to qualified healthcare professionals and appropriate emergency services when needed.

The project team comprises Prof. (Mrs) F. M. Dahunsi, AI Champion; Engr. Olayiwola Adesoba; and Mr Goodness Ajayi, under the Federal University of Technology Akure, Jade Group, for the Africa AI Upskilling Program. Native-language review has been completed for Yoruba and Nigerian Pidgin, while independent clinical review remains an outstanding governance requirement.

## Intended and Prohibited Uses

Intended uses include supervised research, offline evaluation, development of the MotherlyPulse information-support application, and testing retrieval and safety workflows. Prohibited uses include treating the data as a clinical dataset, claiming patient-level predictive validity, training an autonomous diagnostic system without additional governance, or presenting synthetic ANC risk records as real clinical outcomes.

## Data Access and Related Files

- Training records: [`data/train_{en,yo,pcm}.jsonl`](data/)
- Validation records: [`data/val_{en,yo,pcm}.jsonl`](data/)
- Held-out records: [`data/test_{en,yo,pcm}.jsonl`](data/)
- Fixed prompts: [`MotherlyPulse_Data/04_Conversation_Data/fixed_15_evaluation_prompts.json`](MotherlyPulse_Data/04_Conversation_Data/fixed_15_evaluation_prompts.json)
- Source register: [`MotherlyPulse_Data/01_Sources/`](MotherlyPulse_Data/01_Sources/)
- Passages: [`MotherlyPulse_Data/02_Passages/passages.json`](MotherlyPulse_Data/02_Passages/passages.json)
- Split checks: [`scripts/validate_dataset_splits.py`](scripts/validate_dataset_splits.py)
- Model Card: [`models/MODEL_CARD_CHEWIE_1_2.md`](models/MODEL_CARD_CHEWIE_1_2.md)
- Dataset documentation: [`docs/DATASET_DOCUMENTATION.md`](docs/DATASET_DOCUMENTATION.md)
- Project report: [`capstone_report/CAPSTONE_PROJECT_REPORT.md`](capstone_report/CAPSTONE_PROJECT_REPORT.md)

## Maintenance and Review Status

This card should be reviewed whenever new data, source material, languages, model versions, or clinical guidance is added. Current status is suitable for transparent research and software evaluation. It is not a declaration of clinical approval, independent clinical validation, or unrestricted reuse of every source item.
