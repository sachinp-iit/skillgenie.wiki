# Intelligent Features

> **Previous:** [[Skill Health]]
>
> **Next:** [[Best Practices]]

SkillGenie's eight intelligent features turn a passive skill registry into an
autonomous learning system. Every feature ships as engine methods, CLI
commands and REST endpoints, and is covered by the mock-based test suite
(no PostgreSQL required).

| Feature | Purpose | Entry point |
|---------|---------|-------------|
| [[Compositional Planning]] | Break composite tasks into ordered, skill-backed sub-tasks | `engine.compose` / `engine.execute_plan` |
| [[Learned Ranking]] | Re-rank recommendations from real outcome feedback | `engine.recommend` (via `ranking.mode`) |
| [[Validation Harness]] | Grade skills and emit actionable readiness verdicts | `engine.validate_skill` |
| [[Drift Remediation]] | Autonomously recover drifting / failing skills | `engine.remediate` |
| [[Gap Discovery]] | Find missing categories, tools and novel opportunities | `engine.analyze_gaps` |
| [[Marketplace & Exports]] | Publish a catalog; export to Claude / OpenAI / MCP | `engine.export_skill` |
| [[Provenance]] | Reconstruct lineage, attribution and explanations | `engine.skill_provenance` |
| [[SkillGenie Arena]] | Battle skills under stress and rank by ELO | `engine.arena_battle` / `engine.arena_leaderboard` |

---

# Quick CLI Reference

```bash
# Partition and map a task onto skills, then execute it
skillgenie plan "plan a software project"
skillgenie plan-execute "plan a software project"

# Validate a skill (READMEY / NEEDS_WORK / INVALID)
skillgenie validate <skill-id>

# Remediate a drifting skill; --force allows retrain/deprecate
skillgenie remediate <skill-id> --mode auto

# Discover gaps / novelty / redundancy across the registry
skillgenie gaps

# Export a skill to an external ecosystem
skillgenie export <skill-id> --format bundle --output ./exports

# Provenance and explainability dossier
skillgenie provenance <skill-id>

# Head-to-head battles and ELO rankings
skillgenie arena battle "research a topic" --skill-a <id> --skill-b <id> --rounds 5
skillgenie arena rank
```

Each section below describes the feature in detail.

---

# 1. Compositional Planning

The `TaskDecomposer` splits a composite task using separators
(`"\n"`, `" and "`, `" then "`, `","`). The `CompositePlanner` then scores every
candidate skill against each sub-task (token overlap + category + status) and
produces a plan:

- `planner_skill_id` — the composite skill used (created on demand)
- `sub_tasks` — ordered sub-tasks
- `steps` — each with `task`, `skill_id`, `skill_name`, `score`, `confidence`
- `framework: "composite"` with `metadata.composite = true`

See also: **[[Skill Planning]]**.

# 2. Learned Ranking

`LearnedRanker` augments classic recommendations with an outcome-driven fit:

- `fit` — rank from a dot-product fit over outcome history.
- `bandit` — Thompson-style success pull `(successes + 1) / (total + 2)` with a
  0.5 prior.
- `recency` — decay factor `exp(-days / 30)`.
- `latency` — the health engine's latency score.

`recommend` and `recommend_similar` re-rank candidates and attach `learned_score`
and `context`. Ranking modes: `classic` (no re-rank), `fit`, `bandit`,
`learned` (weights without classic relevance), `hybrid` (everything).

# 3. Validation Harness

`SkillValidator` grades a skill across:

- lifecycle progression (reaching `PUBLISHED`)
- enough outcomes and executions
- health from the health engine
- documentation and description quality
- workflow integrity (valid steps, tools)

Each check is `PASS` / `WARN` / `FAIL`. Verdicts: `INVALID` (any FAIL),
`READY` (score ≥ 0.9), else `NEEDS_WORK`. The result includes `readiness_score`
and a suggested next action.

# 4. Drift Remediation

`SkillRemediator` inspects a skill's state and health and applies safe actions:

- `flag_review` — mark `review_required` (non-HEALTHY skills).
- `suppress_recommendations` — set `suppress` so the skill stops being
  recommended (AT_RISK / FAILING skills).
- `retrain` / `deprecate` — available but `--force`-only (higher risk).

Every remediation emits an audit event (`REMEDIATE`). Mode `auto` applies only
reversible low-risk actions; mode `review` surfaces the decided actions.

See also: **[[Feedback & Drift]]**.

# 5. Gap Discovery

`SkillGapAnalyzer` reports:

- `category_coverage` — skills vs. categories seen in traces.
- `low_coverage_categories` — categories with fewer skills than expected.
- `tool_gaps` — tools used in recent traces but absent from the registry.
- `novelty_opportunities` — trace tasks whose token profile overlaps little
  with existing skills (potential new skills).
- `redundancy` — categories with unusually high skill counts.

# 6. Marketplace & Exports

`MarketplaceIndex` maintains `marketplace.index.json` (slug, name, category,
version, sha256 digest, format). Exports:

| Format | File | Purpose |
|--------|------|---------|
| `claude` | `{slug}.claude.md` | Claude-style markdown skill |
| `openai` | `{slug}.openai.json` | OpenAI function / assistant tool |
| `bundle` | `{slug}.bundle.json` | Versioned portable bundle |
| `mcp` | `{slug}.mcp.json` | Standalone MCP tool definition |

Export via CLI, API (`GET /api/v1/export/{skill_id}?format=&directory=`) or
`engine.export_skill`.

# 7. Provenance

`SkillProvenance` rebuilds a skill dossier:

- `origin` — source traces (resolved via `created_from`).
- `attribution` — full audit trail.
- `outcomes` — success/failure aggregate.
- `explainability` — narrative, `confidence_reason`, `quality_reason`.

Useful for trust, compliance and debugging why a skill was recommended.

# 8. SkillGenie Arena

`ArenaAgent` simulates a skill executing steps under failure stress:

- deterministic seeded RNG per match
- tool failures injected at `failure_rate`
- recovery only when a tool is marked `fallback: true` or `replaces` the failed
  tool

`SkillGenieArena.battle(...)` runs several rounds, scores each skill on
`success rate (60%)`, `efficiency (20%)` and `resilience (20%)`, updates ELO
ratings (K = 32, base 1200) and persists a leaderboard to
`arena.leaderboard_path`.

```python
from skillgenie import SkillGenie

engine = SkillGenie(config_file="config/config.json")

result = engine.arena_battle(
    task="research a topic",
    skill_a=<skill-a-uuid>,
    skill_b=<skill-b-uuid>,
    rounds=5,
    failure_rate=0.3,
)
print(result["winner"], result["elo"])
```

---

# Related Pages

- [[CLI]]
- [[REST API & Dashboards]]
- [[Configuration]]
- [[Architecture]]
- [[Best Practices]]

---

**Previous:** [[Skill Health]]

**Next:** [[Best Practices]]