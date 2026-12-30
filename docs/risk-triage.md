# Risk triage guide

This guide helps route a use case to proportionate review. It is not a legal classification scheme, compliance determination, or substitute for applicable policy.

## Review dimensions

Assess each dimension with evidence and an accountable reviewer:

- **Impact:** Could an error affect safety, rights, access to essential services, employment, finances, or other consequential interests?
- **Data:** Does the system process personal, sensitive, confidential, regulated, or third-party information?
- **Autonomy:** Can it make or execute decisions without meaningful human review? Can the action be reversed?
- **Reach:** How many people, business processes, or downstream systems could be affected?
- **Exposure:** Is the system externally accessible, connected to tools, or vulnerable to prompt injection, data leakage, or misuse?
- **Uncertainty:** Are intended use, model behavior, evaluation coverage, or provider commitments unclear?

## Routing

1. **Stop and escalate** when the use is prohibited by applicable policy or law, a serious harm is plausible without a viable control, or required ownership is missing.
2. **Enhanced review** when the use may materially affect people, handles sensitive data, acts autonomously, connects to consequential systems, or has substantial uncertainty. Require documented risk, privacy, security, and domain review as applicable.
3. **Standard review** for bounded, reversible, lower-impact use with approved data and a named owner. Still require evaluation, user disclosure where appropriate, monitoring, and an incident route.
4. **Re-triage** after changes to purpose, users, data, model/provider, autonomy, tools, scale, or observed incidents.

Use the highest credible impact to route review; do not average away a severe dimension. A numeric score may support prioritization only when its definitions, weighting, evidence quality, override rules, and decision authority are documented. A low score never overrides a credible severe harm.

## Decision record

Record the use-case identifier and version, evidence reviewed, unresolved questions, route selected, decision owner, controls, conditions, stop triggers, and next review date. Keep the record with the [use-case intake](../templates/use-case-intake.md).
