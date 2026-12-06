# Handoff message example

> **Fictional example.** Not real data.

```json
{
  "from": "Work-systems reports",
  "to": "Technical team lead",
  "claim": "The daily report for System A has shown the same warning code for three consecutive days.",
  "classification": "FACT",
  "confidence": "high",
  "evidence": "Daily reports, days 1-3 (stored in Storage under the System A record)",
  "assumptions": [
    "The report source is accurate"
  ],
  "uncertainties": [
    "Whether the warning is a sensor fault or a real condition"
  ],
  "recommended_next_action": "Have the operator review the warning at the next maintenance window.",
  "operator_authorization_needed": false,
  "relay_hint": "batch"
}
```

A second claim from the same specialist, showing a weaker classification:

```json
{
  "claim": "The warning may be caused by a stale configuration.",
  "classification": "HYPOTHESIS",
  "confidence": "low",
  "evidence": "The pattern matches a common cause; no inspection has been done.",
  "assumptions": ["The configuration has not been reviewed recently"],
  "uncertainties": ["No recent change record found in Storage"],
  "recommended_next_action": "Inspect the configuration.",
  "operator_authorization_needed": false
}
```
