# Measurable success outcomes — MTL-SOLO-AI-065

Should the assistant use a conservative abstention threshold or retain manual review?

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Exact match/token F1 | Report normalized exact match and best-reference token F1 on same test IDs; show both methods. |
| K2 | False-answer rate | Nonempty predictions on impossible / impossible count; proposed reduction vs always-answer. |
| K3 | Answerable coverage | Nonempty outputs on answerable / answerable count; proposed ≥70% without claiming success guaranteed. |
| K4 | Abstention precision | Impossible among abstained / all abstained; report denominator, undefined if zero. |

Report actual values, exact denominator and unit, calculation query/script, release and filter, exceptions and comparisons. Missing metric is unavailable, not zero. Proposed targets are not results; if model misses target explain retain/rework decision. Independent manual/source spot checks required.

**Worked illustration:** Illustrative: 20 impossible questions, baseline answers 20, guarded method answers 5; false-answer rate 100% vs 25%. This does not imply general hallucination elimination.

Record all results in final submission; no unsupported generalisation. Passage-level extractive QA only; no RAG corpus, fine-tuning, production deployment, general hallucination or model-safety guarantee.
