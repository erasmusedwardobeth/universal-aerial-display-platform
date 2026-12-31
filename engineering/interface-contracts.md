# Interface Contracts — Initial Requirements

**Version:** 0.1.0-draft | **Status:** Conceptual; schemas not yet approved

All interfaces must define versioning, units, coordinate frames, timestamps, validity, error semantics, authentication/authorization where relevant, and backward-compatibility policy.

## Candidate contracts

| Contract | Producer | Consumer | Key information |
|---|---|---|---|
| Content Asset | Ingestion | Visual/geometry engine | Asset type, source, metadata, validation result |
| Display Model | Renderer | Allocator | Time-indexed samples, position, appearance, frame |
| Capability Profile | Adapter | Registry/allocator | Supported commands, limits, sensors, emitter capability |
| Fleet State | Adapter/registry | Allocator/fleet manager | Identity, pose, velocity, health, energy, validity |
| Assignment Plan | Allocator | Motion planner | Unit-to-sample mapping, validity horizon |
| Trajectory Plan | Motion planner | Safety supervisor | Time-parameterized state, constraints, expiry |
| Safety Decision | Safety supervisor | Execution runtime | Permit/inhibit/terminate, scope, reason |
| Normalized Command | Execution runtime | Adapter | Bounded target, sequence, timestamp, expiry |
| Telemetry Event | Adapter/runtime | Monitoring/logging | State, acknowledgement, fault, timestamp |

## Required semantics

Unknown capability is unavailable, not unlimited. Stale state cannot authorize a new physical command. Every command has a validity horizon and sequence identity. Adapter errors are explicit and observable. The safety supervisor is not implemented as an optional adapter feature.
