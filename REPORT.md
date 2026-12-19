# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy_without_llm** · Completed **135** cycles · Accepted **9** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.45 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.42% |
| Successful open-model proposals | 31 |
| Cycles today | 4 / 4 |
| Model attempts today | 2 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-19T21:12:59.961666+00:00 · github-actions

Model status: `not_requested`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 8053211f5ce9 | bounded-mutation | 615.25 | 623.55 | no |
| a3572fbe98ff | bounded-mutation | 690.75 | 699.20 | no |
| d8ac47a80b1b | bounded-mutation | 712.00 | 717.10 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
