# Threat Model Template

> **Instructions:** Copy this template into each agent repository as `docs/threat-model.md` before writing production integrations or LLM prompts. Update it whenever you add a new data source, permission scope, or tool action.

---

## 1. System Overview

- **Agent Name:** `<e.g., Phishing Triage Agent>`
- **Owner:** `<Maintainer / Team>`
- **Version / Date:** `<YYYY-MM-DD>`
- **Business Purpose:** `<One-sentence summary of what SMB problem this agent solves>`
- **Frameworks in Scope:** `<e.g., OWASP LLM Top 10, NIST AI RMF, CIS Controls v8 IG1>`

---

## 2. Assets & Data Classification

| Asset | Description | Sensitivity | Storage / Transit Requirements |
| :--- | :--- | :--- | :--- |
| **API Keys & OAuth Tokens** | SaaS, LLM provider, and webhook credentials | Critical | Secret manager / env vars only; never logged or committed |
| **Tenant Config / Evidence** | M365/Google Workspace settings, policy docs | Confidential | TLS in transit; encrypted at rest; minimal retention |
| **Untrusted External Inputs** | Forwarded emails, vendor questionnaires, web metadata | Untrusted | Treated strictly as data; quarantined from system instructions |
| **Audit Logs & Verdicts** | Agent decisions, timestamps, guardrail events | Internal / Audit | Append-only; PII/secrets redacted before logging |

---

## 3. Trust Boundaries & Data Flow

1. **Untrusted Input Boundary:** `<Describe where external user/attacker-controlled data enters, e.g., forwarded email headers/body or third-party XLSX questionnaire>`
2. **LLM Reasoning Boundary:** `<Describe what context is sent to the model, how system instructions are separated from untrusted data, and what output schema is enforced>`
3. **SaaS / External Action Boundary:** `<Describe what read or write APIs the agent can invoke and whether human approval is enforced>`

---

## 4. Threat Analysis (STRIDE + OWASP Top 10 for LLM Applications)

| ID | Category | Threat Scenario | Impact | Likelihood | Mitigation / Control | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T-01** | Prompt Injection (LLM01) | Attacker embeds hidden instructions in an email body or vendor questionnaire to override verdict or exfiltrate policy text. | High | High | Delimit untrusted input; enforce strict JSON schema validation; disallow tool execution from raw text; strip hidden HTML/CSS. | `<Planned / Implemented>` |
| **T-02** | Sensitive Info Disclosure (LLM06) | Agent leaks internal policy secrets, PII, or credentials into questionnaire responses or logs. | High | Medium | PII/secret redaction pre-prompt; citation-only grounding from approved policy directory; `gitleaks` in CI. | `<Planned / Implemented>` |
| **T-03** | Excessive Agency (LLM08) | Compromised or hallucinating agent modifies tenant settings, deletes emails, or sends external replies autonomously. | Critical | Medium | Read-only OAuth scopes by default; mandatory human-in-the-loop approval for any state-changing or external action. | `<Planned / Implemented>` |
| **T-04** | Insecure Output Handling (LLM02) | Downstream script or dashboard renders unescaped Markdown/HTML or executes commands from LLM output. | High | Medium | Strict Pydantic/JSON Schema typing; HTML escaping in dashboard; no `eval`/shell interpolation of model output. | `<Planned / Implemented>` |
| **T-05** | Privilege Escalation / Spoofing | Over-scoped service principal or unverified webhook caller triggers unauthorized scans or reads. | High | Medium | Least-privilege API scopes; HMAC webhook signature verification; short-lived tokens. | `<Planned / Implemented>` |
| **T-06** | Supply Chain / Dependencies (LLM05) | Malicious PyPI/npm package or compromised model/prompt template introduces backdoor. | Medium | Low | Pinned dependency versions (`requirements.lock` / lockfiles), Dependabot, signed releases. | `<Planned / Implemented>` |
| **T-07** | Denial of Service / Cost Spike (LLM04) | Flood of large attachments or questionnaires exhausts LLM token budget or rate limits. | Medium | Medium | Payload size caps, per-run token/cost budgets, rate limiting, and circuit breakers. | `<Planned / Implemented>` |

---

## 5. Verification & Testing Checklist

- [ ] **Least Privilege Verified:** OAuth/IAM scopes tested with minimum read-only permissions.
- [ ] **Secrets Scan Clean:** `gitleaks` passes across full git history.
- [ ] **Prompt Injection Test Suite:** Tested against adversarial inputs (role overrides, hidden HTML text, tool-call smuggling).
- [ ] **Schema & Fallback Handling:** Malformed LLM outputs fail closed (safe error/manual review verdict, never silent pass).
- [ ] **Audit Trail Verified:** Actions, timestamps, and framework citations logged without leaking raw secrets.

---

## 6. Residual Risk & Sign-Off

- **Known Residual Risks:** `<Document any accepted risks, e.g., LLM false negatives on novel zero-day phishing lures require user awareness backup>`
- **Reviewer:** `<Name>`
- **Sign-Off Date:** `<YYYY-MM-DD>`
