# Requirements traceability — MTL-SOLO-AI-065

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Flatten and freeze a reproducible group-disjoint sample of dev article titles, labels and IDs; balance answerability sufficiently in each subset. Keep final test untouched for tuning. | D1 | AC1 | T1 plus artefact |
| R2 — Run model once per context-question, obtain best nonempty span and documented no-answer score or confidence; baseline always returns best span. Record model revision and score semantics; invalid/noncontext spans are rejected. | D2 | AC2 | T2 plus artefact |
| R3 — On calibration only choose one abstention rule/threshold balancing false answers and coverage. Keep same model and fix threshold before final test. | D2 | AC2 | T3 plus artefact |
| R4 — Report normalized exact match and token F1 (best over references; empty for impossible), false-answer rate among impossible, answerable coverage and abstention precision. Inspect five mistakes and compare baseline vs threshold on same IDs. | D3 | AC3 | T4 plus artefact |
| R5 — Recommend supervised adoption/rework. Published SQuAD dev may have influenced pretrained model development; this is a benchmark exercise, not independent real-world hallucination proof. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
