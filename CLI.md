# CLI

> **Previous:** [[Getting Started]]
>
> **Next:** [[REST API & Dashboards]]

SkillGenie ships a rich command-line interface (`skillgenie`) wired directly to
the engine.

```text
usage: skillgenie [-h] [--config CONFIG]
                  {init-db,ingest,learn,learn-all,relearn,list,show,recommend,
                   approve,reject,publish,deprecate,archive,restore,exec,health,
                   search,api,outcome,drift,failures,explain,validate,export,plan,
                   plan-execute,remediate,gaps,provenance,arena,mcp,governance,
                   benchmark} ...
```

Global options:

| Option | Description |
|--------|-------------|
| `--config CONFIG` | Path to the configuration file (default `config/config.json`) |

---

# Database

### `init-db`

Initialize the database schema (tables and indexes).

```bash
skillgenie init-db
```

---

# Traces

### `ingest <trace-file>`

Ingest an execution trace from a JSON file.

```bash
skillgenie ingest trace.json
```

---

# Learning

| Command | Description |
|---------|-------------|
| `learn <trace-id>` | Learn a skill from a single trace |
| `learn-all` | Learn skills from all traces |
| `relearn <skill-id> [trace-id]` | Relearn (reopen for review) a skill |

```bash
skillgenie learn 8f8ac0c6-...
skillgenie learn-all
skillgenie relearn <skill-id>
```

---

# Registry

| Command | Description |
|---------|-------------|
| `list [--status STATUS] [--category CATEGORY]` | List skills |
| `show <skill-id>` | Show skill details |
| `search "query"` | Semantic search |

```bash
skillgenie list --status PUBLISHED
skillgenie show <skill-id>
skillgenie search "search the web for product reviews"
```

---

# Lifecycle

| Command | Description |
|---------|-------------|
| `approve <skill-id>` | Approve a candidate skill |
| `reject <skill-id>` | Reject a candidate skill |
| `publish <skill-id>` | Publish an approved skill |
| `deprecate <skill-id>` | Deprecate a skill |
| `archive <skill-id>` | Archive a skill |
| `restore <skill-id>` | Restore an archived skill |

Lifecycle path:

```text
DRAFT → CANDIDATE → APPROVED → PUBLISHED → DEPRECATED → ARCHIVED
```

---

# Execution & Health

| Command | Description |
|---------|-------------|
| `exec <skill-id>` | Record a skill execution |
| `health` | Show the skill health overview |

---

# Recommendation

### `recommend "query" [--top-k N]`

Recommend skills for a task.

```bash
skillgenie recommend "compile a summary of research papers"
```

---

# Feedback Loop & Drift Detection

| Command | Description |
|---------|-------------|
| `outcome <skill-id> <SUCCESS\|FAILED> [--time MS] [--rating N] [--rec REC_ID]` | Record a real-world outcome |
| `drift <skill-id>` | Detect performance drift (DEGRADED / IMPROVED / STABLE) |
| `failures <skill-id> [--limit N]` | Show recent failures |
| `explain <skill-id>` | Explain the health score with weighted components |

```bash
skillgenie outcome <skill-id> SUCCESS --time 120
skillgenie drift <skill-id>
skillgenie explain <skill-id>
```

See **→ [[Feedback & Drift]]**.

---

# MCP & Export

| Command | Description |
|---------|-------------|
| `mcp [--host H] [--port P]` | Start the MCP server (stdio) |
| `export <skill-id> [--format FORMAT] [--output DIR]` | Export a skill (`claude`, `openai`, `bundle`, `mcp`) |

See **→ [[Marketplace & Exports]]**.

---

# Intelligent & Autonomous Commands

| Command | Description |
|---------|-------------|
| `plan "task" [--top-k N] [--status S]` | Compose a multi-skill plan |
| `plan-execute "task" [--learn]` | Plan, execute and optionally learn |
| `validate <skill-id>` | Validation verdict + readiness score (READY / NEEDS_WORK / INVALID) |
| `remediate <skill-id> [--mode auto\|review] [--force]` | Autonomous drift remediation |
| `gaps [--category-limit N]` | Gap / novelty / redundancy analysis |
| `provenance <skill-id>` | Lineage, attribution and explainability dossier |
| `arena battle "task" --skill-a ID --skill-b ID [--rounds N] [--fail-rate F]` | Head-to-head skill battle |
| `arena rank` | ELO leaderboard |

```bash
skillgenie plan "plan a software project"
skillgenie validate <skill-id>
skillgenie remediate <skill-id> --mode auto
skillgenie gaps
skillgenie provenance <skill-id>
skillgenie arena battle "research a topic" --skill-a <id> --skill-b <id> --rounds 5
skillgenie arena rank
```

See **→ [[Intelligent Features]]**.

---

# Governance

### `governance [--set-secret NAME VALUE]`

Show the governance/compliance summary, or store a vault secret.

```bash
skillgenie governance
skillgenie governance --set-secret api_key sk-live-...
```

See **→ [[Governance]]**.

---

# Benchmarks

### `benchmark`

Run the SkillGenie benchmark suite. Uses deterministic synthetic tasks, so it
**does not require a database**.

```bash
skillgenie benchmark
```

See **→ [[Benchmarks]]**.

---

# API Server

### `api [--host HOST] [--port PORT] [--reload]`

Start the REST API server and dashboards.

```bash
skillgenie api --host 0.0.0.0 --port 8000
```

---

# Related Pages

- [[Quick Start]]
- [[REST API & Dashboards]]
- [[MCP Server]]
- [[Feedback & Drift]]
- [[Governance]]
- [[Benchmarks]]
- [[Intelligent Features]]

---

**Previous:** [[Getting Started]]

**Next:** [[REST API & Dashboards]]