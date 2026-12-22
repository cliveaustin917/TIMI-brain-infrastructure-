# TIMI Brain Infrastructure — Architecture Overview

**Status:** Preliminary design baseline · **Version:** 0.1

## 1. Purpose

This document defines the initial conceptual architecture for TIMI Brain Infrastructure. It is a design hypothesis to be validated against the existing TIMI Brain prototype, not a description of a completed system.

The infrastructure is intended to provide reusable capabilities for local intelligence, environmental learning, knowledge and memory, processing, events, communication, and interaction with physical and digital systems.

## 2. System boundary

TIMI Brain is the foundational infrastructure programme. Domain systems such as DPCRIS are developed within this foundation and use its capabilities.

The project does not seek to replace the internet, cloud computing, conventional servers, databases, or established networks. It should operate locally where practical and interoperate with existing systems through explicit interfaces.

```text
TIMI Brain Core Infrastructure
        |
        +-- Learning, Knowledge, Processing, Events
        |
        +-- Communication, Interaction, Security
        |
        +-- Domain Infrastructure
                |
                +-- DPCRIS (postal and courier regulation)
                +-- Future domain systems
```

This is a logical model, not a deployed topology.

## 3. Proposed components

### 3.1 TIMI Brain Core / Runtime
Coordinates the lifecycle and interaction of core services. Responsibilities may include service startup, configuration, health state, task coordination, and controlled access to shared capabilities.

### 3.2 Learning Engine
Receives permitted observations and information, transforms them into internal representations, evaluates patterns, and proposes knowledge updates. The exact learning algorithm and token/data representation must be established by inspecting the current implementation.

Learning must be bounded. A raw observation is not automatically a verified fact. The design must account for confidence, provenance, contradiction, expiry, and correction.

### 3.3 Knowledge and Memory Infrastructure
Provides durable local storage and retrieval for observations, derived representations, knowledge records, and system state. Initial research includes the existing ESP32 LittleFS implementation.

Requirements to investigate include schema/versioning, integrity checks, atomic updates, capacity limits, recovery after power loss, backup/export, and migration.

### 3.4 Processing and Execution Engine
Provides task execution, scheduling, resource accounting, and coordination. The design must be sized to measured hardware capability and should not assume that all nodes have the same processing capacity.

### 3.5 Event Engine
Accepts, validates, timestamps, classifies, and routes events. Events may originate from sensors, local services, operators, devices, or synchronised external systems.

Event processing should be idempotent where possible and preserve source and ordering metadata where required.

### 3.6 Communication Engine
Provides node identity, discovery, authenticated messaging, transport abstraction, and synchronisation. Bluetooth is part of the existing prototype context; network protocols and multi-node behaviour remain to be assessed.

### 3.7 Interaction Engine
Abstracts sensors, actuators, peripherals, and external system interfaces. Hardware-specific drivers should not leak into domain logic.

### 3.8 Application and Domain Infrastructure
Provides domain-specific models, policies, workflows, and user-facing access surfaces while reusing the foundational capabilities. DPCRIS is the first planned domain demonstration.

### 3.9 Security, Management, and Reliability
Covers identity, authentication, authorisation, secure configuration, audit records, monitoring, update strategy, fault handling, and recovery.

Security and safety requirements must be designed before enabling consequential actions.

## 4. Conceptual information flow

A candidate observation flow is:

1. A sensor or external source produces an observation.
2. The Interaction Engine receives it and attaches source and timing metadata.
3. The Event Engine validates and routes it.
4. The Learning Engine evaluates it and derives a representation.
5. A knowledge update is proposed with provenance and confidence metadata.
6. The Knowledge and Memory layer stores the update according to defined acceptance rules.
7. A domain or runtime service may retrieve relevant knowledge.
8. Any resulting decision is checked against policy and safety constraints.
9. An action is executed only when authorised; otherwise the system records or presents a recommendation.

Each step must be mapped to actual code and tested before being marked implemented or verified.

## 5. Node model

The architecture should scale conceptually from:

- **Single node:** one embedded device performs local sensing, processing, and storage.
- **Companion-assisted node:** a phone or nearby computer supplies additional interfaces or resources without becoming an unacknowledged mandatory cloud dependency.
- **Multiple nodes:** authenticated nodes exchange selected events or knowledge through explicit synchronisation rules.
- **Hybrid deployments:** local nodes interoperate with conventional servers, databases, or networks where required.

These are target deployment patterns, not claims of current capability.

## 6. Cross-cutting requirements

- Local-first operation for functions that can reasonably run locally.
- Explicit trust and provenance for observations and learned records.
- Controlled adaptation and rollback.
- Authentication and least-privilege access.
- Data integrity and recoverability.
- Resource and energy measurement.
- Versioned interfaces and data formats.
- Observability without unnecessary collection of sensitive information.
- Human approval for legally consequential or safety-critical decisions.

## 7. Open engineering questions

1. What is the current internal representation of observations and learned knowledge?
2. How are tokens or other representations generated, stored, and interpreted?
3. What is the actual memory and storage footprint of the current prototype?
4. How are conflicting or incorrect observations handled?
5. What guarantees does the current persistence layer provide?
6. What is the existing Bluetooth protocol and message format?
7. What is the minimum viable node identity and authentication model?
8. Which functions must work with no phone, internet, or external server?
9. What are the safe boundaries for actuator control and automated decisions?
10. Which interfaces should domain systems use to access core capabilities?

## 8. Validation rule

No component in this document should be described as implemented or verified until repository inspection and repeatable tests provide evidence. Update the architecture as evidence changes.
