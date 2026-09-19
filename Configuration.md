# Configuration

> **Previous:** [[Installation]]
>
> **Next:** [[Quick Start]]

This guide explains how to configure SkillGenie for development and production environments.

SkillGenie supports configuration through JSON files and environment variables, allowing you to manage settings securely across different deployment environments.

---

# Table of Contents

- [Configuration Overview](#configuration-overview)
- [Configuration Hierarchy](#configuration-hierarchy)
- [Configuration File](#configuration-file)
- [Environment Variables](#environment-variables)
- [Database Configuration](#database-configuration)
- [Embedding Configuration](#embedding-configuration)
- [Learning Configuration](#learning-configuration)
- [Logging Configuration](#logging-configuration)
- [Production Configuration](#production-configuration)
- [Development Configuration](#development-configuration)
- [Configuration Validation](#configuration-validation)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

# Configuration Overview

SkillGenie separates application configuration from source code.

Configuration can be supplied through:

- JSON configuration files
- Environment variables

This approach allows the same application code to run across development, testing, staging, and production environments without modification.

---

# Configuration Hierarchy

When multiple configuration sources define the same value, SkillGenie uses the following precedence.

```text
Environment Variables
        │
        ▼
config.json
        │
        ▼
Default Values
```

Environment variables always override values defined in the configuration file.

---

# Configuration File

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
    },

    "logging": {
        "level": "INFO"
    }
}
```

---

# Environment Variables

Sensitive information should be stored in environment variables.

Example:

```text
OPENAI_API_KEY=your_openai_api_key

OPENROUTER_API_KEY=your_openrouter_api_key

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=skillgenie
DATABASE_USER=postgres
DATABASE_PASSWORD=password
```

---

# Database Configuration

Database settings control how SkillGenie connects to PostgreSQL.

Example:

```json
{
    "database": {
        "host": "localhost",
        "port": 5432,
        "database": "skillgenie",
        "username": "postgres",
        "password": "password"
    }
}
```

| Property | Description |
|----------|-------------|
| host | PostgreSQL server hostname |
| port | PostgreSQL server port |
| database | Database name |
| username | Database username |
| password | Database password |

---

# Embedding Configuration

Embedding models are used for semantic similarity and skill recommendation.

Example:

```json
{
    "embedding": {
        "provider": "openai",
        "model": "text-embedding-3-small"
    }
}
```

Future providers may include:

- OpenAI
- Azure OpenAI
- Ollama
- Hugging Face
- Voyage AI

---

# Learning Configuration

Learning settings control automatic skill generation.

Example:

```json
{
    "learning": {
        "auto_publish": false,
        "minimum_confidence": 0.80,
        "duplicate_threshold": 0.90
    }
}
```

| Setting | Description |
|----------|-------------|
| auto_publish | Automatically publish approved skills |
| minimum_confidence | Minimum confidence required |
| duplicate_threshold | Duplicate detection threshold |

---

# Logging Configuration

Configure application logging.

```json
{
    "logging": {
        "level": "INFO"
    }
}
```

Supported log levels:

- DEBUG
- INFO
- WARNING
- ERROR
- CRITICAL

---

# Learned Ranking Configuration

Re-ranking of recommended skills is controlled by the `ranking` section.

```json
{
    "ranking": {
        "mode": "hybrid",
        "fit_weight": 0.50,
        "bandit_weight": 0.20,
        "recency_weight": 0.15,
        "latency_weight": 0.15
    }
}
```

| Setting | Description |
|---------|-------------|
| mode | `classic` / `fit` / `bandit` / `learned` / `hybrid` |
| fit_weight | Weight of the outcome-fit rank in `learned`/`hybrid` modes |
| bandit_weight | Weight of the bandit (success-pull) rank |
| recency_weight | Weight of outcome recency (`exp(-days/30)`) |
| latency_weight | Weight of the latency health score |

Values can also be adjusted at runtime:

```python
engine.config.set("ranking.mode", "bandit")
```

---

# Arena Configuration

```json
{
    "arena": {
        "leaderboard_path": "arena.leaderboard.json"
    }
}
```

| Setting | Description |
|---------|-------------|
| leaderboard_path | Where ELO ratings and battle counts are persisted |

---

# Development Configuration

Example configuration for local development.

```json
{
    "database": {
        "host": "localhost",
        "port": 5432,
        "database": "skillgenie_dev",
        "username": "postgres",
        "password": "password"
    },

    "logging": {
        "level": "DEBUG"
    },

    "learning": {
        "auto_publish": false
    }
}
```

---

# Production Configuration

Example production configuration.

```json
{
    "database": {
        "host": "db.internal",
        "port": 5432,
        "database": "skillgenie",
        "username": "skillgenie"
    },

    "logging": {
        "level": "WARNING"
    },

    "learning": {
        "auto_publish": true,
        "minimum_confidence": 0.95
    }
}
```

Database passwords and API keys should always be supplied through environment variables.

---

# Configuration Validation

SkillGenie validates configuration during startup.

Example:

```python
from skillgenie import SkillGenie

sg = SkillGenie(
    config_file="config/config.json"
)
```

If a required configuration is missing or invalid, SkillGenie raises a descriptive exception before initialization completes.

---

# Best Practices

- Store secrets in environment variables.
- Use different configuration files for development and production.
- Enable DEBUG logging only during development.
- Use strong PostgreSQL credentials.
- Never commit API keys or passwords to source control.
- Keep configuration under version control, excluding secrets.

---

# Troubleshooting

## Configuration file not found

Verify the file exists.

```text
config/config.json
```

---

## Database connection failed

Verify:

- PostgreSQL is running.
- Credentials are correct.
- Database exists.
- Firewall allows the connection.

---

## API key not found

Verify the required environment variable is defined.

Example:

```text
OPENAI_API_KEY
```

---

## Invalid configuration

Check the JSON syntax.

Example:

```bash
python -m json.tool config/config.json
```

---

# Related Pages

- [[Getting Started]]
- [[Installation]]
- [[Quick Start]]
- [[Project Structure]]
- [[Troubleshooting]]

---

**Previous:** [[Installation]]

**Next:** [[Quick Start]]