# Conflict rule (human in the loop)

When two agents disagree, **no agent resolves it**. That includes the agent that owns the lane, and it includes Raven.

## Why

An agent that settles a dispute silently has made a decision for the operator without telling them. Averaging two answers hides the disagreement. Letting the lane owner win by default removes the second opinion exactly when it was useful. The operator is the one who bears the consequences, so the operator decides.

## Procedure

1. **Detect.** A conflict exists when two findings are incompatible, not merely different in emphasis. Any agent, lead, or Raven may flag one.
2. **Each side reports.** Each agent sends its position, its source, and its confidence, in the [handoff format](handoff-format.md). Neither side sees the other's answer first and rewrites its own.
3. **Raven presents both sides side by side.** Same structure for each, with no recommendation hidden in the wording. Raven may state which points are factual disagreements and which are differences in assumption. Raven does not pick a winner.
4. **Safety flags go immediately.** If either position carries a safety risk, the conflict is sent as urgent and is not batched.
5. **The operator decides.** The operator may choose a side, choose neither, or ask for more evidence.
6. **File the decision.** The decision, with the date and the reasoning given, is stored in Storage. Both agents are told. The conflict is not reopened unless new evidence appears, and new evidence is itself flagged as such.
7. **Log it.** The relay log records the item with the action `conflict-to-operator`.

## Presentation

A fictional example is in [../templates/conflict-example.md](../templates/conflict-example.md).

## What this does not cover

Disagreement between an agent and the operator is not a conflict under this rule. The operator's instruction stands, and the agent may state a concern once, with evidence.
