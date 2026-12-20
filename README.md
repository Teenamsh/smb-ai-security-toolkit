# SMB AI Security Toolkit

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Build Status](https://github.com/<your-github-username>/smb-ai-security-toolkit/actions/workflows/secrets-scan.yml/badge.svg)](https://github.com/<your-github-username>/smb-ai-security-toolkit/actions/workflows/secrets-scan.yml)
[![Built for SMBs](https://img.shields.io/badge/Built%20for-SMBs-2ea44f.svg)](#the-problem)

> **AI-powered security and governance tools that make small businesses secure without a full security team.**

---

## The Problem

Small and medium businesses (SMBs) face enterprise-grade threats with fraction-of-an-enterprise resources:

- **No dedicated security staff:** IT generalists, founders, and operations leads are forced to manage Microsoft 365, Google Workspace, and cloud security between day-to-day support tickets.
- **Rising AI risks:** Employees adopt generative AI tools faster than leadership can evaluate them—creating blind spots around customer data exposure, unapproved SaaS integrations, and AI-crafted phishing lures.
- **Lost deals over security questionnaires:** Growing B2B companies routinely stall or lose enterprise contracts because answering 200-question vendor security assessments takes weeks of manual work.

**SMB AI Security Toolkit** turns security posture checks, AI governance, deal-desk questionnaires, and phishing triage into lightweight, auditable workflows built specifically for lean teams.

---

## The Suite

| Name | What It Does | Who It Helps | Status | Link |
| :--- | :--- | :--- | :--- | :--- |
| **SMB Security Posture Agent** | Runs automated Microsoft 365 & Google Workspace configuration checks mapped against **CIS Controls v8 IG1** and explains fixes in plain English. | IT Generalists, MSPs, Operations Leads | Planned | [smb-security-posture-agent](https://github.com/<your-github-username>/smb-security-posture-agent) |
| **Shadow AI Governance Agent** | Discovers AI tools in use across the business, scores data/compliance risk, and drafts a tailored AI Acceptable Use Policy aligned with **NIST AI RMF**. | Founders, Compliance Leads, HR/Legal | Planned | [shadow-ai-governance-agent](https://github.com/<your-github-username>/shadow-ai-governance-agent) |
| **Security Questionnaire Autopilot** | Answers enterprise vendor security questionnaires using your approved company policies and control evidence—with verifiable inline citations. | Sales Engineers, Founders, RevOps | Planned | [security-questionnaire-autopilot](https://github.com/<your-github-username>/security-questionnaire-autopilot) |
| **Phishing Triage Agent** | Analyzes forwarded suspicious emails (headers, authentication results, URLs, and social-engineering intent) and returns a clear, actionable verdict. | All Employees, IT Helpdesk | Planned | [phishing-triage-agent](https://github.com/<your-github-username>/phishing-triage-agent) |

> See [docs/architecture.md](docs/architecture.md) for how these four standalone agents share normalized schemas and roll up into a single SMB dashboard.

---

## Frameworks Covered

Every check, policy template, and guardrail in this suite maps directly to recognized industry standards:

| Framework | Role in the Toolkit |
| :--- | :--- |
| **CIS Controls v8 IG1** | Baseline cyber hygiene checks for Microsoft 365, Google Workspace, identity, and endpoint configuration. |
| **NIST CSF 2.0** | Structures executive posture reporting across *Govern, Identify, Protect, Detect, Respond, Recover*. |
| **NIST AI RMF** | Powers risk scoring, vendor vetting, and Acceptable Use Policy generation in the Shadow AI Governance Agent. |
| **OWASP Top 10 for LLM Applications** | Governs the secure design and threat modeling of every AI agent in this suite. |

---

## Security of the Agents Themselves

Security tools cannot be the weakest link in a small business. Every agent in this toolkit is engineered around four non-negotiable controls—and documented with our reusable [Threat Model Template](docs/threat-model-template.md):

- **Least Privilege:** Integrations request strictly scoped, read-only OAuth/API permissions by default (no blanket Global Admin tokens). State-changing actions require explicit human confirmation.
- **No Secrets in Code:** API keys and tenant credentials are injected via environment variables or secret managers only—enforced continuously with automated `gitleaks` scanning on every push and pull request.
- **Prompt-Injection Guardrails:** Untrusted content (forwarded emails, vendor questionnaires, SaaS metadata) is strictly delimited from system instructions, stripped of hidden formatting, and validated against strict output schemas so untrusted text can never trigger unauthorized actions.
- **Audit Logging:** Every scan, policy citation, LLM interaction, and phishing verdict produces structured, tamper-evident audit logs (with sensitive secrets and raw PII redacted) so business owners and auditors can verify exactly what happened and why.

---

## Roadmap

- [x] **Phase 0 — Suite Foundation:** Product architecture, shared threat model template, security policy, and automated `gitleaks` secret scanning.
- [ ] **Phase 1 — SMB Security Posture Agent:** Read-only M365 & Google Workspace checks for CIS Controls v8 IG1 with plain-English remediation reports.
- [ ] **Phase 2 — Shadow AI Governance & Questionnaire Autopilot:** AI tool discovery/risk scoring, NIST AI RMF policy generator, and citation-backed questionnaire drafting.
- [ ] **Phase 3 — Phishing Triage Agent:** Automated header/URL/intent analysis for forwarded emails with Slack and email verdict alerts.
- [ ] **Phase 4 — Unified SMB Dashboard:** Single control plane aggregating posture scores, shadow AI register, questionnaire queue, and phishing verdicts (see [Architecture](docs/architecture.md)).

---

## Documentation & Repo Hygiene

- [Architecture Overview](docs/architecture.md) — Modular agent design and unified dashboard roadmap
- [Threat Model Template](docs/threat-model-template.md) — Reusable STRIDE + OWASP LLM Top 10 template for every agent
- [Contributing Guide](CONTRIBUTING.md) — Contribution workflow and security review standards
- [Security Policy](SECURITY.md) — Private vulnerability reporting process and response SLAs

---

## About the Author

**`<Your Name>`** — `<Your Title, e.g., Security Engineer / AI Security Builder>`

`<Short 2–3 sentence bio highlighting your background in cybersecurity, cloud/AI governance, and why you built this toolkit for small businesses.>`

- GitHub: [`@<your-github-username>`](https://github.com/<your-github-username>)
- LinkedIn: [Your LinkedIn Profile](https://linkedin.com/in/<your-handle>)
- Contact: `<your-email@example.com>`

---

## License

This project is licensed under the [MIT License](LICENSE).
