# Feedback & Drift

> **Previous:** [[Benchmarks]]
>
> **Next:** [[Governance]]

SkillGenie learns from **production outcomes**, not just offline traces. Every
time a recommendation is used, the real-world result is recorded back into the
registry, refreshing the skill's success rate and health — and flagging
performance **drift** before it becomes a reliability problem.

---

# Recording Outcomes

## Via CLI

```bash
skillgenie outcome <skill-id> SUCCESS --time 120
skillgenie outcome <skill-id> FAILED --time 500 --rating 1
```

## Via API

```bash
curl -X POST http://localhost:8000/api/v1/outcomes \
  -H "Content-Type: application/json" \
  -d '{"capability_id": "<uuid>", "outcome": "SUCCESS", "latency_ms": 120}'
```

## Via Engine

```python
engine.record_outcome(
    capability_id=skill_id,
    outcome="SUCCESS",
    latency_ms=120,
    rating=5,
)
```

Each outcome updates the skill's `success_rate` and `avg_latency_ms`, then
recomputes its health.

---

# Drift Detection

Drift compares the **recent** success rate against the **historical** baseline
over a configurable window.

```bash
skillgenie drift <skill-id>
```

Result:

```json
{
    "capability_id": "<uuid>",
    "direction": "DEGRADED",
    "recent_rate": 0.0,
    "historical_rate": 0.67,
    "delta": -0.67,
    "threshold": 0.2,
    "window": "last 168 hours"
}
```

Directions:

| Direction | Meaning |
|-----------|---------|
| `DEGRADED` | Recent success rate dropped below the threshold |
| `IMPROVED` | Recent success rate improved past the threshold |
| `STABLE` | No material change |

## Configuration

```json
{
    "feedback": {
        "drift_threshold": 0.20,
        "drift_window_hours": 168
    }
}
```

---

# Recent Failures

```bash
skillgenie failures <skill-id> --limit 20
```

Lists the most recent FAILED outcomes with their latency and metadata — the
first step toward targeted re-learning or deprecation.

---

# Explainable Health

Health is computed from weighted components (confidence, quality, success rate,
latency). The explain endpoint shows exactly how the score was reached:

```bash
skillgenie explain <skill-id>
```

```json
{
    "capability_id": "<uuid>",
    "score": 0.91,
    "grade": "EXCELLENT",
    "components": {
        "confidence": {"value": 0.9, "weight": 0.30, "contribution": 0.27},
        "quality": {"value": 0.8, "weight": 0.30, "contribution": 0.24},
        "success_rate": {"value": 1.0, "weight": 0.30, "contribution": 0.3},
        "latency": {"value": 0.8, "weight": 0.10, "contribution": 0.1}
    }
}
```

---

# Feedback-Driven Lifecycle

The feedback loop integrates with the evolution engine: a persistently degraded
skill becomes a candidate for re-learning or deprecation.

See **→ [[Skill Evolution]]** and **→ [[Skill Health]]**.

---

# Related Pages

- [[CLI]]
- [[REST API & Dashboards]]
- [[Governance]]
- [[Skill Health]]
- [[Skill Evolution]]

---

**Previous:** [[Benchmarks]]

**Next:** [[Governance]]