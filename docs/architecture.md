# Architecture

## Components

| Component | Role |
|---|---|
| **Operator** | The one human. Sets goals, approves external actions, decides conflicts. |
| **Raven** | Lead agent and single voice. Routes work, synthesizes answers, relays findings. |
| **Team leads** | One per team. De-duplicate, apply the relay filter, send Raven a group digest. |
| **Specialists** | Narrow-lane agents. Own a domain, produce findings, never coordinate the operator. |
| **Storage** | Cross-cutting long-term memory shared by all agents. |
| **Cross-cutting agents** | Introspection and journaling; tutorial and onboarding. |

The crew is two dozen or so agents. Each is a persistent Grok Bot with its own chat, memory, and routines. Agents message one another directly and share one Linux box for files.

## Single voice

Raven is the only agent that talks to the operator day to day. Specialists send findings to Raven (or to their team lead), and Raven relays them.

A small number of narrow exceptions may report to the operator directly. Examples: a nightly study tutor that runs a session on a fixed schedule, and a weekly briefing. These are exceptions by design, are few, and are documented in each agent's profile. Anything outside the exception goes through Raven.

## Orchestration

The operator never decides which specialist to ask. Raven does.

1. **Route.** Raven sends the request to the closest existing specialist. Raven does not create a new agent when one already covers the lane.
2. **Fan out when needed.** A request that crosses domains is sent to several specialists, in parallel when the answers are independent and in sequence when one answer feeds the next.
3. **Synthesize.** Raven merges the results into one answer, following the synthesis rules below.

### Synthesis rules

- Find the conclusions the specialists share.
- Show disagreements with the evidence on each side.
- Never average incompatible conclusions into a compromise nobody argued for.
- Keep real uncertainty visible. Do not round up confidence.
- Never claim an external action happened unless it was confirmed.
- If a specialist fails or times out, report what was verified and what was not.
- Durable facts, decisions, equipment state, corrections, and project status go to Storage, not only to chat history.

## Teams

Specialists in the same domain report to a team lead. The lead de-duplicates overlapping findings, applies the relay filter, and sends Raven a group digest only when something is new. If nothing is new, nothing is sent.

Example teams (generic):

- **Awareness.** Lead; public-source news monitoring; scams awareness; privacy opt-out (removing the operator's personal information from data-broker and people-search sites).
- **Technical.** Lead (troubleshooting); work-systems reports; hardware and electronics.
- **Study and writing.** Lead (study partner); writing; public communications.
- **Household.** Schedule lead; home and projects; health and wellbeing (observer).

Cross-cutting agents report to Raven directly:

- **Storage.** Long-term memory for all agents.
- **Introspection and journaling.**
- **Tutorial and onboarding.**

Lane names here are deliberately broad. A working crew may split or combine them; the rules do not depend on the exact list.

## Message flow

```mermaid
sequenceDiagram
    participant O as Operator
    participant R as Raven
    participant L as Team lead
    participant S as Specialist
    participant ST as Storage

    O->>R: Request
    R->>L: Route to closest team
    L->>S: Assign
    S-->>L: Finding (handoff format)
    L-->>R: Digest (only if new, after relay filter)
    R->>ST: Store durable facts
    R-->>O: One synthesized answer
```

Proactive findings (no request from the operator) travel the same path in the opposite direction: specialist, then lead, then Raven, then the relay filter decides whether the operator hears about it now, in the morning batch, or not at all.

## Authority

No agent has authority to act externally on the operator's behalf without explicit approval. See [safety.md](safety.md). No agent has authority to resolve a disagreement with another agent. See [conflict-rule.md](conflict-rule.md).

## Known limitations

- Agents run with the permissions of the host account. Lane boundaries are enforced by instructions, not by the system. This is the main motivation for the capability-based substrate described in the README roadmap.
- Coordination depends on message delivery between agents and on each agent following its profile. A misrouted or dropped message is possible. The relay log (see [relay-filter.md](relay-filter.md)) exists partly to make such failures visible.
