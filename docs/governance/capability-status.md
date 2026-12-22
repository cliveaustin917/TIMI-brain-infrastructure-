# Capability Status and Evidence Governance

## 1. Purpose

This policy prevents design intentions, source-code presence, and demonstrated behaviour from being confused.

Every meaningful capability described in project documentation, diagrams, demonstrations, and release notes must have an explicit status and supporting evidence.

## 2. Status definitions

| Status | Definition | Minimum evidence |
|---|---|---|
| **Proposed** | A design intention or requirement that has not been implemented. | Written requirement or design decision. |
| **Implemented** | Code or hardware for the capability exists. Its behaviour is not yet sufficiently verified. | Source reference, build result, or hardware inventory. |
| **Verified** | The capability passed a documented, repeatable test under stated conditions. | Test procedure, environment, expected and actual results, and recorded evidence. |
| **Incomplete** | Some required behaviour exists, but important parts are missing or failing. | Identified implementation and specific gaps. |
| **Blocked** | Work cannot proceed because of a dependency, unresolved decision, or external constraint. | Clear blocker and condition for removal. |

A capability can move between statuses as new evidence is collected. A passing test applies only to the tested configuration and conditions.

## 3. Verification record

For each verified capability, record:
- Capability ID and name.
- Source files, hardware, and firmware version.
- Board and peripheral configuration.
- Build/toolchain versions where relevant.
- Test setup and procedure.
- Inputs and expected behaviour.
- Actual result and logs or measurements.
- Failure cases and limitations.
- Date of test.
- Follow-up required.

## 4. Rules

1. A class or function existing in source code does not prove that the capability works.
2. A successful compile does not prove runtime correctness.
3. A single successful demonstration does not prove reliability.
4. A connection to a phone does not prove secure or robust multi-node communication.
5. A stored record does not prove that learning, understanding, or reliable retrieval occurred.
6. A simulation must be labelled as a simulation.
7. A test on one board or configuration must not be generalised to all hardware.
8. Automated decisions must be evaluated for false positives, false negatives, and unsafe outcomes.
9. Failures and limitations must remain visible in the record.
10. Any change that affects a verified behaviour should trigger relevant regression tests.

## 5. Suggested evidence identifiers

- AUD-### — repository and technical audit findings.
- REQ-### — requirements.
- TEST-### — test cases.
- VER-### — verification records.
- RISK-### — risks.
- DEC-### — architecture and engineering decisions.

## 6. Initial status

At repository bootstrap, the infrastructure architecture is a preliminary design baseline. No new infrastructure component should be treated as implemented or verified solely because it is documented here.

The existing TIMI Brain prototype must be inspected before its capabilities are assigned statuses.
