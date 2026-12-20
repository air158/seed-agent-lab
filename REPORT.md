# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy** · Completed **137** cycles · Accepted **9** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.45 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.42% |
| Successful open-model proposals | 33 |
| Cycles today | 2 / 4 |
| Model attempts today | 2 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-20T12:04:55.334188+00:00 · github-actions

Model status: `ok`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 607d620075f8 | bounded-mutation | 696.85 | 705.10 | no |
| a93be083ce24 | bounded-mutation | 703.80 | 718.55 | no |
| 9a9d6272dc9d | qwen-local-cpu | 708.30 | 717.65 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
