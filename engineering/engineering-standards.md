# Engineering Standards and Working Agreements

**Version:** 0.1.0-draft

## Process references
Tailor principles from ISO/IEC/IEEE 15288, 12207, 29148 and 42010. They are references, not a claim of compliance or certification.

## Requirements
Unique stable IDs; one obligation per requirement where practical; measurable/verifiable language; source, rationale, priority, verification method and traceability; unresolved values explicitly marked TBD.

## Software quality
Use reviewed changes, automated tests, static analysis, reproducible builds, dependency pinning where appropriate, secure secret handling and documented interfaces. Language/tool choices remain open pending trade studies.

## Robotics and safety
Explicit coordinate frames and units; timestamps and validity; bounded commands; watchdog/timeout semantics; state-estimation quality; capability declarations; simulation and fault injection; independent safety authorization.

## Documentation
Markdown for controlled engineering documents. Record document ID, version, status, owner/reviewer and change history for baselined artefacts. Architecture decisions use ADRs.

## Git
Use short-lived feature branches and pull requests into dev. Protect main as release baseline. Commit messages should describe intent. Do not commit credentials, private keys, flight logs containing sensitive data or generated build artefacts.
