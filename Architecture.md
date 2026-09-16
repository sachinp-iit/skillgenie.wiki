# Architecture

> **Previous:** [[REST API & Dashboards]]
>
> **Next:** [[Database Design]]

This page maps the SkillGenie runtime architecture, the data flow, and the
project layout.

---

# High-Level Data Flow

```text
                     Agent Execution
                            │
                            ▼
                   Execution Trace
                            │
                            ▼
             [ Recording Hooks / Ingestion ]
                            │
                            ▼
                    Trace Parser
                            │
                            ▼
                  Workflow Extraction
                            │
                            ▼
              Tool / Prompt Extraction
                            │
                            ▼
                  Candidate Skill (DRAFT)
                            │
                            ▼
                  Skill Evaluation
                            │
                            ▼
              Duplicate Detection
                            │
                            ▼
         ┌──────────── Skill Registry ────────────┐
         │   Lifecycle  ·  Health  ·  Metrics      │
         └──────────────────┬─────────────────────┘
                            │
              Recommendation Engine
                            │
                            ▼
                  Future AI Agents
                            │
                            ▼
              Outcome Feedback Loop
              (success rate, drift detection)
```

---

# Runtime Layers

## 1. Ingestion & Recording

Recording hooks capture agent runs from any framework (LangGraph, CrewAI,
custom) and persist them as execution traces.

- `skillgenie/integrations/` — `BaseRecorder`, `LangGraphRecorder`, `CrewAIRecorder`, `CustomRecorder`
- `skillgenie/tracing/` — parser + extractors (workflow, tool, prompt, input/output)
- `skillgenie/adapters/` — framework normalization

## 2. Learning & Generation

Traces are converted into candidate skills with generated names, descriptions,
workflows, tools, prompts, and input/output schemas.

- `skillgenie/core/learner.py` — `learn()`, `learn_all()`, `relearn()`
- `skillgenie/core/evaluator.py` — evaluation pipeline
- `skillgenie/tracing/duplicate_detector.py`

## 3. Scoring & Health

Every skill carries confidence, quality, success rate, usage and latency
metrics that combine into an explainable health score.

- `skillgenie/core/scorer.py`
- `skillgenie/core/health.py`
- `skillgenie/core/feedback.py` — outcome-based refresh + drift detection

## 4. Registry & Lifecycle

- `skillgenie/storage/skill_store.py`
- `skillgenie/core/lifecycle.py` — DRAFT → CANDIDATE → APPROVED → PUBLISHED → DEPRECATED → ARCHIVED
- `skillgenie/core/evolution.py` — version bumps, deprecation, snapshots
- `skillgenie/database/repositories/` — SQLAlchemy repositories

## 5. Recommendation & Search

- `skillgenie/core/recommender.py` — exact / similar / related / fallback
- `skillgenie/embeddings/` — pluggable provider factory

## 6. Interfaces & Governance

- `skillgenie/cli/` — 25 subcommands
- `skillgenie/api/` — FastAPI apps, routers, schemas
- `skillgenie/dashboard/` — admin & monitor HTML dashboards
- `skillgenie/mcp/` — MCP server + skill export
- `skillgenie/governance/` — privacy, vault, compliance report
- `benchmarks/` — A/B benchmark harness

---

# MCP & Feedback Services

- **MCP** (`skillgenie/mcp/server.py`) exposes 6 tools that call into the store,
  learner, recommender and health services.
- **Feedback** (`skillgenie/core/feedback.py`) refreshes success rate and
  triggers drift detection using the outcome repository.

---

# Project Structure

```text
skillgenie/
├── skillgenie/
│   ├── core/            # engine, learner, evaluator, recommender, scorer,
│   │                    # lifecycle, health, evolution, feedback
│   ├── api/             # FastAPI app + routers + schemas
│   ├── cli/             # command-line interface
│   ├── dashboard/       # admin/monitor templates
│   ├── mcp/             # MCP server + skill export
│   ├── integrations/    # recording hooks
│   ├── governance/      # privacy, vault, manager
│   ├── adapters/        # framework adapters
│   ├── embeddings/      # provider factory
│   ├── graph/           # relationship graph
│   ├── storage/         # skill store
│   ├── database/        # connection, session, repositories, SQL
│   ├── models/          # pydantic models (incl. outcome)
│   ├── tracing/         # parser & extractors
│   ├── utils/           # logger
│   ├── config.py
│   ├── constants.py
│   └── exceptions.py
├── benchmarks/          # harness + scenario runner
├── config/              # config.json
├── examples/            # demo.py
└── tests/               # mock-based test suite (174 tests)
```

---

# Configuration

Configuration flows: **environment variables → config.json → compiled defaults**.
All settings are grouped in sections (`database`, `embedding`, `learning`,
`feedback`, `mcp`, `integrations`, `benchmark`, `governance`, `logging`).

See **→ [[Configuration]]**.

---

# Related Pages

- [[Project Structure]]
- [[Core Engine]]
- [[Database Design]]
- [[REST API & Dashboards]]
- [[MCP Server]]

---

Array of related pages is above.

**Previous:** [[REST API & Dashboards]]

**Next:** [[Database Design]]