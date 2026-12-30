# Acceptance criteria — MTL-SOLO-AI-065

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Group split | Intersect titles and IDs calibration vs final. | Zero overlaps; both classes documented. |
| T2 — Input leakage | Inspect 5 input payloads and scoring configuration. | No answers or is_impossible in model inputs; threshold frozen. |
| T3 — Span validity | Test invalid substring, blank, and score boundary. | Nonempty output must be context-supported span; threshold reproducible. |
| T4 — Metric audit | Hand score five cases including empty/alternative reference. | Agrees with reported normalization and denominators. |
| T5 — Rerun | Repeat final prediction/evaluation from frozen manifest. | Same IDs and threshold; deterministic scores or variation documented. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
