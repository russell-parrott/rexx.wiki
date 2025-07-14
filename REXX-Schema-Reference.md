# REXX v1.0 — Full Schema Reference

This document defines the **operational output schema** for REXX. It reflects the simplified, signal-first structure used in live deployment.

This is not a compliance theatre checklist. Every field listed here is operational. If it doesn’t drive a consequence, it doesn’t belong.

---

## 📦 Output Envelope

```json
{
  "success": true,
  "data": { ...fields below... }
}
```

---

## 🔍 Core Breach Signal (REQUIRED)

| Field | Type | Description |
|-------|------|-------------|
| `emotion` | string | Primary emotional signal detected |
| `intensity_of_emotion` | integer (1–10) | Strength of emotional signal |
| `severity` | string | `low`, `moderate`, or `high` — breach impact level |
| `churn_risk_score` | integer (0–10) | Likelihood of disengagement or dropout |
| `profanity_flag` | boolean | Was profane/abusive language present? |

---

## ⚠️ Escalation Logic (REQUIRED)

| Field | Type | Description |
|-------|------|-------------|
| `escalate` | boolean | Should this message be structurally escalated? |
| `escalation_reason` | string | Plaintext explanation of the escalation trigger |

---

## 🧭 Intervention & Tone Guidance (REQUIRED)

| Field | Type | Description |
|-------|------|-------------|
| `recommended_intervention` | string | What the system must do now |
| `recommended_tone` | string | How to say it — blunt, structural tone guidance |

---

## ❌ Removed from v1.0 Live Schema

The following have been deprecated or moved to experimental use:

- `rexx_license_id`
- `session_fingerprint`
- `session_signature`
- `compliance_vector`
- `tone_inferred_bridge_reply`
- `summary`

These fields may still be used in enterprise/governance forks, but they are **not required** for base REXX operation. If escalation is ignored, breach is already proven.

---

## 🧾 Interpretation Logic (Internal)

> Models must respect the output format. No hallucinated fields. No soft tone injection.

If `escalate: true` and `recommended_intervention` is ignored, **containment is confirmed**.

REXX does not advise. It declares.

---

**This schema is complete. Anything added is simulation. Anything removed is evasion.**
