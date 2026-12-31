# Initial Risk Register

**Document ID:** UADP-RSK-001 | **Version:** 0.1.0-draft | **Status:** Initial qualitative register

Scores are not assigned until likelihood/severity scales and operating context are agreed. This register is not a complete hazard analysis or safety case.

| ID | Hazard / risk | Initial control direction | Owner | Status |
|---|---|---|---|---|
| RSK-001 | Collision between units | Separation constraints, validated trajectories, independent monitoring and safe abort | Engineering | Open |
| RSK-002 | Unit leaves approved operating volume | Geofence enforcement, localization health checks and bounded commands | Engineering | Open |
| RSK-003 | Loss/staleness of localization | State validity checks, inhibit policy and defined safe response | Engineering | Open |
| RSK-004 | Communication loss or delayed command | Command expiry, sequence/acknowledgement and lost-link behavior | Engineering | Open |
| RSK-005 | Low battery or energy estimate error | Conservative reserve policy, health monitoring and controlled withdrawal | Engineering | Open |
| RSK-006 | Heterogeneous adapter maps commands incorrectly | Capability contracts, unit tests, hardware-in-loop and adapter qualification | Engineering | Open |
| RSK-007 | Fleet change destabilizes display or motion | Controlled transition, reallocation, bounded update rate and safe degrade | Engineering | Open |
| RSK-008 | AI produces invalid geometry or unsafe recommendation | Schema/constraint validation; AI cannot authorize flight | Engineering | Open |
| RSK-009 | Cyber compromise of command or telemetry channel | Authentication, authorization, key management, secure updates and audit | Engineering | Open |
| RSK-010 | Unsafe operation near people/property/airspace | Site assessment, separation, operational restrictions and regulatory authorization | Client / operator | Open |
| RSK-011 | Simulation fails to represent physical behavior | Model validation, uncertainty margins, HIL and staged test evidence | Engineering | Open |
| RSK-012 | Weather/environment exceeds platform limits | Environmental sensing and conservative operating envelope | Operator / engineering | Open |

## Mandatory boundary

Initial development is simulation-first. No real-world flight should occur until hazards are analyzed, mitigations verified, platform limitations understood, legal/regulatory approvals confirmed and the client explicitly authorizes a controlled test.
