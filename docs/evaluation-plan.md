# Evaluation plan

Evaluation is specific to the intended use, affected people, deployment context, and model version. A single benchmark score does not establish safety or fitness for purpose.

## Plan before testing

- State the intended and prohibited uses.
- Identify affected user groups and foreseeable failure or misuse cases.
- Define measures, acceptance thresholds, uncertainty, and who can approve an exception.
- Version the model, prompts, tools, datasets, and evaluation code.
- Use data that is authorized, representative enough for the decision, and minimized.

## Evaluation dimensions

| Dimension | Example evidence |
| --- | --- |
| Task quality | Task-specific accuracy or rubric review against a labeled sample |
| Safety | Harmful-output, privacy leakage, refusal, and escalation tests |
| Robustness | Perturbations, ambiguous inputs, out-of-scope requests, and tool failures |
| Fairness | Error and outcome comparisons across relevant, lawfully assessed groups |
| Human factors | Reviewer comprehension, override ability, workload, and contestability |
| Operations | Latency, failure handling, cost assumptions, monitoring, and rollback |

Use holdout cases where feasible; avoid tuning against the final evaluation set. Report sample size, confidence or uncertainty, subgroup limitations, known blind spots, and failures—not just the overall pass rate. Add regression cases after incidents and material changes.

## Release decision

Record which thresholds passed, which did not, compensating controls, residual risks, decision owner, monitoring owner, stop triggers, and next review date. If evidence is insufficient for the potential impact, defer or narrow the use rather than implying assurance.
