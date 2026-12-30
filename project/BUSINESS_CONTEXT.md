# Business case study — AI Answer Reliability and Hallucination Evaluation

## Client and situation
Knowledge assistant product owner is the simulated commissioner, not a real engagement or endorsement. A passage-based assistant may return an answer even when its source paragraph does not contain the answer. The owner needs an evidence-based abstention policy.

## Objective and decision
Should the assistant use a conservative abstention threshold or retain manual review?

## Scope and assumptions
SQuAD 2.0 dev JSON sample of 200–300 questions including both answerable/unanswerable, 60–100 calibration and ≥140 final test where feasible, disjoint article groups; one fixed local extractive QA model; no model training required. Data represent their documented release and coverage; verify actual schema and values. Timebox 7–10 days, one participant, no paid service.

## Questions
1. How often does always-answer produce false answers on impossible questions?
2. Does calibration-based abstention reduce false answers without excessively suppressing answerable cases?
3. Which mistakes remain and when should human review be required?

## Intended value
A traceable result helps the sponsor prioritise further review, understand uncertainty and avoid decisions based on unverified inputs. No benefits are claimed before evaluation.

## Success and trade-offs
| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Exact match/token F1 | Report normalized exact match and best-reference token F1 on same test IDs; show both methods. |
| K2 | False-answer rate | Nonempty predictions on impossible / impossible count; proposed reduction vs always-answer. |
| K3 | Answerable coverage | Nonempty outputs on answerable / answerable count; proposed ≥70% without claiming success guaranteed. |
| K4 | Abstention precision | Impossible among abstained / all abstained; report denominator, undefined if zero. |

## Limitations
Passage-level extractive QA only; no RAG corpus, fine-tuning, production deployment, general hallucination or model-safety guarantee.

## Handover
One-page decision briefing with three measured findings, two next actions and one significant uncertainty. Distinguish evidence from assumptions or proposed thresholds.
