# Local build and reproducibility

Python, pandas, transformers v4-compatible, PyTorch CPU; no paid LLM API. Use model-card local inference; don't rely on model's default threshold without recording it.

1. **Explore and scope:** Flatten and freeze a reproducible group-disjoint sample of dev article titles, labels and IDs; balance answerability sufficiently in each subset. Keep final test untouched for tuning.
2. **Prepare data:** Run model once per context-question, obtain best nonempty span and documented no-answer score or confidence; baseline always returns best span. Record model revision and score semantics; invalid/noncontext spans are rejected.
3. **Build and analyse:** On calibration only choose one abstention rule/threshold balancing false answers and coverage. Keep same model and fix threshold before final test.
4. **Evaluate and validate:** Report normalized exact match and token F1 (best over references; empty for impossible), false-answer rate among impossible, answerable coverage and abstention precision. Inspect five mistakes and compare baseline vs threshold on same IDs.
5. **Recommend and hand over:** Recommend supervised adoption/rework. Published SQuAD dev may have influenced pretrained model development; this is a benchmark exercise, not independent real-world hallucination proof.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
config/splits.csv: id,article,split; evaluation/predictions.csv: id,method,answerability,prediction,score,abstain,exact_match,token_f1; outputs/metrics.csv; reference excerpts stored only in accordance with licence.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
