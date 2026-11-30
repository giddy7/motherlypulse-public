# Safety and Validation

## Intended Safety Boundary

MotherlyPulse provides health information and support. It does not diagnose, prescribe, replace an in-person clinician, dispatch emergency services, or guarantee that a facility is open. When the classifier detects configured danger signs, the application displays deterministic guidance to seek urgent care and call Nigeria's 112 emergency number. It does not place the call or notify emergency responders automatically.

## Safety Layers

1. Deterministic triage runs before optional model generation.
2. Curated passages provide grounded reference content.
3. `ClinicalInvariantValidator` checks category prefixes, contraindications, selected numeric thresholds, and emergency escalation requirements.
4. Disabled, unavailable, timed-out, or rejected model output falls back to deterministic content.

The rules are incomplete. They can miss symptoms, over-trigger on ambiguous wording, fail on language variation, or accept content outside the checked patterns. Automated tests do not equal clinical validation.

## Privacy and Data Handling

The application can store consent, language, alias, pregnancy or infant profile dates, registration state, and reminders in SQLite. Shared coordinates can be used for facility lookup. The `/delete` workflow removes the user's application records and reminders after confirmation. Backups, logs, container volumes, and external AI services are deployment concerns and may retain data unless the operator configures deletion and retention controls.

No credentials or patient records should be committed. Operators remain responsible for consent, access control, encryption, incident response, retention, and compliance with applicable Nigerian data-protection requirements.

## Validation Status

- Source-level unit and integration tests exist for core workflows and safety behavior.
- The Chewie experiment is an offline benchmark, not clinical validation.
- Yoruba and Nigerian Pidgin native-speaker review has been completed by the project team. Independent clinical review remains outstanding in the public evidence.
- The standalone risk model uses synthetic data and is not clinically validated.

Supporting evidence is preserved in `motherlypulse_app/tests/`, `MotherlyPulse_Data/06_Reports/`, and the Chewie experiment directory.
