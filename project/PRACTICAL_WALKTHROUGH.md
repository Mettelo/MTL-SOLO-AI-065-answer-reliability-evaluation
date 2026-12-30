# Practical implementation walkthrough — AI Answer Reliability and Hallucination Evaluation

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: 240 public dev questions, 80 calibration / 160 final, grouped by article; target both classes in each, record exact counts. No official hidden test claim.

## 2. Acquire actual data
- **[SQuAD 2.0 dev JSON](https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json)** — Save as data/raw/dev-v2.0.json; official dev only.
- **[MiniLM QA model card and weights](https://huggingface.co/deepset/minilm-uncased-squad2)** — Download local model through transformers; read CC BY licence, record revision; no paid API.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Create Python venv, install `pip install pandas torch 'transformers<5'` (quote package on your shell). Read JSON using `json.load(open(...,encoding='utf-8'))`; iterate data > paragraphs > qas. Keep article title, context, question, ID, is_impossible and answers separate. Print one answerable and impossible record without sending labels to model.

### Step 2
Choose seed 42 and disjoint article title groups; write `config/splits.csv`. Select question subsets with both classes, avoid same paragraph in splits. Check final counts before evaluation. Never select on predicted outcomes.

### Step 3
Use `transformers.pipeline('question-answering', model='deepset/minilm-uncased-squad2', device=-1)` with v4. For a single example pass only `question` and `context`; read model card docs. Compare always-answer (`handle_impossible_answer=False`) to a fixed score cut-off using same best nonempty span. Score ranges are model confidence proxies, not calibrated probabilities; if you choose a different no-answer score, document its direction. Reject nonempty predictions not found in context; check long-context truncation behaviour.

### Step 4
Run calibration only; pick one threshold from e.g. 0.2, 0.4, 0.6, 0.8 by false-answer reduction subject to proposed answerable coverage, then freeze threshold. Run both on final IDs, compute normalized exact match/token F1 over best reference, empty correct only for impossible questions. Use the [official SQuAD evaluator page](https://rajpurkar.github.io/SQuAD-explorer/) or implement and audit same normalization logic.

### Step 5
Report confusion between answerable/impossible vs abstained, denominators and five mistakes; use model ID/revision and observed runtime. SQuAD dev is a published benchmark possibly used in model selection; no general hallucination guarantee.


## 4. Completion checkpoint

One local inference succeeds on a single context and question; logged model output contains an answer, start/end and score, with gold labels excluded from input.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
