# Architecture: Modular Agents to Unified SMB Dashboard

The **SMB AI Security Toolkit** is designed around a **modular-first, platform-later** architecture. Small businesses should be able to adopt one agent immediately—such as phishing triage or M365 posture checks—without deploying heavy enterprise infrastructure, while preserving a clean path to unify all four tools under one lightweight control plane.

---

## 1. Design Principles

1. **Standalone Value Today:** Each of the four agents runs independently as a CLI, scheduled job, or webhook service with its own scoped credentials.
2. **Contract-First Telemetry:** Every agent emits normalized JSON events conforming to a shared **Finding & Verdict Schema**, making future aggregation trivial.
3. **Shared Governance Knowledge Base:** Policies, risk registers, and framework mappings (CIS IG1, NIST CSF 2.0, NIST AI RMF) live in a single versioned store used across posture checks, shadow AI governance, and security questionnaires.
4. **Zero-Trust Agent Boundaries:** Agents operate with read-only or least-privilege SaaS tokens, isolate untrusted external content from LLM system prompts, and log every action to an append-only audit trail.

---

## 2. Target Unified Architecture

```mermaid
flowchart LR
    subgraph Sources["SMB Environment & Untrusted Inputs"]
        M365["Microsoft 365 / Google Workspace"]
        SaaS["SSO / Expense / Browser Logs"]
        Vendors["Vendor Security Questionnaires"]
        Mail["Forwarded Suspicious Emails"]
    end

    subgraph Agents["Autonomous Security Agents (Independent Runners)"]
        A1["1. SMB Security Posture Agent"]
        A2["2. Shadow AI Governance Agent"]
        A3["3. Security Questionnaire Autopilot"]
        A4["4. Phishing Triage Agent"]
    end

    subgraph Core["Shared Control Plane (Phase 4)"]
        Broker["Scoped Auth & Secret Broker"]
        KB["Policy & Evidence Store (RAG + Citations)"]
        Bus["Normalized Event & Finding Bus"]
        Audit["Immutable Audit Log"]
    end

    subgraph UI["Unified SMB Security Dashboard"]
        PostureView["Posture Score & CIS IG1 Gaps"]
        AIView["Shadow AI Register & AUP Status"]
        DealView["Questionnaire Drafts & Citations"]
        TriageView["Phishing Queue & Verdicts"]
    end

    M365 --> A1
    SaaS --> A2
    Vendors --> A3
    Mail --> A4

    Broker -. "Least-privilege tokens" .-> Agents
    KB <--> A2
    KB <--> A3

    A1 --> Bus
    A2 --> Bus
    A3 --> Bus
    A4 --> Bus

    Agents --> Audit
    Bus --> UI
```

---

## 3. Shared Data & Integration Contracts

To allow the four tools to plug into a single dashboard later without rewriting core agent logic, all agents standardize on four shared layers:

### A. Normalized Finding & Verdict Schema
Every agent outputs structured JSON records containing common envelope fields:
- `event_id` (UUID) & `timestamp` (ISO-8601 UTC)
- `agent_name` (`posture` | `shadow_ai` | `questionnaire` | `phishing_triage`)
- `severity` (`critical` | `high` | `medium` | `low` | `info`)
- `framework_refs` (e.g., `["CIS-IG1-6.3", "NIST-CSF-PR.AA-01"]`)
- `summary` & `recommended_action` (plain-English guidance written for an IT generalist or SMB owner)
- `evidence` / `citations` (traceable pointers to config state, policy sections, or email headers)
- `human_approval_required` (boolean)

### B. Shared Policy & Evidence Store
The **Shadow AI Governance Agent** generates and updates approved AI Acceptable Use Policies, while the **SMB Security Posture Agent** verifies technical controls (MFA, conditional access, device encryption). Storing both policies and verified control snapshots in a shared knowledge base allows the **Security Questionnaire Autopilot** to answer enterprise buyer questionnaires with live, evidence-backed citations rather than stale spreadsheets.

### C. Scoped Identity & Secret Broker
- Credentials are never stored in agent code or prompts.
- Today: Environment variables or local secret managers (e.g., macOS Keychain, GitHub Actions OIDC/Secrets, AWS Secrets Manager).
- Unified phase: A lightweight broker issues short-lived, per-agent OAuth tokens (e.g., `Policy.Read.All` for Posture Agent; `Mail.Read` scoped to a dedicated triage mailbox for Phishing Agent).

### D. Centralized Audit Logging
Every LLM call, external API read, citation lookup, and final verdict is written as structured JSON logs with:
- Input/output hashes (avoiding raw sensitive PII/email bodies in general logs where possible)
- Model identifier and prompt-template version
- Guardrail trigger events (e.g., detected prompt injection attempt or schema validation failure)

---

## 4. Phased Rollout Path

| Phase | Deployment Model | Storage & State | User Interface |
| :--- | :--- | :--- | :--- |
| **Phase 1–3 (Standalone)** | Individual repos run via CLI, cron, or webhook | Local JSON/Markdown reports + SQLite | Terminal output, Markdown reports, Slack/email alerts |
| **Phase 4 (Unified Dashboard)** | Containerized worker runners behind a shared API | PostgreSQL + encrypted object store for evidence | Single web dashboard showing SMB risk posture, AI register, deal-desk queue, and phishing verdicts |
