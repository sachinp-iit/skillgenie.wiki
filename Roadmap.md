# Roadmap

> **Previous:** [[FAQ]]

SkillGenie is feature complete. The roadmap below reflects what is done today
and what is planned next.

---

# Done (Current Release)

- Core engine: learning, evaluation, recommendation, scoring, lifecycle,
  health, evolution, relationship graph, embeddings (hash / local /
  OpenRouter).
- Trace processing: parser, workflow/tool/prompt/input-output extractors,
  skill generator, duplicate detector.
- Framework adapters: LangGraph, LangChain, LlamaIndex, Haystack, CrewAI,
  AutoGen, Semantic Kernel, PydanticAI, custom.
- CLI (33 subcommands), REST API (45 routes), admin + monitor dashboards.
- MCP server with 6 tools and skill export.
- Recording hooks for LangGraph, CrewAI and custom agents.
- Benchmark harness (A/B, latency + success deltas).
- Outcome feedback loop with drift detection and explainable health.
- Enterprise governance: PII redaction, data residency, encrypted secret vault.
- **Intelligent features** (all eight): compositional planning, learned
  ranking, validation harness, drift remediation, gap discovery, marketplace &
  exports, provenance, and the SkillGenie Arena (battles + ELO).
- Mock-based test suite: **231 tests passing** (no PostgreSQL required).

---

# Next Milestones

## 1. Live PostgreSQL / pgvector Integration Testing

- End-to-end verification against PostgreSQL + pgvector.
- Hybrid (keyword + vector) search tuning.
- Migration path for production deployments.

## 2. Production Release (v0.1.0)

- PyPI packaging and publishing.
- CI/CD pipeline (lint, type-check, test matrix).
- Signed releases and changelog automation.

## 3. Enterprise

- Role-based access control on the API.
- Audit export in compliance formats.
- Telemetry anonymization dashboard.
- Multi-tenant skill registries.

## 4. Intelligence (next frontier)

- LLM-assisted skill description refinement.
- Cross-skill composition and delegation planning at scale.
- Automatic warm-up benchmark generation from real production traces.
- Arena matches from real production traces instead of simulation.
- Persist validation reports and write repository-driven provenance.

---

# How to Help

- Open issues for bugs and feature requests.
- Contribute tests — the suite is fully mock-based and easy to extend.
- Test against live PostgreSQL/pgvector and report findings.

See **→ [[Contributing]]**.

---

# Related Pages

- [[Release Notes]]
- [[Contributing]]
- [[Best Practices]]
- [[FAQ]]

---

**Previous:** [[FAQ]]