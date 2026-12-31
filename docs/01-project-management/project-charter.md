# Project Charter — UADP

| Field | Value |
|---|---|
| Project | Universal Aerial Display Platform |
| Document ID | UADP-PM-001 |
| Version | 0.1.0-draft |
| Status | Proposed; client approval pending |
| Phase | Initiation / requirements discovery |
| Product owner | Client |
| Engineering role | Systems and Software Engineering |

## 1. Purpose

Develop a software-defined platform that transforms compatible, networked flying robots into a programmable 2D/3D aerial display. The operator supplies visual content; the platform derives a feasible spatial and temporal representation, allocates available drones and coordinates display execution.

## 2. Product vision

Support text, images, graphics, video, 2D/3D animation, procedural geometry and 3D models. The system must not be limited to a library of fixed formations. Drones are dynamically assigned display samples and are not permanently bound to individual visual points.

## 3. Objectives

- Establish a content-to-spatial-display pipeline.
- Abstract heterogeneous drone platforms behind capability-based adapters.
- Adapt visual fidelity to the current available fleet.
- Support dynamic fleet admission, withdrawal, charging rotation and replacement.
- Provide a simulation backend using the same system contracts as physical adapters.
- Design safety supervision as an independent, non-bypassable system function.
- Deliver traceable requirements, architecture, implementation and verification evidence.

## 4. Scope

### Candidate scope
Content ingestion; 2D and 3D rendering; geometry and animation sampling; colour mapping; fleet discovery; capability modelling; spatial allocation; trajectory coordination; simulation; telemetry; operator interface; safety supervision; hardware adapters.

### Explicitly deferred
Unsupervised physical flight, autonomous charging infrastructure design, guaranteed support for arbitrary consumer drones, multi-jurisdiction certification, and production-scale show operation. These require separate feasibility and readiness reviews.

## 5. Roles and authority

The client is Product Owner and approves product scope, requirements baselines, major trade-offs and physical-test authorization. The engineering role develops options, documents decisions, implements approved scope and reports risks. Additional contributors will receive explicit roles and least-privilege repository access later.

## 6. Success criteria (to be quantified)

A client-approved simulation demonstrates selected 2D/3D content, heterogeneous capability profiles, adaptive allocation and at least one fleet join/leave/replacement scenario while maintaining defined safety constraints. Numeric performance and fidelity thresholds remain TBD until elicitation.

## 7. Constraints and assumptions

No drone model, fleet size, display volume, viewing zone, latency, frame rate, colour hardware, operating jurisdiction or budget is assumed. Physical operations require applicable regulatory review and explicit authorization.

## 8. Approval

This charter is a draft. Client approval is required before it becomes a controlled baseline.
