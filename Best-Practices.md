# Best Practices

> **Previous:** [[Governance]]
>
> **Next:** [[Performance Tuning]]

Practical guidance for running SkillGenie in development and production.

---

# Development

## Use the Mock-Based Test Suite

The entire test suite runs without PostgreSQL:

```bash
python -m pytest tests -q
```

Add tests as new fakes in `tests/conftest.py` (in-memory repositories) rather
than fixture libraries.

## Keep Secrets Out of Source Control

- Use environment variables for database passwords and API keys.
- Store runtime secrets in the SkillGenie vault:
  `skillgenie governance --set-secret <name> <value>`.
- Never commit `VAULT_KEY` or real credentials.

See **→ [[Governance]]**.

## Redact PII Before It Reaches Logs

```python
engine.redact("user@example.com")
```

Enable `governance.privacy.redact_pii` in production configuration.

---

# Skill Lifecycle Hygiene

## Learn Small, Evaluate Often

- Learn candidate skills from real successful traces.
- Route new skills through the human approval workflow before publishing.
- Re-evaluate on relearn/relearn-all to catch quality regressions.

## Monitor Health Continuously

```bash
skillgenie health          # registry-wide overview
skillgenie explain <id>    # individual explainable health
```

## Act on Drift Immediately

```bash
skillgenie drift <skill-id>
skillgenie failures <skill-id>
```

A persistently DEGRADED skill should be re-learned or deprecated via the
evolution engine.

See **→ [[Feedback & Drift]]**.

---

# Recommendation & Search

- Keep skill descriptions and `search_profile` tokens aligned with how your
  agents will phrase tasks.
- Prefer PUBLISHED skills for production recommendations.
- Tune the recommender `top_k` and similarity thresholds per workload.

---

# Operations

## Instrument Agents With Recording Hooks

Send every agent run into the trace store using the framework recorder that
matches your stack. This data is the fuel for learning.

See **→ [[Recording Hooks]]**.

## Benchmark Change

Run `skillgenie benchmark` before and after configuration changes to quantify
impact. To measure against a live registry, construct `BenchmarkRunner` with a
real `SkillStore`.

See **→ [[Benchmarks]]**.

## Pin Configuration Per Environment

Use distinct `config.json` files for dev/staging/production and keep
environment overrides minimal and explicit (precedence:
env → file → defaults).

See **→ [[Configuration]]**.

---

# Security Checklist

- [ ] Database credentials only via environment variables.
- [ ] `VAULT_KEY` set and never committed.
- [ ] PII redaction enabled in production.
- [ ] Data residency set to `self-hosted` (or approved region).
- [ ] Governed secret access reviewed via `skillgenie governance`.
- [ ] Default admin/monitor ports not exposed publicly without auth.

---

# Related Pages

- [[Governance]]
- [[Feedback & Drift]]
- [[Benchmarks]]
- [[Performance Tuning]]
- [[Troubleshooting]]
- [[FAQ]]

---

**Previous:** [[Governance]]

**Next:** [[Performance Tuning]]