# Concept of Operations (CONOPS)

**Document ID:** UADP-OPS-001 | **Version:** 0.1.0-draft | **Status:** Proposed

## 1. Operational concept

An operator selects content and a target display intent. UADP analyses the content, creates a spatial-temporal display representation, evaluates the available fleet and its capabilities, proposes achievable fidelity, previews the result, and—only when authorized—coordinates execution under safety supervision.

## 2. Core abstraction

- **Display space:** the configured physical volume or planar display surface.
- **Display samples:** time-varying spatial points with appearance and timing attributes.
- **Drone units:** mobile execution resources, not permanent visual pixels.
- **Fleet registry:** identity, state, capabilities, health and availability.
- **Allocator:** maps current units to display samples.
- **Execution backend:** simulation or approved physical adapter.
- **Safety supervisor:** independent authority to permit, inhibit or terminate commands.

The content identity should remain stable when fleet size changes. The representation may reduce or redistribute detail to match current capability.

## 3. Nominal operational sequence

1. Operator imports content and chooses display intent.
2. System validates format and generates a preview representation.
3. Fleet discovery registers compatible units and obtains capability/health data.
4. Feasibility analysis reports achievable detail and constraints.
5. Operator reviews preview and authorizes the simulation or approved operation.
6. Allocator assigns units; motion planning produces time-valid plans.
7. Safety supervisor validates commands before execution.
8. Telemetry updates fleet state and display progress.
9. Fleet manager handles planned withdrawal, charging rotation and replacement.
10. System records results and reports faults/deviations.

## 4. Dynamic fleet scenarios

**Join:** new unit is discovered, authenticated, localized, capability-checked and health-checked. It is not assigned until it is safe to admit. Allocation changes at a controlled transition boundary.

**Planned withdrawal:** allocator redistributes or reduces detail; the departing unit exits through an approved safe transition.

**Low energy:** unit is marked unavailable for continued display according to an approved reserve policy; replacement is admitted only after validation.

**Unexpected loss:** safety logic evaluates the affected region and system state; the system may degrade, pause or terminate. Seamless continuation is not guaranteed when safety cannot be maintained.

## 5. Modes

Preparation; discovery; preview; simulation; ready; executing; degraded; paused; terminating; safe/ended; faulted. Exact state transitions and authority are design outputs.

## 6. Operational assumptions and constraints

A drone is compatible only if it exposes a documented, authorized external-control and telemetry interface adequate for the required functions. UADP cannot make arbitrary consumer drones compatible by assumption. Position estimation, command latency, dynamic limits, illumination and safety capabilities vary by platform.

## 7. Out of scope pending decisions

Autonomous charging station control, live audience tracking, multi-viewpoint optimization, weather-aware show scheduling and commercial show-production tooling are not committed until client prioritization and feasibility review.
