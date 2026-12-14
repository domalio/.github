# Security and privacy policy

Applies to every domalio project, existing and future. Owner decision, 2026-12-15.
A project that deviates records the reason as a decision; silence means this policy holds.

## Principles
1. **Security first, by design.** Where goals conflict, security wins, also over convenience and deadlines. It is an acceptance criterion of every feature, not later hardening.
2. **Privacy by design** (GDPR Art. 25). Only the data that is needed, private by default; access, export and erasure from the start.
3. **Think big from the start.** User and role concept, several households per instance, a person in several households.
4. **Neutral integrations.** External systems are reached through an interface with one adapter each, are replaceable, and may be connected several times.
5. **Every instance counts as shared.** The operator decides who uses it; isolation is the same either way.

## Minimum rules
- A threat model before the first code; it grows with the project.
- Safe defaults: sharing and outbound connections are off until turned on.
- Deny unless allowed, checked in the application and in the database (row-level security).
- The application's database role cannot change the schema or bypass row-level security; queries are parameterised.
- Sensitive fields and all credentials are encrypted in the application; the master key is kept apart from backups.
- Connections to other systems get the least rights they need; addresses entered by users are guarded against SSRF.
- Files from outside are untrusted: size limits, isolated parsing. Their text is never an instruction to an AI.
- AI features can be switched off; nothing leaves the instance without consent.
- No real personal data in repositories or test data.
- Hardened containers, encrypted backups with tested restore.
- Secret and dependency scanning in CI; every change is reviewed by someone who did not write it.
- An independent security review before a public release.

## Say what is protected against whom
Documentation and privacy notice state plainly what each measure covers, including the limit towards the operator:
without end-to-end encryption, whoever administers the running server can read the data.

## Where people or assets are represented by others
Plan trusted person, power of attorney and trusteeship where the product needs them. Access exists only if the owner set it up beforehand, is logged and visible to the owner.
