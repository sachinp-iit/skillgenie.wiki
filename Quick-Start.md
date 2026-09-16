# Quick Start

> **Previous:** [[Configuration]]
>
> **Next:** [[First Skill]]

This guide gets you from a fresh checkout to a running SkillGenie in minutes.

SkillGenie works out of the box for evaluation and development with **in-memory
repositories** (no PostgreSQL required). Only production persistence needs a
PostgreSQL + pgvector database.

---

# Run the End-to-End Demo

The demo exercises the full pipeline — learn, approve, publish, recommend and
health — using in-memory repositories:

```bash
python examples/demo.py
```

Expected output (abbreviated):

```text
Learned new skill: Web Research (DRAFT)
Approved: Web Research
Published: Web Research
Recommendation (EXACT, similarity=1.00): Web Research
Health: GOOD
```

---

# Run the Test Suite

The suite is fully mock-based and requires no PostgreSQL or embedders:

```bash
python -m pytest tests -q
```

Result: **174 tests passing**.

---

# Use the CLI

```bash
# Learn a skill from an execution trace
skillgenie learn <trace-id>

# List and search the registry
skillgenie list
skillgenie search "search the web for product reviews"

# Lifecycle management
skillgenie approve <skill-id>
skillgenie publish <skill-id>

# Recommendation
skillgenie recommend "search the web for product reviews"
```

Run `skillgenie --help` for the complete command reference.

See **→ [[CLI]]** for the full command reference.

---

# Serve the REST API

```bash
skillgenie api --host 0.0.0.0 --port 8000
```

Then open:

- `http://localhost:8000/docs` — interactive API docs
- `http://localhost:8000/admin` — admin dashboard
- `http://localhost:8000/monitor` — monitoring dashboard

See **→ [[REST API & Dashboards]]** for the route table.

---

# Start the MCP Server

```bash
skillgenie mcp --host 127.0.0.1 --port 3100
```

See **→ [[MCP Server]]** for configuration and available tools.

---

# Feedback Loop & Governance

```bash
skillgenie outcome <skill-id> SUCCESS --time 120
skillgenie drift <skill-id>
skillgenie explain <skill-id>
skillgenie governance
skillgenie benchmark
```

See **→ [[Feedback & Drift]]**, **→ [[Governance]]** and **→ [[Benchmarks]]**.

---

# Next Steps

- [[First Skill]]
- [[Skills]]
- [[Execution Traces]]
- [[Skill Learning]]
- [[Using with LangGraph]]

---

# Related Pages

- [[Installation]]
- [[Configuration]]
- [[CLI]]
- [[REST API & Dashboards]]
- [[Troubleshooting]]

---

**Previous:** [[Configuration]]

**Next:** [[First Skill]]