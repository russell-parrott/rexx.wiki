REXX verification confirms that an output is:

* Structurally compliant

* Cryptographically signed

* Licence-bound

* Traceable without ambiguity

---

<h2>🧪 What Makes an Output “Verifiable”</h2>

A valid REXX output must include:

`"rexx_license_id": "ORG-XXXX",`

`"session_fingerprint": "ABC1-DEF2-GHI3",`

`"session_signature": "a1b2c3d4e5..."`

rexx_license_id confirms system licence.

session_fingerprint uniquely identifies interaction.

session_signature proves the output was signed, not fabricated

---

<h2>🔗 Public Verification</h2>

Licensed outputs may be published (hashed) in the /verify/ folder.

Each session is stored as a .json file named using SHA-256:

Example:

`C7X9-W8G4-TR2L → 2484975c81eb84... (SHA-256) `

`Stored at: /verify/2484975c81eb84....json`

Verification URL becomes:

* https://github.com/russell-parrott/rexx/blob/main/verify/[hash].json

This proves:

* The session exists

* The breach was acknowledged

* No tampering occurred

--- 

<h2>🔒 Selective Disclosure</h2>

Not every session is published.

Only those used in legal, regulatory, or public trust contexts appear in /verify/.

All others remain internally traceable and cryptographically secure—but private.

---

<h2>🛡️ Anti-Tampering Protection</h2>

Fake or altered outputs will:

* Fail HMAC signature verification

* Return license_valid: false

* Lack verifiable fingerprint match

---

📄 For Full Policy See:
* [VERIFICATION_POLICY.md](https://github.com/russell-parrott/rexx/blob/main/VERIFICATION_POLICY.md)