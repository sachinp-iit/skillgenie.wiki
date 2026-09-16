# Benchmarks

> **Previous:** [[Recording Hooks]]
>
> **Next:** [[Feedback & Drift]]

The SkillGenie benchmark harness quantifies the value SkillGenie adds to an
agent workload by running an **A/B comparison**: identical tasks executed with
and without SkillGenie recommendations.

---

# Running the Benchmark

```bash
skillgenie benchmark
```

The canonical `web-research` scenario runs 3 tasks across 3 iterations. Because
the warm (with-SkillGenie) and cold (without-SkillGenie) runs use a
deterministic synthetic task runner, **no database or embedders are required**.

---

# What It Measures

The harness reports:

| Metric | Description |
|--------|-------------|
| `with_skillgenie.success_rate` | Warm-path task success rate |
| `with_skillgenie.avg_latency_ms` | Warm-path average latency |
| `without_skillgenie.success_rate` | Cold-path task success rate |
| `without_skillgenie.avg_latency_ms` | Cold-path average latency |
| `improvement.success_rate_delta` | Success rate improvement |
| `improvement.latency_reduction_pct` | Latency reduction percentage |
| `effort_saved` | Blended improvement score |

---

# Example Report

```json
{
  "scenario": "web-research",
  "description": "Web research and summarization tasks.",
  "tasks": 3,
  "iterations": 3,
  "with_skillgenie": {
    "success_rate": 1.0,
    "avg_latency_ms": 84.0
  },
  "without_skillgenie": {
    "success_rate": 1.0,
    "avg_latency_ms": 350.0
  },
  "improvement": {
    "success_rate_delta": 0.0,
    "latency_reduction_pct": 76.0
  },
  "effort_saved": 0.76
}
```

---

# Using the Harness Programmatically

```python
from benchmarks.harness import BenchmarkRunner, BenchmarkScenario

scenario = BenchmarkScenario(
    name="web-research",
    description="Web research tasks",
    skills=[
        {
            "name": "Web Researcher",
            "description": "search the web and summarize results",
            "category": "research",
            "metadata": {
                "search_profile": {
                    "tokens": "Web Researcher search the web and summarize results",
                }
            },
        }
    ],
    tasks=["search the web and summarize results"],
)

report = BenchmarkRunner(config).run(scenario, iterations=3)
```

To benchmark against a live registry, pass a `SkillStore` (and optionally a
recommender) to `BenchmarkRunner` — the warm path then uses real
recommendations instead of the synthetic task runner.

---

# Configuration

```json
{
    "benchmark": {
        "success_overlap": 0.5
    }
}
```

`success_overlap` controls how much skill-description overlap a task needs with
the scenario's skills to count as a warm-path success.

---

# Related Pages

- [[CLI]]
- [[Feedback & Drift]]
- [[Best Practices]]

---

**Previous:** [[Recording Hooks]]

**Next:** [[Feedback & Drift]]