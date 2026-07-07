# Installation

This guide explains how to install SkillGenie from source, configure all prerequisites, verify the installation, and troubleshoot common installation issues.

Estimated time: **10–15 minutes**

---

# System Requirements

SkillGenie requires the following software.

| Component | Minimum Version |
|-----------|-----------------|
| Python | 3.11+ |
| PostgreSQL | 15+ |
| pgvector | Latest |
| Git | Latest |

Recommended Operating Systems:

- Windows 11
- Ubuntu 22.04+
- macOS 14+

---

# Clone the Repository

Clone the SkillGenie repository.

```bash
git clone git@github.com:sachinp-iit/skillgenie.git

cd skillgenie
```

---

# Create a Virtual Environment

Create a Python virtual environment.

```bash
python -m venv .venv
```

Activate it.

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

---

# Upgrade pip

Upgrade pip before installing dependencies.

```bash
python -m pip install --upgrade pip
```

---

# Install Dependencies

Install all required packages.

```bash
pip install -r requirements.txt
```

---

# Install SkillGenie

Install the library in editable mode.

```bash
pip install -e .
```

Editable mode allows you to modify the source code without reinstalling the package after every change.

---

# Verify Installation

Verify that SkillGenie is installed correctly.

```python
import skillgenie

print(skillgenie.__version__)
```

Expected output:

```text
0.1.0
```

---

# Install PostgreSQL

Install PostgreSQL from the official website.

https://www.postgresql.org/download/

Verify the installation.

```bash
psql --version
```

Example:

```text
psql (PostgreSQL) 16.2
```

---

# Enable pgvector

Connect to PostgreSQL.

```sql
CREATE DATABASE skillgenie;

\c skillgenie

CREATE EXTENSION vector;
```

Verify:

```sql
SELECT extname
FROM pg_extension;
```

Expected output:

```text
vector
```

---

# Configure Environment Variables

Create a `.env` file.

Example:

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

# Verify Database Connection

Run:

```python
from skillgenie import SkillGenie

sg = SkillGenie()

print("Database connected successfully.")
```

---

# Install Development Dependencies

For contributors:

```bash
pip install mypy

pip install pytest

pip install black

pip install isort

pip install ruff
```

---

# Verify Type Checking

```bash
python -m mypy .
```

Expected output:

```text
Success: no issues found.
```

---

# Verify Unit Tests

```bash
pytest
```

---

# Common Installation Errors

## ModuleNotFoundError

Install the project again.

```bash
pip install -e .
```

---

## PostgreSQL Connection Error

Verify:

- PostgreSQL service is running.
- Username and password are correct.
- Database exists.
- Firewall is not blocking the connection.

---

## pgvector Not Installed

Run:

```sql
CREATE EXTENSION vector;
```

---

## Configuration File Not Found

Verify:

```text
config/config.json
```

exists.

---

## Editable Installation Failed

Upgrade pip and setuptools.

```bash
python -m pip install --upgrade pip setuptools wheel
```

Then reinstall.

```bash
pip install -e .
```

---

## Type Checking Errors

Delete the mypy cache.

```bash
rm -rf .mypy_cache
```

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .mypy_cache
```

Run again.

```bash
python -m mypy .
```

---

# Next Page

Continue with:

**Configuration**