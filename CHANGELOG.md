# Changelog

All notable changes to ParkSmart Kenya are documented here. This project is an educational prototype; entries describe code and documentation changes, not production deployments or real-world adoption.

## 0.2.0 — Unreleased

### Added
- Installable project metadata and development dependency setup.
- GitHub Actions test matrix for Python 3.10, 3.11, and 3.12.
- Contributor and security-reporting guidance.
- Expanded README, algorithm notes, and data-structure documentation.
- Regression and hardening tests for queue persistence, database constraints, HTML escaping, and repeated exit requests.

### Changed
- Clarified that payment and barrier behaviour are simulations.
- Added database constraints for valid states, one active session per vehicle, and one active session per parking slot.
- Serialized the web demo's shared SQLite access and escaped user-controlled text in HTML responses.
- Improved request-size handling and error messages in the local web demo.
- Corrected Windows PowerShell environment activation instructions.

### Fixed
- Prevented repeated exit requests from overwriting an outstanding exit time or fee.
- Corrected the repository ignore rules and removed generated Python bytecode from version control.

### Limitations
- No real payment provider, physical barrier, authentication, TLS, production deployment, or external adoption is included or claimed.
- This release is not yet published; this changelog is a draft on the open readiness branch.
