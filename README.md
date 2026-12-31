# Universal Aerial Display Platform (UADP)

**A programmable 2D/3D aerial display platform using coordinated, compatible flying robots as mobile display elements.**

> Project status: Initiation and requirements discovery. Documents in this baseline are drafts pending client review and approval.

## Product vision

UADP accepts visual content—text, images, graphics, video, 2D/3D animation, procedural geometry and 3D models—and translates it into time-varying spatial display instructions. A hardware-agnostic execution platform allocates available compatible drones to those instructions and coordinates motion, illumination and fleet changes.

The display is not limited to predefined formations. It is a general-purpose content-to-aerial-display pipeline.

## Core principles

1. **Content-first:** the operator specifies what to display; UADP computes how to render it with the available fleet.
2. **Hardware-agnostic through adapters:** no assumption that all drones share a manufacturer, flight controller, dynamics, sensors or command interface.
3. **Simulation and physical execution share contracts:** simulation is a first-class development and verification environment.
4. **Dynamic fleet membership:** compatible units may join, leave, recharge and be replaced during a display, subject to safe transition constraints.
5. **Adaptive fidelity:** visual detail adapts to available units, capabilities, geometry, viewing conditions and safety limits.
6. **Safety is a system property:** independent supervision, geofencing, separation, lost-link handling, battery policy and emergency behavior are mandatory design concerns.
7. **Evidence-led engineering:** requirements are traceable to design, implementation, verification and validation evidence.

## Governance

- Client / Product Owner: user.
- Systems and Software Engineering: ChatGPT-assisted engineering role.
- Additional contributors: to be assigned later.
- Requirements and architecture remain proposed until reviewed and approved by the client.
- No real-drone operation is authorized by this repository or by successful simulation alone.

## Repository structure

- `docs/` — project, requirements, architecture, design, safety and V&V documents.
- `planning/` — roadmap, work breakdown, open questions and traceability.
- `engineering/` — engineering standards and interface contracts.
- `software/` — future implementation modules.
- `simulation/` — simulator integration and scenarios.
- `hardware/` — platform profiles and adapters.
- `tests/` — verification suites and acceptance evidence.
- `.github/workflows/` — CI automation.

## Lifecycle

The project uses a tailored staged lifecycle informed by ISO/IEC/IEEE 15288 and ISO/IEC/IEEE 29148 principles. These are process references; no certification or compliance claim is made.

Current phase: **Initiation / preparation**, entering **stakeholder needs and requirements discovery**.

## Safety boundary

Initial development is simulation-first. No flight-control implementation, hardware connection or real-world deployment should proceed until requirements, platform compatibility, operational concept, safety case, legal/regulatory constraints, test evidence and explicit deployment authorization have been reviewed.

AI may assist content analysis and optimization, but AI output must never bypass deterministic safety validation or the independent safety supervisor.
