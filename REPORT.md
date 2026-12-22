# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy_without_llm** · Completed **144** cycles · Accepted **10** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.85 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.48% |
| Successful open-model proposals | 33 |
| Cycles today | 3 / 4 |
| Model attempts today | 2 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-22T22:59:34.262317+00:00 · github-actions

Model status: `not_requested`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 2d3933a3340a | bounded-mutation | 693.80 | 687.40 | no |
| fc4f5e79c494 | bounded-mutation | 716.25 | 704.50 | no |
| c4380776d875 | bounded-mutation | 712.60 | 705.25 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
