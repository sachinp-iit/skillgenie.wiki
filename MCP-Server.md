# MCP Server

> **Previous:** [[REST API & Dashboards]]
>
> **Next:** [[Recording Hooks]]

SkillGenie exposes its skill registry to any **Model Context Protocol (MCP)**-
compatible client (Claude Desktop, VS Code Copilot, IDEs, custom agents) via a
built-in MCP server.

---

# Start the Server

```bash
skillgenie mcp --host 127.0.0.1 --port 3100
```

The server speaks MCP over **stdio** and is fully self-contained — no separate
host process is required.

---

# Available Tools

| Tool | Description |
|------|-------------|
| `skillgenie_search` | Search the registry for skills matching a task query |
| `skillgenie_list` | List skills, optionally filtered by status |
| `skillgenie_recommend` | Recommend skills for a task query |
| `skillgenie_learn` | Learn a new skill from a trace |
| `skillgenie_export` | Export a skill as a standalone tool definition |
| `skillgenie_health` | Get an explainable health breakdown for a skill |

---

# Using the Server Programmatically

```python
from skillgenie.mcp.server import SkillGenieMCPServer

server = SkillGenieMCPServer(config_file="config/config.json")

# Discover available tools
tools = server.tools

# Call a tool
result = server.handle(
    "skillgenie_search",
    {"query": "search the web for product reviews", "top_k": 5},
)
```

Errors are returned as MCP error objects:

```json
{
  "error": {
    "code": -32000,
    "message": "Skill '00000000-...' not found."
  }
}
```

---

# Skill Export

Any skill can be exported as a **standalone tool definition** that is portable
to other tool ecosystems (OpenAI function call, MCP, etc.):

Via CLI:

```bash
skillgenie export <skill-id>
```

Via API:

```bash
curl http://localhost:8000/api/v1/export/<skill-id>
```

Via Python:

```python
from skillgenie.mcp.server import SkillGenieMCPServer

server = SkillGenieMCPServer(config_file="config/config.json")
tool_definition = server._export({"skill_id": "<skill-uuid>"})
print(tool_definition)
```

An exported definition contains the skill slug, description, input schema, and a
`skillgenie` envelope with version, status, confidence, quality, health,
workflow and tool metadata.

---

# Configuration

MCP server settings live in the `mcp` configuration section:

```json
{
    "mcp": {
        "enabled": true,
        "host": "127.0.0.1",
        "port": 3100
    }
}
```

---

# Related Pages

- [[CLI]]
- [[REST API & Dashboards]]
- [[Recording Hooks]]
- [[Architecture]]

---

**Previous:** [[REST API & Dashboards]]

**Next:** [[Recording Hooks]]