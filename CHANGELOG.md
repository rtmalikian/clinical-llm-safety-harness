# Changelog

## v0.1.0 — first tagged release

First public release of the Clinical LLM Safety Harness: an evaluation
layer that sits between a clinical LLM and its users.

- Atomic clinical-claim extraction with citation parsing
- Claim verification against source documents (supported / contradicted /
  unverifiable), including dosage-range and negation handling
- Citation enforcement: missing and dangling citation detection
- Clinical severity triage (critical → low) with P0 auto-escalation
- Safeguarding escalation for self-harm, harm to others, and abuse/neglect
  signals, including multi-turn split signals; never auto-pass
- Human-in-the-loop review queue (approve / reject / escalate with notes)
- Tamper-evident SHA-256 hash-chained audit ledger with verification endpoint
- PHI/PII scan-and-redact gate (kinds and counts recorded, never values)
- Optional API-key auth, rate limiting, request size limits, security headers
- Red-team trap library for regression testing
- 39 tests covering pipeline and security behavior
- Static live demo: https://rtmalikian.github.io/clinical-llm-safety-harness/

Known limits and the roadmap (FHIR adapters, production de-identification,
reviewer RBAC/SSO, per-actor audit identity, multilingual safeguarding,
eval dashboard, P0 alerting) are tracked in GitHub issues.
