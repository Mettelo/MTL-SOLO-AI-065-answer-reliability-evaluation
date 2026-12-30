# Data acquisition — MTL-SOLO-AI-065

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


1. **[Stanford SQuAD 2.0](https://rajpurkar.github.io/SQuAD-explorer/)** — Download Dev Set v2.0 (4 MB) at https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json ; read JSON hierarchy data/title/paragraphs/context/qas/id/question/is_impossible/answers. Official hidden test is not accessible.
   - Rights: CC BY-SA 4.0; cite Rajpurkar et al. and honour applicable share-alike for adapted data.
2. **[Suggested local model](https://huggingface.co/deepset/minilm-uncased-squad2)** — Read model card and license; use local transformers/PyTorch (model card notes QA pipeline uses transformers v4); download revision, pin tested environment. Alternative compatible local extractive model with explicit abstention scoring allowed.
   - Rights: Model card CC BY 4.0; credit deepset, check chosen revision and separate dataset rights.

## Data grain and expected fields
article title, paragraph context, question ID/text, is_impossible, reference answer strings/spans, predicted span, score, abstention flag. Gold labels never input to model.

SQuAD 2.0 dev JSON sample of 200–300 questions including both answerable/unanswerable, 60–100 calibration and ≥140 final test where feasible, disjoint article groups; one fixed local extractive QA model; no model training required.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).


### Direct access and exact file selection

- **[SQuAD 2.0 dev JSON](https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json)** — Save as data/raw/dev-v2.0.json; official dev only.
- **[MiniLM QA model card and weights](https://huggingface.co/deepset/minilm-uncased-squad2)** — Download local model through transformers; read CC BY licence, record revision; no paid API.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
