# Implementation evidence

Save method decisions, configuration and data/metric dictionary. Run model once per context-question, obtain best nonempty span and documented no-answer score or confidence; baseline always returns best span. Record model revision and score semantics; invalid/noncontext spans are rejected.

On calibration only choose one abstention rule/threshold balancing false answers and coverage. Keep same model and fix threshold before final test.

Contract: config/splits.csv: id,article,split; evaluation/predictions.csv: id,method,answerability,prediction,score,abstain,exact_match,token_f1; outputs/metrics.csv; reference excerpts stored only in accordance with licence.
