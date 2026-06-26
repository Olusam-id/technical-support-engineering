# Technical Support Engineering Portfolio

A collection of incident investigation write-ups and operational runbooks demonstrating production triage, diagnostic SQL, and support engineering practices.

These documents reflect the kind of structured thinking I apply when diagnosing user-facing issues on live platforms — from initial report through root cause identification, resolution, and post-incident documentation.

---

## Incident Investigations

Realistic production scenarios documented end-to-end: reported symptom, diagnostic approach, SQL queries used, root cause, resolution, and prevention.

| # | Incident | Category | Severity |
|---|----------|----------|----------|
| 01 | [User Cannot Log In After Password Reset](./incident-investigations/INC-001-user-login-failure.md) | Access Management | High |
| 02 | [Patient Record Showing Incorrect Status](./incident-investigations/INC-002-corrupted-record-status.md) | Data Integrity | Critical |
| 03 | [Webhook Not Firing on Form Submission](./incident-investigations/INC-003-webhook-not-firing.md) | Integration / API | Medium |

---

## Runbooks

Step-by-step operational guides for handling recurring support scenarios consistently and without escalation where possible.

| # | Runbook | Use Case |
|---|---------|----------|
| 01 | [User Access Reset Runbook](./runbooks/RB-001-user-access-reset.md) | Account lockouts, credential resets, permission changes |
| 02 | [Data Integrity Check Runbook](./runbooks/RB-002-data-integrity-checks.md) | Validating record accuracy, auditing data anomalies |

---

## Skills Demonstrated

- Production database navigation using SQL
- Structured incident documentation and root cause analysis
- Clear communication across technical and non-technical audiences
- Runbook authoring and process improvement
- Escalation judgement: knowing when to resolve independently vs. engage engineering

---

*Samuel Ayodeji Idowu | Data Analyst and Support Engineering | Lagos, Nigeria*  
*Portfolio: [olusam-id.github.io/Portfolio](https://olusam-id.github.io/Portfolio)*
