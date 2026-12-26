# Seed Agent Lab

> Automated experiment record. Scores measure synthetic task queues, not real-world value or general intelligence.

Status: **healthy_without_llm** · Completed **154** cycles · Accepted **10** improvements

| Metric | Current result |
|---|---|
| Fixed training-set task value | 716.85 |
| Initial policy baseline | 686.10 |
| Change from baseline | +4.48% |
| Successful open-model proposals | 35 |
| Cycles today | 1 / 4 |
| Model attempts today | 1 / 2 |

At most 3 candidates per cycle. Candidates are parameter data, not new servers, accounts or schedulers.

Latest experiment: 2026-12-26T05:46:24.167829+00:00 · github-actions

Model status: `unavailable`

| Candidate | Origin | Training score | Evaluation score | Accepted |
|---|---|---:|---:|---|
| 1ac7b47ee24c | bounded-mutation | 715.90 | 721.10 | no |
| 5ac2962b7f04 | bounded-mutation | 712.50 | 720.70 | no |
| 6452ad81f050 | bounded-mutation | 716.85 | 720.70 | no |

The evaluation set rotates each generation and participates in selection. It is not an untouched final test set; do not compare its scores across generations. The training set is fixed.

Pause: set `enabled` to `false` in `control.json`, or disable the Actions workflow.
The experiment will not re-enable itself; resuming requires the project owner.
