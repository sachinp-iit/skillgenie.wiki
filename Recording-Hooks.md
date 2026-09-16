# Recording Hooks

> **Previous:** [[MCP Server]]
>
> **Next:** [[Benchmarks]]

SkillGenie provides first-class **recording hooks** that stream agent context
(workflow, tools, prompts, outputs) into the trace store — the raw material for
skill learning — without forking your agent code.

Recording hooks are opt-in per framework and toggled globally by:

```json
{
    "integrations": {
        "enabled": true
    }
}
```

They reuse the same `BaseRecorder` pipeline, which tags every trace with its
origin framework.

---

# LangGraph

Wrap any LangGraph `StateGraph`/compiled graph so that every `invoke()` is
recorded automatically:

```python
from skillgenie.integrations.langgraph import LangGraphRecorder

graph = LangGraphRecorder(config).wrap(graph)

result = graph.invoke({"query": "..."})
```

Nodes are extracted from the state (`nodes` list) including tool invocations and
their outputs.

Alternatively, record an already-produced state dict:

```python
recorder.after_run({"task": "Crawl a website", "nodes": [...]})
```

---

# CrewAI

Record a crew run after it completes:

```python
from skillgenie.integrations.crewai import CrewAIRecorder

result = crew.kickoff()

CrewAIRecorder(config).after_crew_run(result)
```

Agents and their tool outputs are extracted from the crew output automatically.
A plain string output (e.g. `result.raw`) is also handled.

---

# Custom Frameworks

Decorate any agent function with the `trace` decorator:

```python
from skillgenie.integrations.custom import CustomRecorder

recorder = CustomRecorder(config)

@recorder.trace(task="Fetch stock prices", inspect_result=True)
def run_agent():
    return {"steps": [{"name": "api_call"}], "tools": [{"name": "stocks_api"}]}

run_agent()   # trace persisted automatically
```

You can also use the low-level recorder directly:

```python
from skillgenie.integrations.base import BaseRecorder, record_trace

trace_id = record_trace(
    config,
    trace_repository,
    task="Summarize a document",
    steps=[{"name": "read"}],
    tools=[{"name": "reader"}],
)
```

---

# How Traces Reach the Learner

Every recorded trace is persisted with a `trace_name`, `agent_framework`,
`task_description`, execution status, duration and a nested `trace` payload
(steps, tools, prompts, outputs, input/output samples).

These traces feed straight into:

- `skillgenie learn-all` (CLI)
- `POST /api/v1/learn` and `POST /api/v1/learn/all` (API)
- The SkillGenie Engine `SkillLearner`

See **→ [[Execution Traces]]** and **→ [[Skill Learning]]**.

---

# Related Pages

- [[Using with LangGraph]]
- [[Using with CrewAI]]
- [[Custom Framework Integration]]
- [[MCP Server]]
- [[Benchmarks]]

---

**Previous:** [[MCP Server]]

**Next:** [[Benchmarks]]