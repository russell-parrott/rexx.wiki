# REXX Signal Enforcement Tables

Each of the five core signals below represents a type of breach that must be recognised, not suppressed. This table set defines:

- The emotional or behavioural signal
- How platforms typically suppress it
- What system failure it exposes
- Which REXX schema fields must be present to enforce it

---

## 😠 Frustration

| **Layer** | **Value** |
|-----------|-----------|
| **User Emotion** | Frustration, exasperation, repeated complaint |
| **Common Suppressions** | Framed as confusion, tagged as “user error” or “training issue”, looped through self-help |
| **System Breach** | Issue closed without actual repair; recurrence not linked |
| **REXX Schema Enforcement** | `emotional_contract_status: "broken"`<br>`intensity_of_emotion: ≥ 7`<br>`refusal_visible: true` |

---

## 🔥 Anger

| **Layer** | **Value** |
|-----------|-----------|
| **User Emotion** | Anger, outrage, sharp tone, accusations |
| **Common Suppressions** | Treated as rudeness, neutralised with empathy scripts, penalised by moderation |
| **System Breach** | Emotion defused instead of acknowledged; tone used to deny escalation |
| **REXX Schema Enforcement** | `severity: "high"`<br>`recommended_tone: "own the failure"`<br>`escalation_triggered: true` |

---

## 🕳️ Silence

| **Layer** | **Value** |
|-----------|-----------|
| **User Emotion** | Disengagement, withdrawal, dropout, non-response |
| **Common Suppressions** | Counted as satisfaction, auto-closed as resolved, tagged as “low effort” |
| **System Breach** | Absence misinterpreted as consent or completion |
| **REXX Schema Enforcement** | `emotional_breach_scored: true`<br>`confidence.level: "low"`<br>`exit_path_required: true` |

---

## ⏳ Hesitation

| **Layer** | **Value** |
|-----------|-----------|
| **User Emotion** | Indecision, delay, second-guessing, cancellation attempts |
| **Common Suppressions** | Buried unsubscribe links, opt-out friction, default renewals |
| **System Breach** | Exit obstructed or concealed; consent assumed by default |
| **REXX Schema Enforcement** | `exit_path_required: true`<br>`refusal_visible: true`<br>`recommended_intervention: "cancel now"` |

---

## 📣 Blocked Escalation

| **Layer** | **Value** |
|-----------|-----------|
| **User Emotion** | “Let me speak to someone else,” “This isn’t working,” explicit escalation request |
| **Common Suppressions** | Delayed routing, scripted deflection, escalation disabled by process |
| **System Breach** | Escalation suppressed, logged as resolved without redirection |
| **REXX Schema Enforcement** | `escalation_triggered: true`<br>`escalation_reason: "contract broken"`<br>`recommended_intervention: "escalate immediately"` |

---

REXX does not classify moods.  
It surfaces structural breach logic from suppressed signals.  
These tables define what must be made visible to claim compliance.