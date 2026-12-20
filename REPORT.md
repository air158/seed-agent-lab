# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy** · Completed **136** cycles · Accepted **9** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.45 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.42% |
| Successful open-model proposals | 32 |
| Cycles today | 1 / 4 |
| Model attempts today | 1 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-20T04:53:27.073844+00:00 · github-actions

Model status: `ok`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 982bf60ebe4c | bounded-mutation | 685.90 | 683.45 | no |
| 65f1c9ed1a15 | bounded-mutation | 677.35 | 679.75 | no |
| 34830970cbdf | qwen-local-cpu | 707.60 | 708.45 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
