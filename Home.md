# 🧞 SkillGenie

> **Autonomous Skill Discovery, Learning, Evolution & Recommendation Framework for Agentic AI**

Welcome to the official **SkillGenie Wiki**.

SkillGenie is an open-source Python library that enables AI agents to automatically discover, learn, evaluate, evolve, recommend, and manage reusable skills from execution traces.

Instead of manually building workflows for every task, SkillGenie continuously observes successful agent executions and converts them into reusable skills that improve future agent performance.

Whether you are building AI agents with LangGraph, LangChain, CrewAI, AutoGen, LlamaIndex, Haystack, Semantic Kernel, or your own framework, SkillGenie becomes the autonomous skill layer that enables continuous learning.

---

# Navigation

## Getting Started

- [[Getting Started]]
- [[Installation]]
- [[Configuration]]
- [[Quick Start]]
- [[First Skill]]

---

## Core Concepts

- [[Skills]]
- [[Execution Traces]]
- [[Skill Learning]]
- [[Skill Generation]]
- [[Skill Evaluation]]
- [[Skill Recommendation]]
- [[Skill Evolution]]
- [[Skill Lifecycle]]
- [[Skill Health]]
- [[Relationship Graph]]

---

## Intelligent & Autonomous Features

- [[Intelligent Features]]
- [[Compositional Planning]]
- [[Learned Ranking]]
- [[Validation Harness]]
- [[Drift Remediation]]
- [[Gap Discovery]]
- [[Marketplace & Exports]]
- [[Provenance]]
- [[SkillGenie Arena]]

---

## Framework Integrations

- [[Using with LangGraph]]
- [[Using with LangChain]]
- [[Using with CrewAI]]
- [[Using with AutoGen]]
- [[Using with LlamaIndex]]
- [[Using with Haystack]]
- [[Using with PydanticAI]]
- [[Using with Semantic Kernel]]
- [[Custom Framework Integration]]

---

## Developer Guide

- [[Architecture]]
- [[Project Structure]]
- [[Database Design]]
- [[Repository Layer]]
- [[Core Engine]]
- [[Embedding Engine]]
- [[Recommendation Engine]]

---

## API Reference

- [[SkillGenie API]]
- [[SkillLearner API]]
- [[SkillEvaluator API]]
- [[SkillRecommender API]]
- [[Database API]]
- [[Configuration API]]

---

## Examples

- [[Basic Example]]
- [[Learning Skills]]
- [[Skill Recommendation]]
- [[Updating Skills]]
- [[Batch Learning]]
- [[Custom Skill Generation]]

---

## Operations

- [[CLI]]
- [[REST API & Dashboards]]
- [[MCP Server]]
- [[Recording Hooks]]
- [[Benchmarks]]
- [[Feedback & Drift]]
- [[Governance]]
- [[Best Practices]]
- [[Performance Tuning]]
- [[Troubleshooting]]
- [[FAQ]]

---

## Community

- [[Roadmap]]
- [[Contributing]]
- [[Release Notes]]

---

# What is SkillGenie?

Modern AI agents repeatedly solve similar problems but rarely remember **how** they solved them.

Every successful execution is typically discarded after the response is returned.

SkillGenie introduces a persistent skill learning layer that continuously learns from successful executions and converts them into reusable skills.

It continuously:

- Observes execution traces
- Learns reusable skills
- Evaluates skill quality
- Detects duplicate skills
- Evolves existing skills
- Recommends the best skills
- Maintains a searchable skill registry
- Improves future executions

Instead of manually designing workflows, agents continuously become smarter through experience.

---

# Key Features

- Autonomous Skill Discovery
- Skill Learning from Execution Traces
- Automatic Skill Generation
- Skill Evaluation
- Skill Recommendation
- Skill Evolution
- Skill Lifecycle Management
- Skill Health Monitoring
- Skill Relationship Graph
- Semantic Search
- Outcome Feedback Loop & Drift Detection
- Model Context Protocol (MCP) Server & Skill Export
- Framework Recording Hooks (LangGraph, CrewAI, custom)
- Benchmark Harness
- Enterprise Governance (privacy, secret vault, explainability)
- Compositional Multi-Skill Planning
- Learned Recommendation Ranking
- Skill Validation & Readiness Scoring
- Autonomous Drift Remediation
- Gap & Novelty Discovery
- Skill Marketplace & Claude / OpenAI / MCP Exports
- Provenance & Explainability Dossiers
- SkillGenie Arena (battles + ELO leaderboard)
- PostgreSQL + pgvector Support
- Human Approval Workflow
- Framework Agnostic

---

# Supported Frameworks

SkillGenie integrates with any Agentic AI framework.

Official examples are provided for:

- LangGraph
- LangChain
- CrewAI
- AutoGen
- LlamaIndex
- Haystack
- Microsoft Semantic Kernel
- PydanticAI
- Custom Frameworks

---

# How SkillGenie Works

```text
                    Agent Execution
                           │
                           ▼
                  Execution Trace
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
                 Candidate Skill
                           │
                           ▼
                 Skill Evaluation
                           │
                           ▼
              Duplicate Detection
                           │
                           ▼
                  Skill Registry
                           │
                           ▼
             Recommendation Engine
                           │
                           ▼
                 Future AI Agents
```

---

# Library Architecture

```text
                  +----------------------+
                  |      AI Agent        |
                  +----------+-----------+
                             |
                             ▼
                +-------------------------+
                |     Execution Trace     |
                +------------+------------+
                             |
                             ▼
                  +----------------------+
                  |    Trace Parser      |
                  +----------+-----------+
                             |
                             ▼
              +-----------------------------+
              | Workflow & Prompt Extraction |
              +---------------+-------------+
                              |
                              ▼
                  +----------------------+
                  |   Skill Generator    |
                  +----------+-----------+
                             |
                             ▼
                  +----------------------+
                  |  Skill Evaluator     |
                  +----------+-----------+
                             |
                             ▼
                  +----------------------+
                  | Duplicate Detector   |
                  +----------+-----------+
                             |
                             ▼
                  +----------------------+
                  |   Skill Registry     |
                  +----------+-----------+
                             |
                             ▼
                  +----------------------+
                  | Recommendation Engine|
                  +----------------------+
```

---

# Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.11+ |
| Database | PostgreSQL |
| Vector Search | pgvector |
| ORM | SQLAlchemy 2.x |
| Validation | Pydantic v2 |
| Logging | Loguru |
| Serialization | orjson |

---

# Installation

```bash
git clone git@github.com:sachinp-iit/skillgenie.git

cd skillgenie

python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux/macOS
source .venv/bin/activate

pip install -r requirements.txt

pip install -e .
```

For complete installation instructions, see:

**→ [[Installation]]**

---

# Documentation Roadmap

If you are new to SkillGenie, follow these pages in order.

1. [[Getting Started]]
2. [[Installation]]
3. [[Configuration]]
4. [[Quick Start]]
5. [[First Skill]]
6. [[Skills]]
7. [[Execution Traces]]
8. [[Skill Learning]]
9. [[Using with LangGraph]]

After these pages you will be ready to integrate SkillGenie into production applications.

---

# Current Development Status

SkillGenie is **feature complete** and covered by a mock-based test suite
(**231 tests passing** — no PostgreSQL required to run the tests).

Implemented and verified:

- Core Engine (learning, evaluation, recommendation, evolution, lifecycle, health)
- Embedding Engine (hash, sentence-transformers, OpenRouter; pluggable factory)
- Relationship Graph Builder
- CLI (33 subcommands), REST API (45 routes), Admin & Monitor dashboards
- MCP Server (6 tools) + Skill Export
- Framework Recording Hooks (LangGraph, CrewAI, custom decorator)
- Benchmark Harness
- Outcome Feedback Loop & Drift Detection
- Enterprise Governance (privacy, data residency, secret vault)
- Compositional Planning (`compose` / `execute_plan`)
- Learned Recommendation Ranking (`ranking.mode`)
- Skill Validation Harness (`validate`)
- Autonomous Drift Remediation (`remediate`)
- Gap & Novelty Discovery (`gaps`)
- Skill Marketplace & Exports (`export`)
- Provenance & Explainability (`provenance`)
- SkillGenie Arena (`arena battle` / `arena rank`)

Remaining milestones:

1. Live PostgreSQL/pgvector integration testing
2. Production Release (v0.1.0)

---

# Contributing

We welcome contributions from the community.

Please read:

- [[Contributing]]

before submitting issues or pull requests.

---

# License

SkillGenie is released under the MIT License.

---

# Author

**Sachin Pate**

---

## Next Page

➡️ **[[Getting Started]]**