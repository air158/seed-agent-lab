# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy_without_llm** · Completed **138** cycles · Accepted **9** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.45 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.42% |
| Successful open-model proposals | 33 |
| Cycles today | 3 / 4 |
| Model attempts today | 2 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-20T17:16:42.352624+00:00 · github-actions

Model status: `not_requested`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 63bb61204314 | bounded-mutation | 715.65 | 729.10 | no |
| 0b4b3faaab5d | bounded-mutation | 706.50 | 721.10 | no |
| b4441400b2f9 | bounded-mutation | 716.45 | 729.20 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
