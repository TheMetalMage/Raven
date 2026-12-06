# Conflict presentation example

> **Fictional example.** The topic and numbers are invented to show the format.

**Raven to operator: two agents disagree. Your call.**

Topic: how often to service a generic piece of equipment.

| | Agent A (Hardware and electronics) | Agent B (Home and projects) |
|---|---|---|
| **Position** | Service every 6 months | Service every 12 months |
| **Classification** | INFERENCE | FACT (quoted from a document) |
| **Confidence** | medium | medium |
| **Source** | General practice for heavy use | Manufacturer's maintenance sheet for the standard duty cycle |
| **Assumes** | Heavy use | Standard use |
| **Uncertain about** | Whether the operator's use counts as heavy | Whether the sheet covers the operator's conditions |

**Where they actually differ:** the disagreement is mostly about the duty cycle, which only you know. The two agents do not dispute the facts of the maintenance sheet.

**Safety flag:** none. If the longer interval were unsafe, this would have been sent as urgent.

**Options:**
1. Go with 6 months.
2. Go with 12 months.
3. Neither. Ask for more evidence, for example a manufacturer contact.

Raven has not picked one. Once you decide, the decision and your reasoning are filed in Storage and both agents are told. The conflict stays closed unless new evidence appears.

Relay log entry: `conflict-to-operator`.
