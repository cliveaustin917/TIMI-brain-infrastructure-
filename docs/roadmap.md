# TIMI Brain Infrastructure — Engineering Roadmap

**Status:** Preliminary roadmap; sequencing subject to Phase 0 findings.

## Phase 0 — Technical baseline and audit

**Goal:** Understand what exists and establish repeatable evidence.

- Inspect repository and build system.
- Audit current firmware and runtime.
- Trace LearningEngine data flow.
- Inspect LittleFS knowledge storage.
- Inventory sensors and Bluetooth communication.
- Measure resource use and test current behaviour.
- Record risks, gaps, and reusable components.

**Exit:** Evidence-backed baseline and prioritised backlog.

## Phase 1 — Core node foundations

**Goal:** Define a minimal, reliable local node.

Candidate work:
- Runtime lifecycle and configuration.
- Component boundaries and service interfaces.
- Device abstraction.
- Structured diagnostics and error handling.
- Versioned local data representation.

**Exit:** A cleanly buildable node with documented startup, service, and failure behaviour.

## Phase 2 — Knowledge and learning foundations

**Goal:** Make observation, representation, learning, and memory measurable.

Candidate work:
- Observation envelope and provenance.
- Representation/token format, based on evidence from the existing implementation.
- Learning update lifecycle.
- Confidence, contradiction, and correction handling.
- Persistent storage, integrity, and recovery.
- Repeatable learning and retrieval tests.

**Exit:** A documented local learning-and-memory workflow with measurable limits and failure cases.

## Phase 3 — Event and interaction infrastructure

**Goal:** Standardise interaction with sensors, devices, and events.

Candidate work:
- Event schema and validation.
- Sensor and actuator interfaces.
- Sampling, calibration, and invalid-input handling.
- Event routing and idempotency.
- Safe action policies and human approval boundaries.

**Exit:** A repeatable sensor-to-event-to-knowledge workflow with bounded outputs.

## Phase 4 — Communication and synchronisation

**Goal:** Connect nodes without making connectivity a prerequisite for local operation.

Candidate work:
- Node identity.
- Authenticated communication.
- Transport abstraction.
- Message framing and versioning.
- Reconnection and retry.
- Synchronisation, duplicate handling, and conflict resolution.

**Exit:** A tested node-to-node exchange under defined failure and security conditions.

## Phase 5 — Domain infrastructure demonstration

**Goal:** Implement a constrained DPCRIS workflow using the foundational capabilities.

Candidate workflow:
- Capture a parcel custody event.
- Validate the event and its source.
- Persist it locally.
- Synchronise when connectivity is available.
- Update the parcel's custody history.
- Flag a rule-based inconsistency for authorised human review.
- Preserve an auditable record of the review and outcome.

This workflow is illustrative. Domain rules and event requirements must be validated with authoritative sources and stakeholders.

**Exit:** A demonstrable end-to-end workflow with offline behaviour, auditability, access controls, and documented limitations.

## Phase 6 — Reliability, portability, and expansion

**Goal:** Establish readiness beyond a single experimental board.

Candidate work:
- Hardware portability.
- Long-duration and fault-injection testing.
- Power-loss and storage-recovery testing.
- Security review.
- Update and rollback strategy.
- Performance and energy benchmarks.
- Deployment and maintenance documentation.

**Exit:** Evidence-backed deployment profile and a clearly stated support matrix.

## Roadmap governance

- Do not start a later phase merely because a calendar date has arrived.
- Define measurable exit criteria before each milestone.
- Keep proposed, implemented, verified, incomplete, and blocked work distinct.
- Update this roadmap when Phase 0 evidence changes priorities.
