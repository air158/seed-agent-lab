# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy_without_llm** · Completed **142** cycles · Accepted **10** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.85 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.48% |
| Successful open-model proposals | 33 |
| Cycles today | 1 / 4 |
| Model attempts today | 1 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-22T00:29:00.514478+00:00 · github-actions

Model status: `unavailable`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| f8a5bbe2993f | bounded-mutation | 715.90 | 708.00 | no |
| edd8ae590994 | bounded-mutation | 712.50 | 710.20 | no |
| d30a66221882 | bounded-mutation | 714.00 | 711.35 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
