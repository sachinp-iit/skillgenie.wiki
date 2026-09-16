# Release Notes

> **Previous:** [[Roadmap]]

# v0.1.0 (in development)

SkillGenie reaches **feature complete** status with mock-based test coverage
(**174 tests passing**).

## New Features

### Model Context Protocol
- MCP server (`skillgenie mcp`) exposing 6 tools: search, list, recommend,
  learn, export, health.
- Skill export as standalone, portable tool definitions (CLI, API, MCP).

### Recording Hooks
- `LangGraphRecorder` — wrap any graph; every `invoke()` is recorded.
- `CrewAIRecorder` — record crew runs after completion.
- `CustomRecorder` — decorate any agent function with `@recorder.trace(...)`.

### Benchmark Harness
- A/B benchmark (with vs. without SkillGenie) using deterministic synthetic
  tasks; no database required.
- `skillgenie benchmark` CLI command.

### Outcome Feedback Loop & Drift Detection
- Record real-world outcomes (`skillgenie outcome`, `POST /api/v1/outcomes`).
- Success rate + health refresh on every outcome.
- Drift detection comparing recent vs. historical success rates
  (`skillgenie drift`, `GET /skills/{id}/drift`).
- Explainable health score (`skillgenie explain`).

### Enterprise Governance
- PII redaction (email, phone, card, IP) and data residency controls.
- Encrypted secret vault (`VAULT_KEY`, OS keyring, or local file fallback).
- Compliance report via CLI, API, or `engine.governance_report()`.

## Improvements

- New `skill_outcomes` database table with supporting indexes.
- New engine methods: `record_outcome`, `detect_drift`, `recent_failures`,
  `health_explanation`, `governance_report`, `redact`.
- New API schemas: `OutcomeCreate`, `SecretSet`.
- 11 new REST endpoints and 8 new CLI subcommands.
- README and wiki expanded with operational guides (CLI, API, MCP, recording
  hooks, benchmarks, feedback/drift, governance, architecture).

## Test Coverage

- 174 passing tests across engine, storage, tracing, adapters, scoring,
  health, evolution, recommender, learner, evaluator, lifecycle, feedback,
  MCP, integrations, benchmarks, governance, API and CLI.

---

# Related Pages

- [[Roadmap]]
- [[Contributing]]

---

**Previous:** [[Roadmap]]