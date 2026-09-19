# Release Notes

> **Previous:** [[Roadmap]]

# v0.1.0 (in development)

SkillGenie reaches **feature complete** status with mock-based test coverage
(**231 tests passing**).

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

### Intelligent & Autonomous Features
- **Compositional planning** — `TaskDecomposer` + `CompositePlanner` produce
  ordered, dependency-aware plans; `plan` / `plan-execute` CLI + `POST /plan`
  and `POST /plan/execute`.
- **Learned ranking** — `LearnedRanker` re-ranks recommendations using bandit
  fits, recency and latency; `ranking` config section with `Config.set` runtime
  override.
- **Validation harness** — `SkillValidator` grades skills into
  READY / NEEDS_WORK / INVALID with `readiness_score`; `validate` CLI + API.
- **Drift remediation** — `SkillRemediator` applies autonomous, audited
  remediation (`flag_review`, `suppress_recommendations`, forced
  `retrain`/`deprecate`); `remediate` CLI + API.
- **Gap discovery** — `SkillGapAnalyzer` surfaces category coverage, tool gaps,
  novelty opportunities and redundancy; `gaps` CLI + `GET /monitor/gaps`.
- **Marketplace & exports** — `MarketplaceIndex` catalog with sha256 digests;
  export to Claude / OpenAI / bundle / MCP; `export` CLI + API.
- **Provenance** — `SkillProvenance` dossiers (source traces, audit trail,
  outcomes, explainability narrative); `provenance` CLI + API.
- **SkillGenie Arena** — `ArenaAgent` failure-injection simulation and
  `SkillGenieArena` ELO battles + persistent leaderboard; `arena` CLI +
  `POST /arena/battle` + `GET /arena/leaderboard`.

## Improvements

- New `rank`, `validate`, `remediate`, `gap`, `provenance`, `arena` modules;
  new `marketplace` and `planning` packages; `plan` model.
- New engine methods: `compose`, `execute_plan`, `recommend` (re-ranked),
  `validate_skill`, `remediate`, `analyze_gaps`, `export_skill`,
  `skill_provenance`, `arena_battle`, `arena_leaderboard`.
- New API schemas: `PlanRequest`, `PlanExecuteRequest`, `RemediateRequest`,
  `ArenaBattleRequest`.
- 8 new REST endpoints and 8 new CLI subcommands (33 total).
- README and wiki expanded with an **Intelligent Features** guide.

## Test Coverage

- 231 passing tests across engine, storage, tracing, adapters, scoring,
  health, evolution, recommender, learner, evaluator, lifecycle, feedback,
  MCP, integrations, benchmarks, governance, API, CLI, planning, ranking,
  validation, remediation, gaps, marketplace, provenance and arena.

---

# Related Pages

- [[Roadmap]]
- [[Contributing]]

---

**Previous:** [[Roadmap]]