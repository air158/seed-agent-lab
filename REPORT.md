# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy** · Completed **148** cycles · Accepted **10** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.85 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.48% |
| Successful open-model proposals | 34 |
| Cycles today | 1 / 4 |
| Model attempts today | 1 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-24T05:58:12.404964+00:00 · github-actions

Model status: `ok`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 0a145abccbdd | bounded-mutation | 713.50 | 694.25 | no |
| 0eba21606fa2 | bounded-mutation | 702.60 | 684.65 | no |
| d53433ad3f49 | qwen-local-cpu | 714.90 | 691.45 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
