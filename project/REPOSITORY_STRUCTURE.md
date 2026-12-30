# Delivery repository structure

```
README.md
CONTRIBUTIONS.md
project/                 # specification and rubric
config/                  # scope and settings/splits
analysis/                # notebooks, QGIS/BI projects, SQL or scripts
src/                     # reusable code if applicable
data/raw/                # original data kept locally (ignored)
data/processed/          # generated data kept locally (ignored)
data/metadata/            # source manifest and dictionaries
docs/01-discovery/       # requirements, profile, scope
docs/02-implementation/  # methods and decisions
docs/03-validation/      # tests and evidence
docs/04-handover/        # recommendation and runbook
outputs/                 # required shareable outputs
evaluation/              # model evidence where applicable
tests/                   # executable or manual checks
submission/              # completed evidence index
```

- **D1 — Discovery and governance:** config/splits.csv and source manifest
- **D2 — Implementation:** src/evaluate.py or notebook, frozen threshold/config, model revision
- **D3 — Measured results:** evaluation/predictions.csv, outputs/metrics.csv and five error cases
- **D4 — Validation:** test results including split and manual audit
- **D5 — Handover:** recommendation.md and local runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

config/splits.csv: id,article,split; evaluation/predictions.csv: id,method,answerability,prediction,score,abstain,exact_match,token_f1; outputs/metrics.csv; reference excerpts stored only in accordance with licence.

Use clear relative paths and preserve data licensing. Add files as you implement; placeholders are not completed work.


The master also contains `project/PRACTICAL_WALKTHROUGH.md`, the recommended implementation pathway.
