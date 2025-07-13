<h1>REXX Licensing Rules</h1>

REXX is not a free tool. It is a structural enforcement protocol.

The code is open. The schema is published.

But only licensed systems may claim compliance.

---

<h2>🧾 Free Tier</h2>

Can:

* Run all logic

* Generate schema-valid outputs

* Use for internal audits

Cannot:

* Use REXX seal

* Output verifiable fingerprints

* Claim legal, regulatory, or public-facing trust

Structural Warning:

All free outputs are tagged:

`"license_valid": false`

---

<h2>✅ Licensed Tier</h2>

Can:

* Attach REXX Compliance Seal

* Output cryptographically signed session_signature

* Use in formal trust claims (e.g., GDPR, FTC, UK Consumer Duty)

* Access audit templates and breach response logic

Requirement:

Output must contain:

`"license_valid": true,`

`"rexx_license_id": "...",`

`"session_signature": "..."`

--- 

<h2>🏢 Enterprise Tier</h2>

All Licensed Tier rights, plus:

* Custom schema extensions

* SIEM/SOC feed integration

* Branded licence ID

* Private verification endpoints

---

<h2>🔐 Core Principle</h2>

No licence = no proof.

Anyone may use the schema.

Only licensed systems may prove trust.