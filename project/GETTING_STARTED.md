# Getting started — AI Answer Reliability and Hallucination Evaluation

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. Python, pandas, transformers v4-compatible, PyTorch CPU; no paid LLM API. Use model-card local inference; don't rely on model's default threshold without recording it. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://huggingface.co/docs/transformers/v4.52.0/tasks/question_answering> · <https://rajpurkar.github.io/SQuAD-explorer/>.

## First session (30–90 minutes excluding downloads/install)

1. **[Stanford SQuAD 2.0](https://rajpurkar.github.io/SQuAD-explorer/)** — Download Dev Set v2.0 (4 MB) at https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json ; read JSON hierarchy data/title/paragraphs/context/qas/id/question/is_impossible/answers. Official hidden test is not accessible.
   - Rights: CC BY-SA 4.0; cite Rajpurkar et al. and honour applicable share-alike for adapted data.
2. **[Suggested local model](https://huggingface.co/deepset/minilm-uncased-squad2)** — Read model card and license; use local transformers/PyTorch (model card notes QA pipeline uses transformers v4); download revision, pin tested environment. Alternative compatible local extractive model with explicit abstention scoring allowed.
   - Rights: Model card CC BY 4.0; credit deepset, check chosen revision and separate dataset rights.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open JSON, print one answerable and unanswerable example; run one local inference using context and question only.

## Day 1–2 — Discovery

Flatten and freeze a reproducible group-disjoint sample of dev article titles, labels and IDs; balance answerability sufficiently in each subset. Keep final test untouched for tuning.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze SQuAD 2.0 dev JSON sample of 200–300 questions including both answerable/unanswerable, 60–100 calibration and ≥140 final test where feasible, disjoint article groups; one fixed local extractive QA model; no model training required. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. How often does always-answer produce false answers on impossible questions?
2. Does calibration-based abstention reduce false answers without excessively suppressing answerable cases?
3. Which mistakes remain and when should human review be required?

## Days 2–5 — Build

Run model once per context-question, obtain best nonempty span and documented no-answer score or confidence; baseline always returns best span. Record model revision and score semantics; invalid/noncontext spans are rejected.

On calibration only choose one abstention rule/threshold balancing false answers and coverage. Keep same model and fix threshold before final test.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: config/splits.csv: id,article,split; evaluation/predictions.csv: id,method,answerability,prediction,score,abstain,exact_match,token_f1; outputs/metrics.csv; reference excerpts stored only in accordance with licence.

## Days 5–8 — Validate

Report normalized exact match and token F1 (best over references; empty for impossible), false-answer rate among impossible, answerable coverage and abstention precision. Inspect five mistakes and compare baseline vs threshold on same IDs.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Group split | Intersect titles and IDs calibration vs final. | Zero overlaps; both classes documented. |
| T2 — Input leakage | Inspect 5 input payloads and scoring configuration. | No answers or is_impossible in model inputs; threshold frozen. |
| T3 — Span validity | Test invalid substring, blank, and score boundary. | Nonempty output must be context-supported span; threshold reproducible. |
| T4 — Metric audit | Hand score five cases including empty/alternative reference. | Agrees with reported normalization and denominators. |
| T5 — Rerun | Repeat final prediction/evaluation from frozen manifest. | Same IDs and threshold; deterministic scores or variation documented. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Exact match/token F1 | Report normalized exact match and best-reference token F1 on same test IDs; show both methods. |
| K2 | False-answer rate | Nonempty predictions on impossible / impossible count; proposed reduction vs always-answer. |
| K3 | Answerable coverage | Nonempty outputs on answerable / answerable count; proposed ≥70% without claiming success guaranteed. |
| K4 | Abstention precision | Impossible among abstained / all abstained; report denominator, undefined if zero. |

## Final days — Handover

Recommend supervised adoption/rework. Published SQuAD dev may have influenced pretrained model development; this is a benchmark exercise, not independent real-world hallucination proof.

- **D1 — Discovery and governance:** config/splits.csv and source manifest
- **D2 — Implementation:** src/evaluate.py or notebook, frozen threshold/config, model revision
- **D3 — Measured results:** evaluation/predictions.csv, outputs/metrics.csv and five error cases
- **D4 — Validation:** test results including split and manual audit
- **D5 — Handover:** recommendation.md and local runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 7–10 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. Passage-level extractive QA only; no RAG corpus, fine-tuning, production deployment, general hallucination or model-safety guarantee.

**Interpretation example (not project results):** Illustrative: 20 impossible questions, baseline answers 20, guarded method answers 5; false-answer rate 100% vs 25%. This does not imply general hallucination elimination.
