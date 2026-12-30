# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Report normalized exact match and token F1 (best over references; empty for impossible), false-answer rate among impossible, answerable coverage and abstention precision. Inspect five mistakes and compare baseline vs threshold on same IDs.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Group split | Intersect titles and IDs calibration vs final. | Zero overlaps; both classes documented. |
| T2 — Input leakage | Inspect 5 input payloads and scoring configuration. | No answers or is_impossible in model inputs; threshold frozen. |
| T3 — Span validity | Test invalid substring, blank, and score boundary. | Nonempty output must be context-supported span; threshold reproducible. |
| T4 — Metric audit | Hand score five cases including empty/alternative reference. | Agrees with reported normalization and denominators. |
| T5 — Rerun | Repeat final prediction/evaluation from frozen manifest. | Same IDs and threshold; deterministic scores or variation documented. |
