# Relay filter

The relay filter decides what reaches the operator, and when. It exists so the operator's attention is spent on decisions, not on status noise.

Team leads apply the filter before sending to Raven. Raven applies it again before sending to the operator.

## Three outcomes

### Relay immediately

- Safety or security issues.
- Deadlines within 48 hours.
- Equipment faults that could cause damage or downtime.
- Anything that needs the operator's decision.

### Batch into one short daily morning message

- Progress and status.
- Finished work ready for review.
- Minor flags.

### File in Storage silently

- Routine logs and records.
- Background research.
- Anything already handled.

When unsure between two outcomes, choose the more urgent one and note why in the relay log.

## Daily batch mechanics

1. When an item is classed as *batch*, it is appended to a queue file on the shared box.
2. A morning routine reads the queue, plus any standing daily items the operator has asked to see each morning, and composes one message.
3. The routine sends that message, clears the queue, and logs the delivery to Storage.

The result is one predictable morning message instead of many small interruptions. Items that qualify for immediate relay never enter the queue.

## Relay log

Every item handed to Raven is logged as one row in a CSV file.

| Column | Meaning |
|---|---|
| `date` | ISO date of the handoff. |
| `source_bot` | Which agent sent it. |
| `summary` | One line. |
| `action` | One of the values below. |
| `reason` | Why that action was chosen. |

Allowed `action` values:

- `relayed-immediately`
- `batched`
- `filed-storage`
- `dropped`
- `handled`
- `conflict-to-operator`

A weekly crew performance report is built from this log: volume per source, how much was filtered, how many conflicts reached the operator, and how many items were dropped and why. The report describes what happened. It does not score agents with invented metrics.

An example file is in [../templates/relay-log.csv](../templates/relay-log.csv). Its rows are fictional.
