# Changelog

All notable changes to `n8n-hubspot-pipeline-stage-exit-criteria-gatekeeper` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-11-30

### Added
- Importable n8n workflow (`workflow.json`) inspecting real-time HubSpot `dealstage` webhook transitions against stage-specific exit criteria.
- Exit criteria checks for associated Decision Maker contacts (`decision_maker`), future `YYYY-MM-DD` dates in `hs_next_step` (`next_step_future`), minimum `discovery_notes` length (`discovery_notes`), and positive deal `amount` (`amount_positive`).
- Safe dry-run mode (`GATEKEEPER_DRY_RUN=true` by default), live stage reversion (`PATCH /crm/v3/objects/deals/{dealId}`), simulation mode, and `zzz_TEST_` test-record handling.
- Deal owner lookup (`GET /crm/v3/owners/{ownerId}`) and formatted Slack violation notifications.
- Comprehensive documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).