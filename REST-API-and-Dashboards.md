# REST API & Dashboards

> **Previous:** [[CLI]]
>
> **Next:** [[MCP Server]]

SkillGenie serves a FastAPI REST API and two operational dashboards from a
single process.

---

# Starting the API

```bash
skillgenie api --host 0.0.0.0 --port 8000
```

Or directly with uvicorn:

```bash
uvicorn skillgenie.api.app:create_app --factory --host 0.0.0.0 --port 8000
```

Interactive OpenAPI docs are available at `GET /docs`.

---

# Dashboards

| Route | Dashboard |
|-------|-----------|
| `GET /admin` | Admin dashboard — search, lifecycle actions, health overview |
| `GET /monitor` | Monitoring dashboard — registry stats, status & health charts |

---

# API Route Table

## Health & Monitoring

| Route | Description |
|-------|-------------|
| `GET /api/v1/health` | Registry health overview |
| `GET /api/v1/monitor/overview` | Monitoring overview (totals, statuses, health) |
| `GET /api/v1/monitor/governance` | Governance / compliance summary |
| `GET /api/v1/admin/overview` | Admin overview |

## Traces

| Route | Description |
|-------|-------------|
| `POST /api/v1/traces` | Create an execution trace |
| `GET /api/v1/traces` | List traces |
| `GET /api/v1/traces/{trace_id}` | Trace detail |

## Skills

| Route | Description |
|-------|-------------|
| `GET /api/v1/skills` | List + search skills |
| `GET /api/v1/skills/{skill_id}` | Skill detail |
| `POST /api/v1/learn` | Learn a skill from a trace |
| `POST /api/v1/learn/all` | Learn skills from all traces |
| `POST /api/v1/skills/{skill_id}/relearn` | Relearn a skill |
| `POST /api/v1/skills/{skill_id}/evaluate` | Evaluate a skill |
| `POST /api/v1/skills/{skill_id}/approve` | Approve |
| `POST /api/v1/skills/{skill_id}/reject` | Reject |
| `POST /api/v1/skills/{skill_id}/publish` | Publish |
| `POST /api/v1/skills/{skill_id}/deprecate` | Deprecate |
| `POST /api/v1/skills/{skill_id}/archive` | Archive |
| `POST /api/v1/skills/{skill_id}/restore` | Restore |

## Recommendation

| Route | Description |
|-------|-------------|
| `POST /api/v1/recommend` | Recommend skills for a query |
| `POST /api/v1/recommend/trace/{trace_id}` | Recommend skills from a trace |
| `GET /api/v1/recommend/similar/{skill_id}` | Find similar skills |

## Feedback Loop

| Route | Description |
|-------|-------------|
| `POST /api/v1/outcomes` | Record a recommendation outcome |
| `GET /api/v1/outcomes` | List recent outcomes |
| `GET /api/v1/skills/{skill_id}/drift` | Drift detection result |
| `GET /api/v1/skills/{skill_id}/failures` | Recent failures |
| `GET /api/v1/skills/{skill_id}/health/explain` | Explainable health score |

## Export & Governance

| Route | Description |
|-------|-------------|
| `GET /api/v1/export/{skill_id}?format=&directory=` | Export a skill (claude / openai / bundle / mcp) |
| `POST /api/v1/governance/secrets` | Store a secret in the vault |
| `GET /api/v1/governance/secrets` | List vault secrets |

## Intelligent Features

| Route | Description |
|-------|-------------|
| `POST /api/v1/plan` | Compose a multi-skill plan |
| `POST /api/v1/plan/execute` | Plan, execute and optionally learn |
| `GET /api/v1/skills/{skill_id}/validate` | Validation verdict + readiness score |
| `POST /api/v1/skills/{skill_id}/remediate` | Autonomous drift remediation |
| `GET /api/v1/monitor/gaps` | Gap / novelty / redundancy analysis |
| `GET /api/v1/skills/{skill_id}/provenance` | Provenance dossier |
| `POST /api/v1/arena/battle` | Head-to-head skill battle |
| `GET /api/v1/arena/leaderboard` | Arena ELO leaderboard |

## Executions, Metrics & Audit

| Route | Description |
|-------|-------------|
| `POST /api/v1/executions` | Record an execution |
| `GET /api/v1/executions` | List executions |
| `GET /api/v1/metrics/skills/{skill_id}` | Metrics history |
| `GET /api/v1/audit/skills/{skill_id}` | Audit trail for a skill |

---

# Related Pages

- [[CLI]]
- [[MCP Server]]
- [[Feedback & Drift]]
- [[Governance]]
- [[Architecture]]
- [[Intelligent Features]]

---

**Previous:** [[CLI]]

**Next:** [[MCP Server]]