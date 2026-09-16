# Governance

> **Previous:** [[Feedback & Drift]]
>
> **Next:** [[Best Practices]]

SkillGenie ships enterprise-grade governance: **privacy redaction**, **data
residency controls**, an **encrypted secret vault**, and a single
**compliance report** covering everything.

---

# Privacy

The `PrivacyGovernor` automatically redacts PII from trace payloads before they
reach logs or telemetry:

- Email addresses
- Phone numbers
- Credit card numbers
- IP addresses

```python
from skillgenie.governance.privacy import PrivacyGovernor

privacy = PrivacyGovernor(config)

redacted = privacy.redact("contact sachin@example.com now")
# -> "contact EMAIL_REDACTED now"

redacted = privacy.redact({"api_key": "sk-live-123", "name": "ok"})
# -> {"api_key": "[REDACTED]", "name": "ok"}
```

You can also inspect how many PII instances a payload contains:

```python
privacy.inspect("email me at a@b.com, call +44 20 1234 5678")
# -> {"email": 1, "phone": 1}
```

---

# Data Residency

Data residency rules control whether third-party embedding/LLM providers are
allowed to see your data:

```json
{
    "governance": {
        "privacy": {
            "telemetry_enabled": true,
            "data_residency": "self-hosted",
            "redact_pii": true
        }
    }
}
```

`self-hosted` and `local` residency are allowed; `global` third-party providers
are blocked.

---

# Secret Vault

Store API keys and credentials without committing them to source control:

```json
{
    "governance": {
        "vault": {
            "path": "config/secrets",
            "key_env": "VAULT_KEY"
        }
    }
}
```

## Backends

| Backend | When used |
|---------|-----------|
| OS keyring | Available and working (e.g. `keyring` installed) |
| Encrypted file | `VAULT_KEY` is set (XOR-encrypted) |
| Plain local file | Fallback when neither is available |

## Usage

```python
engine.governance.vault.set("openrouter", "sk-abc")
engine.governance.vault.get("openrouter")
engine.governance.vault.list_names()
engine.governance.vault.delete("openrouter")
```

Via CLI:

```bash
skillgenie governance --set-secret api_key sk-live-...
skillgenie governance
```

---

# Compliance Report

A single summary covers telemetry, residency and vault state:

```python
print(engine.governance_report())
```

Via API: `GET /api/v1/monitor/governance`.

---

# The Engine Convenience Methods

```python
engine.redact("user@example.com")          # PrivacyGovernor.redact
engine.governance_report()                 # GovernanceManager.report
engine.governance.vault.set("k", "v")      # SecretVault.set
```

---

# The Governance Manager

Use `GovernanceManager` directly for a single consolidated report:

```python
from skillgenie.governance.manager import GovernanceManager

manager = GovernanceManager(config)
report = manager.report()
```

---

# Related Pages

- [[CLI]]
- [[REST API & Dashboards]]
- [[Feedback & Drift]]
- [[Best Practices]]
- [[Configuration]]

---

**Previous:** [[Feedback & Drift]]

**Next:** [[Best Practices]]