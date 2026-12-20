# Contributing to SMB AI Security Toolkit

Thank you for your interest in contributing to the **SMB AI Security Toolkit**. Because these tools handle sensitive security configurations, company policies, and suspicious emails for small and medium businesses, we hold contributions to high reliability and security standards.

## Ways to Contribute

- **Documentation & Frameworks:** Clarify CIS Controls v8 IG1, NIST CSF 2.0, NIST AI RMF, or OWASP LLM Top 10 mappings.
- **Architecture & Threat Modeling:** Propose improvements to [docs/architecture.md](docs/architecture.md) or submit threat models using [docs/threat-model-template.md](docs/threat-model-template.md).
- **Tool Modules & Connectors:** Contribute checks, parsers, or guardrail tests in the individual agent repositories.
- **Bug Reports & Feature Requests:** Open a clear issue describing the SMB use case, expected behavior, and reproduction steps.

## Pull Request Process

1. **Fork and branch** from `main` using a descriptive branch name (e.g., `docs/cis-ig1-mapping` or `feat/audit-log-schema`).
2. **Keep changes focused** and well-documented so maintainers and SMB operators can review them quickly.
3. **Update threat models** whenever a change introduces a new external integration, data flow, LLM prompt surface, or permission scope.
4. **Verify secrets hygiene** before pushing:
   - Never commit API keys, OAuth tokens, `.env` files, or real customer emails/questionnaires.
   - Use sanitized synthetic fixtures for all examples and tests.
   - Confirm the `gitleaks` CI check passes on your PR.

## Security & Design Principles

Every contribution must respect the core guardrails of the toolkit:
- **Least Privilege:** Request only read-only or strictly scoped permissions.
- **Untrusted Input Isolation:** Treat emails, vendor questionnaires, and SaaS metadata as untrusted input—never concatenate them directly into privileged system instructions.
- **Human-in-the-Loop:** Destructive or external actions (e.g., changing M365 settings, sending questionnaire responses, quarantining emails) require explicit human confirmation unless configured otherwise.

## Code of Conduct

Be constructive, respectful, and focused on helping small businesses stay secure. By participating, you agree to keep discussions welcoming and professional.
