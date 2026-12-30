# METRICS3.1 | Evidence-based diagnostic SFT

Internal release candidate. Public distribution and data licensing remain pending. The task is to answer a question after execution using supplied evidence. These examples include outcomes that would be unavailable when choosing an action. Keep them separate from pre-decision prompts.

| Directory | train.jsonl | valid.jsonl | Source |
|---|---:|---:|---|
| observed | 576 | 96 | Structured view C of historical A2-ORFO evidence, with rule-derived answers |
| augmented | 216 | 36 | Derived exercises with deliberately changed or missing evidence |
| metadata | 216 | 36 | Augmentation index only, exclude from training |

For the first experiment use observed/train.jsonl. For robustness, add augmented/train.jsonl. Reserve the corresponding valid files for validation. Each line contains messages with system, user and assistant turns in Chinese. Supervise the assistant JSON containing value and refs, where references are local to that question. A null value with no references denotes insufficient evidence when none is supplied. A missing measurement reported explicitly may have a reference. Raw reports and human review files are excluded. Answers are programmatic and have not all been manually reviewed.

Training sources are ASAP7 AES, ASAP7 JPEG and Nangate45 AES. Validation uses Nangate45 JPEG. IBEX is withheld in this diagnosis set. If combined with operations data, exclude its IBEX comparisons as well for a true IBEX holdout.

The augmented training set contains 120 conflicting CTS parameter examples, 72 cases with all relevant evidence removed, and 24 with one role missing. The validation counts are 20, 12 and 4. Synthetic examples exercise robustness and do not describe additional observed runs. Each metadata line maps the one-based augmented line to base_line in the observed file of the same split. The v2 replays of 144 training and 24 validation examples were excluded after checking equality with the originals. The raw and structured views of each original question share a label, so only the structured view is included.

Verify integrity with `shasum -a 256 -c SHA256SUMS` in this directory.
