# AI Answer Reliability and Hallucination Evaluation

**MTL-SOLO-AI-065 · Mettelo Solo Project · Artificial Intelligence · Intermediate · 7–10 days · One participant**

## 1. What you are building

A passage-based assistant may return an answer even when its source paragraph does not contain the answer. The owner needs an evidence-based abstention policy.

**Stakeholder:** Knowledge assistant product owner (simulated professional assignment).

**Business decision:** Should the assistant use a conservative abstention threshold or retain manual review?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [SQuAD 2.0 dev JSON (4 MB)](https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json)
- [Official dataset explorer](https://rajpurkar.github.io/SQuAD-explorer/)



1. **[Stanford SQuAD 2.0](https://rajpurkar.github.io/SQuAD-explorer/)** — Download Dev Set v2.0 (4 MB) at https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json ; read JSON hierarchy data/title/paragraphs/context/qas/id/question/is_impossible/answers. Official hidden test is not accessible.
   - Rights: CC BY-SA 4.0; cite Rajpurkar et al. and honour applicable share-alike for adapted data.
2. **[Suggested local model](https://huggingface.co/deepset/minilm-uncased-squad2)** — Read model card and license; use local transformers/PyTorch (model card notes QA pipeline uses transformers v4); download revision, pin tested environment. Alternative compatible local extractive model with explicit abstention scoring allowed.
   - Rights: Model card CC BY 4.0; credit deepset, check chosen revision and separate dataset rights.

### Direct access and exact file selection

- **[SQuAD 2.0 dev JSON](https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json)** — Save as data/raw/dev-v2.0.json; official dev only.
- **[MiniLM QA model card and weights](https://huggingface.co/deepset/minilm-uncased-squad2)** — Download local model through transformers; read CC BY licence, record revision; no paid API.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** article title, paragraph context, question ID/text, is_impossible, reference answer strings/spans, predicted span, score, abstention flag. Gold labels never input to model.

**Scope:** SQuAD 2.0 dev JSON sample of 200–300 questions including both answerable/unanswerable, 60–100 calibration and ≥140 final test where feasible, disjoint article groups; one fixed local extractive QA model; no model training required.

**First checkpoint:** Open JSON, print one answerable and unanswerable example; run one local inference using context and question only.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. How often does always-answer produce false answers on impossible questions?
2. Does calibration-based abstention reduce false answers without excessively suppressing answerable cases?
3. Which mistakes remain and when should human review be required?

## 4. How to complete the project

1. **Explore and scope:** Flatten and freeze a reproducible group-disjoint sample of dev article titles, labels and IDs; balance answerability sufficiently in each subset. Keep final test untouched for tuning.
2. **Prepare data:** Run model once per context-question, obtain best nonempty span and documented no-answer score or confidence; baseline always returns best span. Record model revision and score semantics; invalid/noncontext spans are rejected.
3. **Build and analyse:** On calibration only choose one abstention rule/threshold balancing false answers and coverage. Keep same model and fix threshold before final test.
4. **Evaluate and validate:** Report normalized exact match and token F1 (best over references; empty for impossible), false-answer rate among impossible, answerable coverage and abstention precision. Inspect five mistakes and compare baseline vs threshold on same IDs.
5. **Recommend and hand over:** Recommend supervised adoption/rework. Published SQuAD dev may have influenced pretrained model development; this is a benchmark exercise, not independent real-world hallucination proof.

**Recommended path:** Default: 240 public dev questions, 80 calibration / 160 final, grouped by article; target both classes in each, record exact counts. No official hidden test claim.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** One local inference succeeds on a single context and question; logged model output contains an answer, start/end and score, with gold labels excluded from input.

**Tools:** Python, pandas, transformers v4-compatible, PyTorch CPU; no paid LLM API. Use model-card local inference; don't rely on model's default threshold without recording it.

**Learning resources:** <https://huggingface.co/docs/transformers/v4.52.0/tasks/question_answering> · <https://rajpurkar.github.io/SQuAD-explorer/>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** config/splits.csv and source manifest
- **D2 — Implementation:** src/evaluate.py or notebook, frozen threshold/config, model revision
- **D3 — Measured results:** evaluation/predictions.csv, outputs/metrics.csv and five error cases
- **D4 — Validation:** test results including split and manual audit
- **D5 — Handover:** recommendation.md and local runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Exact match/token F1 | Report normalized exact match and best-reference token F1 on same test IDs; show both methods. |
| K2 | False-answer rate | Nonempty predictions on impossible / impossible count; proposed reduction vs always-answer. |
| K3 | Answerable coverage | Nonempty outputs on answerable / answerable count; proposed ≥70% without claiming success guaranteed. |
| K4 | Abstention precision | Impossible among abstained / all abstained; report denominator, undefined if zero. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: 20 impossible questions, baseline answers 20, guarded method answers 5; false-answer rate 100% vs 25%. This does not imply general hallucination elimination.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-AI-065-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** Passage-level extractive QA only; no RAG corpus, fine-tuning, production deployment, general hallucination or model-safety guarantee.

---
**Mettelo — Built for What’s Next**
