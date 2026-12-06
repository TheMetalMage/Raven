# Raven

A personal multi-agent assistant crew built on [Grok Bot](https://x.ai): two dozen or so specialist agents behind one voice, with a human who settles every disagreement.

This repository documents the **design**. It contains no source code. The crew runs daily on Grok Bot today. A local, offline version, "Desktop Raven," is planned.

## What it is

Each agent in the crew is a persistent Grok Bot with its own chat, memory, routines, and a narrow lane of expertise. Agents can message each other, and they share one Linux box. One agent, **Raven**, is the lead. Raven is the only agent that talks to the human (the *operator*) day to day. Specialists send findings to Raven, and Raven relays what matters.

## Why it is built this way

Most agent setups fall into one of two shapes: one bot doing everything adequately, or a swarm with nobody in charge. Both put work on the human, either to re-explain context or to referee between agents. This design borrows three habits from operations work:

1. **Single voice.** One point of contact, so the operator never has to coordinate bots or remember which one owns what.
2. **Chain of command with a filter.** Specialists report to team leads. Leads de-duplicate and filter. Only what is new and relevant moves up.
3. **Human in the loop for disagreements.** When two agents disagree, neither wins by default. The operator decides, and the decision is written down so the same argument does not recur.

The design trusts the human more than it trusts the model.

## Architecture overview

```mermaid
flowchart TD
    OP([Operator])
    RV[Raven<br/>lead, single voice]
    OP <--> RV

    subgraph AWR[Awareness team]
        AL[Team lead]
        A1[Public-source news monitoring]
        A2[Scams awareness]
        A3[Privacy opt-out]
        AL --- A1 & A2 & A3
    end

    subgraph TEC[Technical team]
        TL[Team lead - troubleshooting]
        T1[Work-systems reports]
        T2[Hardware and electronics]
        TL --- T1 & T2
    end

    subgraph STU[Study and writing team]
        OL[Team lead - study partner]
        O1[Writing]
        O2[Public communications]
        OL --- O1 & O2
    end

    subgraph HOU[Household team]
        HL[Schedule lead]
        H1[Home and projects]
        H2[Health and wellbeing - observer]
        HL --- H1 & H2
    end

    RV <--> AL
    RV <--> TL
    RV <--> OL
    RV <--> HL

    X1[Introspection and journaling]
    X2[Tutorial and onboarding]
    RV <--> X1
    RV <--> X2

    ST[(Storage<br/>long-term memory for all bots)]
    AWR -.-> ST
    TEC -.-> ST
    STU -.-> ST
    HOU -.-> ST
    RV -.-> ST
    X1 -.-> ST
```

Dotted lines show that every agent can send durable information to Storage and read from it. Details are in [docs/architecture.md](docs/architecture.md).

## Key rules

- **Orchestration.** Raven routes each request to the closest existing specialist. Multi-domain requests consult several specialists in parallel or in sequence, and Raven synthesizes one answer.
- **Relay filter.** Every finding is sorted into *relay immediately*, *batch into the daily message*, or *file silently in Storage*. See [docs/relay-filter.md](docs/relay-filter.md).
- **Conflict rule.** Agents that disagree send position, source, and confidence. Raven shows both sides to the operator. Nobody resolves it for them. See [docs/conflict-rule.md](docs/conflict-rule.md).
- **Handoff format.** Every claim carries a classification (fact, inference, assumption, hypothesis), a confidence level, and a source. See [docs/handoff-format.md](docs/handoff-format.md).
- **Storage and notes.** Durable facts go to a shared Storage agent, not chat history. Each agent keeps one short notes file. See [docs/storage-and-notes.md](docs/storage-and-notes.md).
- **Safety.** Nothing is posted or sent on the operator's behalf without explicit approval. Drafts are the default. See [docs/safety.md](docs/safety.md).

## Templates

[templates/](templates/) contains generic, fictional starting points: a specialist profile, a team-lead profile, a handoff message, a relay-log CSV, and a conflict presentation.

## Status

- The crew **runs daily on Grok Bot**. It is a working system, used by one operator.
- This repository **documents the design**. It is not source code, and it is not a framework you can install.
- No performance, accuracy, or usage figures are published here because none have been measured in a way worth reporting.
- Everything in this repository has been generalized. Agent lanes are described by function. Example data is fictional.

## Roadmap: Desktop Raven

The goal is the same crew running locally and offline:

1. **Local model.** Run the specialists on a local model, with the cloud model optional.
2. **Local reference library.** Give each specialist an offline library for its lane so it can answer from known sources without a network.
3. **Port the protocols first.** The relay filter, handoff format, conflict rule, and Storage discipline are plain-text protocols. They should transfer without redesign.
4. **Capability-secured substrate.** The strongest weakness of today's agents is ambient authority: an agent can usually reach whatever its host account can reach. The sibling design [TheMetalMage/CryptoCPU](https://github.com/TheMetalMage/CryptoCPU) describes a persistent, capability-secured operating environment where an agent holds only the keys it is handed. In that model, a specialist's lane is enforced by the system rather than by its prompt: a mailbox key, a folder key, and nothing else.

This roadmap is intent, not a delivery schedule.

## License

MIT. See [LICENSE](LICENSE).
