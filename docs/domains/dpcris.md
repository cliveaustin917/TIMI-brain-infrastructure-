# DPCRIS — Postal and Courier Regulatory Infrastructure

**Domain:** Malawi postal and courier services  
**Relationship:** Domain infrastructure developed within the TIMI Brain programme  
**Status:** Planned domain profile; implementation details require audit and validation

## 1. Purpose

DPCRIS is intended to support the regulation and operational accountability of postal and courier services in Malawi. It is the first planned domain demonstration of TIMI Brain Infrastructure.

DPCRIS is not a building-regulation system.

## 2. Relationship to TIMI Brain

DPCRIS is a specialised domain infrastructure system engineered within the TIMI Brain architecture. Its domain knowledge, events, rules, workflows, and user-facing access surfaces should use the foundation's capabilities.

The intelligence and knowledge functions should not be treated as a separate AI API or an unrelated application connected to TIMI Brain. Mobile and web interfaces are access surfaces for authorised users; they do not become the owner of the underlying domain intelligence.

## 3. Domain capabilities in scope

The planned scope includes:
- Postal and courier operator registration and licensing.
- Operator categories and licence conditions.
- Parcel identity and lifecycle records.
- Custody transfers and delivery events.
- Facilities and operational locations.
- Complaints submitted by customers and operators.
- Investigations and evidence management.
- Regulatory obligations, findings, and compliance monitoring.
- Compensation-related workflows where applicable rules require them.
- Parcel accountability and regulatory reporting.
- Interfaces for regulator and operator monitoring.

The system must not monitor the contents of private communications.

## 4. Users and organisation model

The foundational prototype decisions are:
- Organisation structure: regulator_operator.
- Initial application users: regulator and operator users.
- Complaint submission: both regulator-side and operator-side workflows must be supported.
- Offline operation: capture_sync, meaning authorised users can capture records offline and synchronise them later.

Access control must separate regulator permissions from operator permissions and enforce organisation boundaries.

## 5. Regulatory authority and human oversight

MACRA officers retain formal statutory regulatory and enforcement authority. DPCRIS may support information gathering, evidence organisation, analysis, alerts, recommendations, and workflow management. It must not independently claim or exercise statutory authority.

Consequential regulatory decisions must be attributable to authorised human officers, with appropriate reasons, evidence, timestamps, and audit history.

## 6. Event- and knowledge-driven model

A candidate model combines event processing with a structured regulatory knowledge model.

Examples of domain events include:
- Operator licence issued, renewed, suspended, or expired.
- Parcel accepted by an operator.
- Parcel custody transferred.
- Delivery attempted or completed.
- Complaint submitted or updated.
- Investigation opened or closed.
- Evidence attached or reviewed.
- Compliance obligation assessed.

Events should update relevant domain records through validated, auditable processes. The system may identify inconsistencies or possible non-compliance for human review, but must not treat every anomaly as proof of wrongdoing.

## 7. Offline capture and synchronisation

Offline workflows require:
- Stable local record identifiers.
- Event timestamps and source/device identity.
- Safe local persistence.
- Retryable synchronisation.
- Duplicate detection and idempotent processing.
- Conflict handling and visible reconciliation.
- Audit trails for changes made before and after synchronisation.
- Protection against unauthorised alteration.

The precise conflict policy and data ownership rules remain to be specified.

## 8. Prototype backend

Supabase has been selected for the current DPCRIS prototype backend. This is a prototype implementation choice. It does not establish that production TIMI Brain Infrastructure must depend on Supabase or that the final system must be cloud-dependent.

The architecture should keep domain logic, local operation, and backend integration boundaries explicit so that the prototype can be evaluated without prematurely locking the long-term infrastructure to one provider.

## 9. Open questions

- Which postal and courier regulatory instruments and rules must be represented?
- What are the authoritative operator, licence, parcel, and event identifiers?
- Which events are mandatory for each operator category?
- What evidence and retention requirements apply?
- How should customer identity and personal data be protected?
- What offline data may each role access and modify?
- How are disputes, duplicate events, and conflicting custody records resolved?
- Which actions require officer approval?
- What reporting outputs are required by regulators?
- How will the system be tested with operators and regulatory stakeholders?

These questions require authoritative domain research and stakeholder validation before implementation is treated as legally or operationally complete.
