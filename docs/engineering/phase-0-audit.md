# Phase 0 — Technical Baseline and Repository Audit

**Status:** Planned

## 1. Objective

Inspect the existing TIMI Brain source code, firmware, hardware, and available test evidence before designing or implementing additional infrastructure components.

The audit must identify reusable work, technical limitations, missing capabilities, and the smallest reliable next engineering step.

## 2. Audit scope

### A. Repository and build system
- Record repository structure, branches, commit baseline, and project entry points.
- Identify language, framework, toolchain, dependency versions, and build instructions.
- Determine whether the project builds from a clean checkout.
- Record build warnings and errors without silently changing dependencies.

### B. Firmware and runtime
- Identify startup sequence, main loop/task model, configuration, and service boundaries.
- Document how errors, restarts, and resource exhaustion are handled.
- Identify hardware-specific code and opportunities for abstraction.

### C. Learning Engine
- Trace the complete path from input observation to learned or stored result.
- Identify algorithms, data structures, thresholds, and update rules.
- Determine whether the implementation learns persistent patterns or only reacts to current inputs.
- Test repeated, noisy, contradictory, and out-of-range observations.
- Record false-positive and false-learning risks.

### D. Knowledge and Memory
- Inspect LittleFS layout, record formats, indexes, and retrieval functions.
- Measure storage use and record-size limits.
- Test restart persistence, interrupted writes, malformed records, and capacity exhaustion where safe.
- Determine whether data has versioning, integrity checks, and recovery behaviour.

### E. Sensors and interaction
- Inventory connected sensors and peripherals.
- Record pin assignments, sampling rates, calibration assumptions, and units.
- Trace sensor readings into the software representation.
- Check invalid, missing, noisy, and disconnected sensor behaviour.

### F. Communication
- Inspect Bluetooth identity, pairing, message framing, and phone companion behaviour.
- Record reconnect behaviour, timeouts, message validation, and security assumptions.
- Distinguish a successful connection demonstration from a verified communication protocol.

### G. Resource profile
- Record board model and revision.
- Measure or obtain build-time RAM/flash estimates and runtime heap/stack where available.
- Measure storage consumption, processing latency, and power behaviour where practical.
- Identify the limits that constrain local autonomy.

### H. Tests and evidence
- Inventory unit tests, integration tests, hardware tests, logs, and demonstrations.
- Re-run tests from documented steps.
- Capture firmware version, board, configuration, test input, expected result, actual result, and evidence.

## 3. Required outputs

1. Repository and build inventory.
2. Component map with source-file references.
3. Learning Engine data-flow description.
4. Knowledge storage format and persistence assessment.
5. Hardware and sensor inventory.
6. Communication protocol assessment.
7. Resource measurement report.
8. Test and evidence register.
9. Risks, blockers, and unresolved questions.
10. Prioritised engineering backlog.

## 4. Evidence format

| Field | Description |
|---|---|
| Finding ID | Stable identifier, e.g. AUD-001 |
| Component | Relevant subsystem |
| Evidence | File path, code location, test output, or hardware observation |
| Status | Proposed, Implemented, Verified, Incomplete, or Blocked |
| Test method | How the finding was checked |
| Result | Observed outcome |
| Limitation | What the evidence does not prove |
| Next action | Required follow-up |

## 5. Audit sequence

1. Freeze and record the starting commit.
2. Inspect the repository without modifying source code.
3. Establish a clean build.
4. Trace core data flows.
5. Run existing tests.
6. Design focused tests for unverified claims.
7. Perform safe hardware checks.
8. Document findings and propose changes.
9. Only then begin implementation changes.

## 6. Exit criteria

Phase 0 is complete when:
- The project can be built from documented instructions, or build blockers are precisely recorded.
- Existing components and their responsibilities are mapped.
- The current learning and persistence behaviour is understood at source level.
- Hardware and communication capabilities have evidence-backed status.
- Major resource constraints and risks are recorded.
- The next implementation milestone is small, measurable, and testable.

## 7. Important constraint

The audit is not permission to rewrite the prototype prematurely. Preserve the current working behaviour, record a baseline, and make changes only after the evidence and risks are understood.
