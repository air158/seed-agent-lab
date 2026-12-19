# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy** · Completed **133** cycles · Accepted **9** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.45 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.42% |
| Successful open-model proposals | 31 |
| Cycles today | 2 / 4 |
| Model attempts today | 2 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-19T11:57:08.623723+00:00 · github-actions

Model status: `ok`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 16027b693f12 | bounded-mutation | 695.00 | 698.80 | no |
| b3aa28a9ee1b | bounded-mutation | 616.45 | 618.20 | no |
| b4441400b2f9 | qwen-local-cpu | 716.45 | 717.85 | yes |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
