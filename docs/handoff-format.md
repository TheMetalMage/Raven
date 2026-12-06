# Handoff format

Every finding passed between agents, or from an agent to Raven, uses the same structure. The structure makes uncertainty visible and makes conflicts easy to compare.

## Fields

| Field | Content |
|---|---|
| **Claim** | The finding, in one or two plain sentences. |
| **Classification** | `FACT`, `INFERENCE`, `ASSUMPTION`, or `HYPOTHESIS`. |
| **Confidence** | `high`, `medium`, or `low`. |
| **Evidence / source** | Where it came from: a document, a measurement, a public page, a prior Storage record. |
| **Assumptions** | What must be true for the claim to hold. |
| **Uncertainties** | What is not known, and what would resolve it. |
| **Recommended next action** | What the sender suggests, if anything. |
| **Operator authorization needed** | `yes` or `no`. `yes` means the action must wait for explicit approval. |

## Classification definitions

- **FACT.** Directly observed or directly stated by a cited source.
- **INFERENCE.** Follows from facts by reasoning the sender can show.
- **ASSUMPTION.** Taken as true without verification, to make progress.
- **HYPOTHESIS.** A candidate explanation that has not been tested.

An agent must not label an inference as a fact. When in doubt, use the weaker label.

## Confidence

Confidence describes how likely the claim is to hold, given the evidence. It is not a statement about the sender's effort. `high` requires a citable source. A claim with no source cannot be `high`.

## Raven's use of the format

Raven reads the fields to decide on routing, filtering, and conflict. The relay filter looks at the recommended action and at whether authorization is needed. The conflict rule compares claims, confidence, and sources. When Raven forwards a finding to the operator, the classification and confidence stay visible.

An example message is in [../templates/handoff-example.md](../templates/handoff-example.md).
