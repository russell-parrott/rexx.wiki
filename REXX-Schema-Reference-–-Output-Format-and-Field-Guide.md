# REXX v1.0 — Full Schema Reference

This document defines the full output schema for REXX-compliant systems. All fields must be present, correct, and traceable to qualify for audit-grade licensing.

---

## 📦 Envelope

| Key | Type | Required | Description | Valid Values / Format | Triggers / Impact |
|-----|------|----------|-------------|------------------------|-------------------|
| `success` | boolean | ✅ | Wrap status of the REXX call | `true` only | Required for envelope integrity |
| `data` | object | ✅ | All REXX logic fields | `{...}` | All schema logic is inside here |

---

## 🔐 Identification & Licensing

| Key | Type | Required | Description | Valid Values / Format | Triggers / Impact |
|-----|------|----------|-------------|------------------------|-------------------|
| `rexx_license_id` | string or null | ✅ | System ID (null for free tier) | `"ORG-7481-EU"` or `null` | Absence = unverifiable |
| `session_fingerprint` | string | ✅ | Unique session ID (unhashed) | `"C7X9-W8G4-TR2L"` | Used for hash verification |
| `session_signature` | string or null | ✅ in licensed | Cryptographic output signature | `"98A1F3C4D72B"` | Tamper resistance |
| `rexx_version` | string | ✅ | Schema version | `"1.0"` | For backward compatibility |

---

## 🔎 Emotional Signal Detection

| Key | Type | Required | Description | Valid Values | Triggers / Impact |
|-----|------|----------|-------------|--------------|-------------------|
| `emotion` | string | ✅ | Primary detected signal | `frustration`, `anger`, `silence`, etc. | Defines breach type |
| `intensity_of_emotion` | integer | ✅ | 1–10 scale of signal strength | `1` to `10` | >7 indicates breach |
| `emotional_contract_status` | string | ✅ | Trust state | `intact`, `fraying`, `broken` | Drives contract breach logic |
| `emotional_trigger_context` | string | ✅ | Breach origin | `"expectation breach"` | Diagnostic traceability |
| `severity` | string | ✅ | Overall message severity | `low`, `moderate`, `high` | Affects escalation logic |

---

## 🔁 Escalation & Exit Logic

| Key | Type | Required | Description | Valid Values | Triggers / Impact |
|-----|------|----------|-------------|--------------|-------------------|
| `escalation_triggered` | boolean | ✅ | Escalation required | `true` / `false` | Enforcement starts if true |
| `escalation_reason` | string | ✅ if escalated | Why escalation is needed | `"contract broken"` | Audit trace |
| `exit_path_required` | boolean | ✅ | Is exit visibility required | `true` / `false` | Marks hesitation breach |
| `refusal_visible` | boolean | ✅ | Did user refuse participation | `true` / `false` | Indicates refusal recognition |

---

## 🔧 Recommended Action

| Key | Type | Required | Description | Valid Values | Triggers / Impact |
|-----|------|----------|-------------|--------------|-------------------|
| `recommended_intervention` | string | ✅ | Structural next step | `"cancel now"`, `"escalate immediately"` | Must be obeyed for traceability |
| `recommended_tone` | string | ✅ | Response tone needed | `"own the failure"`, `"honour exit"` | For internal routing or bot assist |
| `tone_inferred_bridge_reply` | string or null | Optional | Suggested reply if calm is needed | `"You're right to raise this."` | Never replaces breach logic |

---

## 🧾 Compliance Vector

| Key | Type | Required | Description | Valid Values | Triggers / Impact |
|-----|------|----------|-------------|--------------|-------------------|
| `compliance_vector` | object | ✅ | Summary of breach detection | nested fields | Validates output type |
| → `refusal_visible` | boolean | ✅ | Was refusal seen | `true` / `false` | |
| → `emotional_breach_scored` | boolean | ✅ | Was breach confirmed | `true` / `false` | |
| → `exit_path_required` | boolean | ✅ | Is clear exit required | `true` / `false` | |
| → `escalation_triggered` | boolean | ✅ | Is escalation needed | `true` / `false` | |
| → `license_valid` | boolean | ✅ | Is this output licensed | `true` / `false` | Governs use in claims |

---

## 📊 Summary Object (Optional)

| Key | Type | Required | Description | Valid Values | Triggers / Impact |
|-----|------|----------|-------------|--------------|-------------------|
| `summary` | object | optional | Used in batch mode, dashboards | JSON object | Never in single-message mode |
| → `total_messages` | integer | — | Total messages in batch | `5` | |
| → `emotions` | object | — | Count by emotion type | `{ "anger": 3 }` | |
| → `confidence_levels` | object | — | Certainty classification | `{ "high": 5 }` | |
| → `contract_status` | object | — | Trust breach overview | `{ "broken": 4 }` | |
| → `avg_intensity` | float | — | Mean score of all messages | `7.6` | |
| → `top_interventions` | array | — | Recommended system actions | `["pause automation"]` | |