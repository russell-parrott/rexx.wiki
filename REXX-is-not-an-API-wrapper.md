# REXX v1.0 — Integration Rules

REXX is not an API wrapper.

It is a **structural protocol**. To integrate REXX is to submit to its rules.

---

## 🧱 Integration Principles

- **Stateless:** Requires only a single message input.
- **Schema-first:** All outputs conform to strict JSON format.
- **Non-negotiable:** No custom fields. No softening. No improvisation.
- **Enforceable (licensed mode):** Fingerprint + cryptographic signature must be present.

---

## 🔌 Minimum Input

- `message` — customer message (text, transcript, email, etc.)

**Optional metadata:**
- `channel` — source of input (e.g. chat, email)
- `timestamp` — message time
- `language` — language of input (e.g. `en`, `fr`)

---

## 🟢 Compatible With

| Tool | Mode |
|------|------|
| LLMs (Claude, GPT-4, Gemini, Mistral) | Schema-bound prompt execution |
| Platforms (Zendesk, Intercom, Salesforce) | Webhook, triage, or assist layer |
| Bots / Routing Logic | Use REXX output to steer live vs auto |
| Agent Assist / Escalation Tools | Trigger breach alerts + tone guidance |

---

## 🔴 Structurally Prohibited

- Improvised empathy (e.g. “I understand how you feel”)
- Hallucinated fields (e.g. `emotion_score`, `user_state`)
- Response softeners or post-processing of breach flags
- Model override of `recommended_intervention`

---

## ⚠️ If You Deviate

> The output is no longer verifiable.  
> The system is no longer compliant.  
> Breach will be simulated, not surfaced.

REXX is not a framework.  
It is a **refusal engine**.  
It cannot be rebranded.