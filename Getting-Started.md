# Getting Started

Welcome to SkillGenie!

This guide walks you through installing SkillGenie, configuring it, initializing the library, and generating your first reusable skill.

Estimated time: **10 minutes**

---

# Prerequisites

Before installing SkillGenie, ensure you have the following installed:

- Python 3.11 or later
- PostgreSQL 15+
- pgvector extension
- Git

Recommended:

- Visual Studio Code
- Docker Desktop
- pgAdmin

---

# Installation

Clone the repository.

```bash
git clone git@github.com:sachinp-iit/skillgenie.git

cd skillgenie
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate the environment.

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Install SkillGenie.

```bash
pip install -e .
```

Verify installation.

```bash
python
```

```python
import skillgenie

print(skillgenie.__version__)
```

---

# Configure PostgreSQL

Create a PostgreSQL database.

Example:

```sql
CREATE DATABASE skillgenie;
```

Enable pgvector.

```sql
CREATE EXTENSION vector;
```

---

# Configure SkillGenie

Create a configuration directory.

```text
config/
```

Create a configuration file.

```text
config/config.json
```

Example:

```json
{
    "database": {
        "host": "localhost",
        "port": 5432,
        "database": "skillgenie",
        "username": "postgres",
        "password": "password"
    },

    "embedding": {
        "provider": "openai",
        "model": "text-embedding-3-small"
    },

    "learning": {
        "auto_publish": false,
        "minimum_confidence": 0.80
    }
}
```

---

# Environment Variables

Create a `.env` file.

```text
OPENROUTER_API_KEY=your_api_key

OPENAI_API_KEY=your_api_key

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=skillgenie
DATABASE_USER=postgres
DATABASE_PASSWORD=password
```

---

# Initialize SkillGenie

```python
from skillgenie import SkillGenie

skillgenie = SkillGenie(
    config_file="config/config.json"
)
```

---

# Learn Your First Skill

Suppose your AI framework produces an execution trace.

```python
trace = {
    "framework": "langgraph",
    "task": "Summarize AI News",

    "input": {
        "topic": "Artificial Intelligence"
    },

    "output": {
        "summary": "..."
    },

    "steps": [],

    "tools": [],

    "prompts": []
}
```

Learn from the trace.

```python
skill = skillgenie.learn(trace)
```

SkillGenie will automatically:

1. Parse the trace
2. Extract workflow
3. Extract tools
4. Extract prompts
5. Extract inputs and outputs
6. Generate a candidate skill
7. Evaluate the skill
8. Detect duplicates
9. Store the skill

---

# Recommend Skills

Later, when solving another task:

```python
skills = skillgenie.recommend(
    "Summarize latest AI research"
)
```

Example:

```python
for skill in skills:

    print(skill.name)
```

---

# Skill Lifecycle

Every learned skill passes through several stages.

```text
Execution Trace

        │

        ▼

Candidate Skill

        │

        ▼

Evaluation

        │

        ▼

Duplicate Detection

        │

        ▼

Approval

        │

        ▼

Published Skill

        │

        ▼

Recommendation Engine
```

---

# Verify Installation

You can verify everything is working.

```python
from skillgenie import SkillGenie

sg = SkillGenie()

print("SkillGenie initialized successfully.")
```

---

# Common Installation Problems

## PostgreSQL Connection Failed

Verify:

- PostgreSQL is running.
- Credentials are correct.
- Database exists.

---

## pgvector Missing

Install the extension.

```sql
CREATE EXTENSION vector;
```

---

## Module Not Found

Install the package again.

```bash
pip install -e .
```

---

## Configuration Not Found

Verify:

```text
config/config.json
```

exists.

---

# Next Steps

Continue with the following pages:

- Installation
- Configuration
- Project Structure
- Core Concepts
- Architecture
- Using SkillGenie with LangGraph

Once completed, you'll be ready to integrate SkillGenie into your first AI agent.