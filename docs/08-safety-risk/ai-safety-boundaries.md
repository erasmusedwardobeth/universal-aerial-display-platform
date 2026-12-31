# AI Safety Boundaries

**Document ID:** UADP-SAF-002 | **Version:** 0.1.0-draft | **Status:** Proposed

1. AI is not a flight-safety authority.
2. AI-generated content geometry, allocation suggestions or predictions must be schema-checked and constrained before use.
3. AI cannot issue raw actuator/flight commands or bypass the adapter and safety layers.
4. The safety supervisor must be independent of AI inference and capable of inhibiting or terminating execution.
5. Safety-critical limits and state transitions require deterministic implementations and explicit tests.
6. Unknown, stale, malformed or low-confidence AI output is rejected or routed to a defined fallback.
7. Model versions, datasets, prompts/configuration where applicable, and evaluation evidence must be recorded.
8. A human operator retains explicit authority to pause or terminate a show; emergency behavior must not depend on a generative model.

These boundaries are design requirements to be refined through hazard analysis and system safety review.
