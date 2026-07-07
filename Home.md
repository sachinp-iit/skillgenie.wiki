# 🧞 SkillGenie

> **Autonomous Skill Discovery, Learning, Evolution & Recommendation Framework for Agentic AI**

Welcome to the SkillGenie Wiki.

SkillGenie is an open-source Python library that enables AI agents to automatically discover, learn, evaluate, evolve, recommend, and manage reusable skills from execution traces.

Instead of manually building workflows for every task, SkillGenie continuously observes successful agent executions and converts them into reusable skills that improve future performance.

Whether you are building AI agents with LangGraph, LangChain, CrewAI, AutoGen, LlamaIndex, or your own framework, SkillGenie acts as the autonomous skill layer that learns from experience.

---

# What is SkillGenie?

Modern AI agents repeatedly solve similar problems but rarely remember how they solved them.

SkillGenie changes this by introducing a persistent skill learning layer.

It continuously:

- Observes execution traces
- Learns reusable skills
- Evaluates skill quality
- Detects duplicate skills
- Evolves existing skills
- Recommends the best skills for new tasks
- Maintains a searchable skill registry

Instead of creating workflows manually, agents become progressively smarter by learning from previous successful executions.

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
- PostgreSQL + pgvector Support
- Human Approval Workflow
- Framework Agnostic

---

# Supported Frameworks

SkillGenie is designed to work with any Agentic AI framework.

Current integrations include:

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

---

# Wiki Contents

## Getting Started

- Installation
- Configuration
- Quick Start
- First Skill

---

## Concepts

- Skills
- Execution Traces
- Skill Learning
- Skill Evaluation
- Skill Recommendation
- Skill Evolution
- Skill Lifecycle
- Skill Relationship Graph

---

## Framework Integrations

- LangGraph
- LangChain
- CrewAI
- AutoGen
- LlamaIndex
- Haystack
- Microsoft Semantic Kernel
- PydanticAI

---

## Developer Guide

- Project Architecture
- Database Design
- Repository Layer
- Core Engine
- Embedding Engine
- Recommendation Engine

---

## API Reference

- SkillGenie
- SkillLearner
- SkillEvaluator
- SkillRecommender
- Database API
- Configuration API

---

## Examples

- Basic Usage
- Learning Skills
- Recommending Skills
- Updating Skills
- Custom Integrations

---

## Operations

- Best Practices
- Performance Tuning
- Troubleshooting
- Frequently Asked Questions

---

# Roadmap

Current development focuses on:

- Core Engine
- Skill Learning
- Skill Evaluation
- Recommendation Engine
- Embedding Engine
- Relationship Graph

Future releases will include:

- Framework Adapters
- REST API
- CLI
- Monitoring Dashboard
- Admin Dashboard
- Enterprise Features

---

# Contributing

Contributions, issues, feature requests, and pull requests are welcome.

Please read the **Contributing** guide before submitting changes.

---

# License

SkillGenie is released under the MIT License.

---

# Author

**Sachin Pate**

---

Continue with the next page:

**Getting-Started.md**