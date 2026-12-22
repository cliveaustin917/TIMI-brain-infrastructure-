# TIMI Brain Infrastructure

**A general-purpose intelligent infrastructure powered by TIMI Brain.**

TIMI Brain Infrastructure is a research and engineering programme to develop a modular foundation for local intelligence, environmental learning, knowledge and memory, processing, communication, device interaction, and domain-specific systems.

The project is intended to operate across different devices, organisations, and physical environments. It is not intended to replace the internet, cloud platforms, databases, or existing infrastructure. It will be designed to operate independently where practical and interoperate with established systems where useful.

> **Project status:** Early research and prototype stage. The architecture in this repository is a working design baseline, not a claim that all described capabilities have been implemented or verified.

## Vision

Develop a general-purpose infrastructure that can:

- Observe and receive information from its environment.
- Represent, retain, retrieve, and evaluate acquired knowledge.
- Process events and perform bounded reasoning or decision workflows.
- Interact with sensors, actuators, devices, people, and external systems.
- Communicate and synchronise across connected nodes when required.
- Support specialised domain infrastructure without coupling the core to one industry.
- Continue essential local functions during network interruptions.

## Foundational architecture

The current conceptual architecture is organised around these engineering domains:

1. **TIMI Brain Core / Runtime** — lifecycle, coordination, and execution of core services.
2. **Learning Engine** — controlled acquisition and evaluation of information from observations and other permitted inputs.
3. **Knowledge and Memory Infrastructure** — local representation, storage, retrieval, integrity, and recovery.
4. **Processing and Execution Engine** — task execution, scheduling, and resource management.
5. **Event Engine** — intake, validation, routing, and processing of events.
6. **Communication Engine** — node discovery, authenticated messaging, and synchronisation.
7. **Interaction Engine** — hardware abstraction and interfaces for sensors, actuators, and external systems.
8. **Application and Domain Infrastructure** — reusable capabilities for specialised domains.
9. **Security, Management, and Reliability** — identity, access control, audit, monitoring, configuration, updates, and recovery.

These are proposed architectural boundaries. They will be refined against the existing TIMI Brain firmware and measurable prototype results.

## First engineering objective

Establish a trustworthy technical baseline before expanding the implementation.

The first audit will inspect the existing TIMI Brain source code and prototype, including:

- ESP32 firmware structure and dependencies.
- LearningEngine behaviour and data flow.
- LittleFS knowledge storage and retrieval.
- Sensor input and observation representation.
- Bluetooth communication and phone companion connectivity.
- Data/token representation, if present in the code.
- Memory, storage, and processing constraints.
- Existing tests and repeatable hardware demonstrations.

No implementation detail will be marked as working merely because a class, function, or document exists.

## Capability status

Every capability must be classified as one of:

| Status | Meaning |
|---|---|
| **Proposed** | Design intention; no implementation evidence yet. |
| **Implemented** | Present in source or hardware, but not yet adequately verified. |
| **Verified** | Passed a documented, repeatable test with evidence. |
| **Incomplete** | Partially implemented or missing required behaviour. |
| **Blocked** | Cannot proceed until a dependency, decision, or issue is resolved. |

See [Capability Status](docs/governance/capability-status.md).

## Domain demonstration: DPCRIS

DPCRIS is the planned **Malawi postal and courier regulatory infrastructure** domain built within the TIMI Brain programme. It is intended to support regulatory and operator workflows involving licensing, parcels, custody and delivery events, facilities, complaints, investigations, evidence, obligations, compliance, and reporting.

DPCRIS must support both regulator and operator users, complaint submission by both, and offline capture with later synchronisation. MACRA officers retain formal statutory regulatory and enforcement authority; software may support analysis and workflow but does not independently exercise that authority.

The prototype has previously selected Supabase as a backend component. That is a prototype decision, not a commitment that the final infrastructure must depend on Supabase.

See [DPCRIS Domain Profile](docs/domains/dpcris.md).

## Repository structure

```text
.
├── README.md
└── docs/
    ├── architecture/
    │   └── overview.md
    ├── domains/
    │   └── dpcris.md
    ├── engineering/
    │   └── phase-0-audit.md
    ├── governance/
    │   └── capability-status.md
    └── roadmap.md
```

## Engineering principles

- **Evidence before claims:** distinguish design intent, implementation, and verified behaviour.
- **Local autonomy:** core capabilities should not require permanent internet access unless a specific function requires it.
- **Controlled learning:** acquired information must be evaluated; untrusted observations must not automatically become authoritative knowledge or trigger unsafe actions.
- **Safety boundaries:** decisions and physical actions require explicit constraints, validation, and appropriate human oversight.
- **Modularity:** domain systems should reuse core capabilities without turning the core into a single-purpose product.
- **Interoperability:** use established protocols and services where they provide value.
- **Resilience:** plan for power loss, network failure, storage corruption, restart, and recovery.
- **Resource awareness:** design against measured hardware limits rather than assumptions.
- **Traceability:** important observations, changes, decisions, and tests should be reproducible and auditable.

## Current stage

**Phase 0 — Technical Baseline and Repository Audit**

The immediate task is to inspect the existing TIMI Brain implementation and record:

1. What source code and hardware currently exist.
2. What each component actually does.
3. What can be built and tested.
4. What has been demonstrated on physical hardware.
5. What remains incomplete, proposed, or blocked.

The infrastructure implementation roadmap will be updated after this audit.

## Project ownership

TIMI Brain Infrastructure is a TIMI Industries engineering programme. Architecture and implementation decisions should be documented in this repository as the project develops.
