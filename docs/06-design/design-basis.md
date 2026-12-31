# Design Basis — Initial

**Document ID:** UADP-DES-001 | **Version:** 0.1.0-draft | **Status:** Conceptual

## 1. Foundational design model

UADP is a distributed spatial display system. A display is represented independently from the drones that realize it. The canonical display model contains time-indexed samples with position, appearance, timing and coordinate-frame metadata. Fleet units expose capabilities, state and health through normalized profiles. An allocator maps samples to units for a bounded planning horizon.

## 2. Heterogeneous capability profile (candidate fields)

Identity; adapter/platform type; supported command modes; localization source/quality; coordinate frame; maximum speed/acceleration/jerk where available; position/velocity control support; illumination channels and colour gamut; telemetry rate; command latency; battery/energy state; health; operational limits; software/firmware and adapter versions.

Every field needs source, timestamp, validity and uncertainty semantics. Missing capability must not be treated as unlimited capability.

## 3. Display sample (candidate fields)

Sample ID; time or frame index; position; coordinate frame; appearance; importance/priority; allowed timing tolerance; source-content reference; confidence/quality metadata. Schema is not approved.

## 4. Allocation principles

- Reassignable mapping; no permanent drone-to-pixel identity.
- Respect per-unit capability and availability.
- Prefer continuity where safe, but safety overrides visual continuity.
- Recompute achievable detail when fleet composition changes.
- If constraints cannot be met, degrade, pause or terminate explicitly rather than silently violating limits.

## 5. Motion planning boundary

The display allocator requests feasible target samples. A motion planner generates time-parameterized trajectories. An independent safety supervisor validates trajectories and current state before commands reach adapters. Exact algorithms and dynamics models are TBD.

## 6. Design constraints

No specific middleware, simulator, flight stack, language or UI framework is selected by this document.
