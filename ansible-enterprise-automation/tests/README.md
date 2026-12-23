# Tests

This repository includes CI syntax validation and linting. Extend this directory with Molecule scenarios and integration tests for each supported Linux distribution.

Recommended tests:
- Idempotency for provisioning and hardening roles.
- Patch approval flag blocks execution when false.
- Incident remediation rejects non-allowlisted actions.
- Missing and stale backup markers fail validation.
- SSH configuration validates successfully before handler reload.
