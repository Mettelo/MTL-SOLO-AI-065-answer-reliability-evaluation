# Project brief — MTL-SOLO-AI-065

**AI Answer Reliability and Hallucination Evaluation** | Artificial Intelligence | 7–10 days | Intermediate | Solo

## Commission
A passage-based assistant may return an answer even when its source paragraph does not contain the answer. The owner needs an evidence-based abstention policy.

Stakeholder: Knowledge assistant product owner. Decision: Should the assistant use a conservative abstention threshold or retain manual review?

## Scope
SQuAD 2.0 dev JSON sample of 200–300 questions including both answerable/unanswerable, 60–100 calibration and ≥140 final test where feasible, disjoint article groups; one fixed local extractive QA model; no model training required.

## Required questions
1. How often does always-answer produce false answers on impossible questions?
2. Does calibration-based abstention reduce false answers without excessively suppressing answerable cases?
3. Which mistakes remain and when should human review be required?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Flatten and freeze a reproducible group-disjoint sample of dev article titles, labels and IDs; balance answerability sufficiently in each subset. Keep final test untouched for tuning.
- R2: Run model once per context-question, obtain best nonempty span and documented no-answer score or confidence; baseline always returns best span. Record model revision and score semantics; invalid/noncontext spans are rejected.
- R3: On calibration only choose one abstention rule/threshold balancing false answers and coverage. Keep same model and fix threshold before final test.
- R4: Report normalized exact match and token F1 (best over references; empty for impossible), false-answer rate among impossible, answerable coverage and abstention precision. Inspect five mistakes and compare baseline vs threshold on same IDs.
- R5: Recommend supervised adoption/rework. Published SQuAD dev may have influenced pretrained model development; this is a benchmark exercise, not independent real-world hallucination proof.

## Data
1. **[Stanford SQuAD 2.0](https://rajpurkar.github.io/SQuAD-explorer/)** — Download Dev Set v2.0 (4 MB) at https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json ; read JSON hierarchy data/title/paragraphs/context/qas/id/question/is_impossible/answers. Official hidden test is not accessible.
   - Rights: CC BY-SA 4.0; cite Rajpurkar et al. and honour applicable share-alike for adapted data.
2. **[Suggested local model](https://huggingface.co/deepset/minilm-uncased-squad2)** — Read model card and license; use local transformers/PyTorch (model card notes QA pipeline uses transformers v4); download revision, pin tested environment. Alternative compatible local extractive model with explicit abstention scoring allowed.
   - Rights: Model card CC BY 4.0; credit deepset, check chosen revision and separate dataset rights.

## Output contract
config/splits.csv: id,article,split; evaluation/predictions.csv: id,method,answerability,prediction,score,abstain,exact_match,token_f1; outputs/metrics.csv; reference excerpts stored only in accordance with licence.

## Acceptance and handover
- **D1 — Discovery and governance:** config/splits.csv and source manifest
- **D2 — Implementation:** src/evaluate.py or notebook, frozen threshold/config, model revision
- **D3 — Measured results:** evaluation/predictions.csv, outputs/metrics.csv and five error cases
- **D4 — Validation:** test results including split and manual audit
- **D5 — Handover:** recommendation.md and local runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Exact match/token F1 | Report normalized exact match and best-reference token F1 on same test IDs; show both methods. |
| K2 | False-answer rate | Nonempty predictions on impossible / impossible count; proposed reduction vs always-answer. |
| K3 | Answerable coverage | Nonempty outputs on answerable / answerable count; proposed ≥70% without claiming success guaranteed. |
| K4 | Abstention precision | Impossible among abstained / all abstained; report denominator, undefined if zero. |

Passage-level extractive QA only; no RAG corpus, fine-tuning, production deployment, general hallucination or model-safety guarantee.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
