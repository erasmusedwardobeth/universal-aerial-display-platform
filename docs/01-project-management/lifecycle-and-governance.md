# Lifecycle and Engineering Governance

**Document ID:** UADP-PM-002 | **Version:** 0.1.0-draft | **Status:** Proposed

## 1. Lifecycle

A tailored staged lifecycle is informed by ISO/IEC/IEEE 15288 (systems lifecycle), ISO/IEC/IEEE 12207 (software lifecycle), ISO/IEC/IEEE 29148 (requirements engineering) and ISO/IEC/IEEE 42010 (architecture description). These are process references, not a claim of certification or compliance.

| Stage | Main activities | Exit evidence |
|---|---|---|
| 0. Initiation | Charter, repo, roles, governance, initial risks | Charter and plan reviewed |
| 1. Discovery | Stakeholders, use cases, context, constraints | Stakeholder needs baseline |
| 2. Requirements | Functional, quality, interface, safety requirements | Reviewed SRS and traceability |
| 3. Concept exploration | Trade studies and feasibility | Approved trade decisions |
| 4. Architecture | Logical/physical architecture and interfaces | Architecture baseline |
| 5. Detailed design | Modules, data, APIs, algorithms and test design | Design review |
| 6. Implementation | Incremental coding, reviews and CI | Build and component tests |
| 7. Integration and verification | System tests, performance and safety evidence | Verification report |
| 8. Validation | Client scenarios and acceptance | Client acceptance record |
| 9. Physical readiness | Platform, safety case, legal/site/operational reviews | Separate readiness authorization |
| 10. Operations | Monitoring, incidents, updates and maintenance | Operational procedures |

## 2. Review gates

SRR: System Requirements Review. PDR: Preliminary Design Review. CDR: Critical Design Review. TRR: Test Readiness Review. SVR: System Verification Review. ORR: Operational Readiness Review. Client acceptance is recorded separately. Open safety-critical actions block progression to physical operations.

## 3. Change control

Requirements have stable IDs. Proposed changes state rationale, source, priority, affected interfaces/design/tests, risks and schedule impact. Client approves product-scope changes; engineering records technical disposition. Approved baselines are versioned.

## 4. Git workflow

- `main`: release baseline; no direct development commits.
- `dev`: integration branch.
- `feature/<id>-<slug>`, `fix/<id>-<slug>`, `docs/<id>-<slug>`, `test/<id>-<slug>`: task branches.
- Use focused commits and pull requests. No force-push to protected branches.
- Update documentation and traceability with affected changes.

## 5. Definition of Ready / Done

Ready: objective, scope, acceptance criteria, dependencies, affected requirements/interfaces and safety implications are understood. Done: implementation/documentation complete, review passed, tests and evidence recorded, traceability updated and risks assessed.
