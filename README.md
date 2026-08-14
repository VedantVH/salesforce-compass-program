# ComplyLens — DPDP Compliance Engine

> **Capstone project built under the mentorship of a Salesforce Developer Team as part of the Salesforce Compass 2.0 Cohort.**
> This is an independent student project and is **not affiliated with, endorsed by, or a product of Salesforce Inc.**

ComplyLens is a compliance operations application built natively on the Salesforce platform. It evaluates customer and contact records against India's **Digital Personal Data Protection Act, 2023 (DPDP)**, using a deterministic rule engine — not an LLM — to score compliance risk.

Built as part of a structured mentorship program with active guidance from Salesforce developers, the project demonstrates how Apex, Lightning Web Components, custom objects, and Agentforce can be combined to solve a real regulatory compliance problem. All business logic, data storage, and AI orchestration run natively inside the Salesforce platform.

---

## Contents
- [Key Engineering Highlights](#key-engineering-highlights)
- [System Architecture](#system-architecture)
- [Technical Layer Overview](#technical-layer-overview)
- [Compliance Rules & Scoring Methodology](#compliance-rules--scoring-methodology)
- [Invocable Apex Action API (Agentforce)](#invocable-apex-action-api-agentforce)
- [Agentforce & LLM Orchestration](#agentforce--llm-orchestration)
- [Database Schema & Custom Objects](#database-schema--custom-objects)
- [Quality Assurance & Test Coverage](#quality-assurance--test-coverage)
- [Installation & Local Setup](#installation--local-setup)
- [Security & FLS Compliance](#security--fls-compliance)
- [Author](#author)

---

## Key Engineering Highlights

- **Stateless functional rule engine** — the core evaluator in `DPDPRuleEngineService` is a pure function: it takes list collections, processes rules in memory, and returns results with no database mutation. This keeps it unit-testable and avoids CPU timeout exceptions.
- **Governor limit optimization** — built with a strict bulkified pattern; queries and DML in `ComplianceAssessmentService` are aggregated outside loops, so the engine scales to thousands of concurrent contact evaluations without hitting Salesforce limits.
- **In-memory scenario simulation** — `FixSimulatorService` lets a compliance officer simulate a fix (e.g. obtaining consent, deleting stale data) and preview the projected score in real time, without persisting changes to the master record.
- **LLM layer decoupled from scoring** — compliance scoring is deterministic and handled entirely in Apex. Agentforce/LLMs are used *only* to explain already-computed results in plain language, never to compute them — this keeps the compliance output legally defensible.
- **CI pipeline** — GitHub Actions runs static analysis via Apex PMD on every push to enforce Salesforce security and design conventions. *(Add a workflow badge/link here once the pipeline file is in the repo.)*

---

## System Architecture

### Process Flow

```mermaid
flowchart TD
    LWC[Lightning Web Components UI] --> Controller[Agentforce Actions / Apex Controllers]
    Agentforce[Agentforce Copilot] --> Controller
    Controller --> Services[Apex Service Layer]
    Services --> Engine[Deterministic Rule Engine]
    Services --> Database[(Salesforce Database)]
    Services --> Audit[Audit Trail Logger]
    Audit --> Database

    Engine -. final score and status .-> Services
    Services -. persisted records .-> Database
```

### Assessment Sequence

```mermaid
sequenceDiagram
    participant UI as LWC / Agentforce
    participant Controller as AgentforceComplianceActions
    participant Service as ComplianceAssessmentService
    participant Engine as DPDPRuleEngineService
    participant DB as Salesforce Org DB

    UI->>Controller: Call runAssessment(names)
    Controller->>Service: runAssessment(assessmentName)
    Service->>DB: Query Contacts & Active Rules
    Service->>Engine: evaluate(rule, contacts)
    Engine-->>Service: Rule results, scores, fail reasons
    Service->>DB: Insert Compliance_Assessment__c & Compliance_Result__c
    Service->>DB: Invoke ReadinessAdvisorService to insert Compliance_Recommendation__c
    Service->>DB: Insert Compliance_Audit__c log record
    Service-->>Controller: Return Assessment ID
    Controller-->>UI: Return ID / Summary
```

---

## Technical Layer Overview

| Layer | Responsibility |
|---|---|
| **Presentation** | Lightning Web Components (LWC) and Agentforce Copilot provide dashboards and natural-language querying. |
| **Service Orchestration** | Apex controllers and services (`force-app/main/default/classes/`) manage evaluation workflows, simulate remediation, and aggregate risk indices. |
| **Core Rule Logic** | The deterministic, functional `DPDPRuleEngineService` evaluates records against individual DPDP regulations. |
| **Database Persistence** | Custom Salesforce objects model compliance rules, per-contact results, audit records, and recommendations. |

---

## Compliance Rules & Scoring Methodology

Every contact starts at a base score of `100`. Violations produce deterministic deductions by severity:

| Code | Rule | Severity | Deduction | Deterministic Check |
|---|---|:---:|:---:|---|
| `DPDP-001` | Consent Validation | Critical | 30 | `Consent_Status__c == 'Obtained'` |
| `DPDP-002` | Data Retention | High | 20 | Contact age within `Max_Retention_Days__c` |
| `DPDP-003` | Children's Privacy | High | 50 | Minor must have `Parental_Consent__c == 'Obtained'` |

### Score Bands
| Range | Status |
|---|---|
| 80 – 100 | Compliant |
| 50 – 79 | At Risk |
| 0 – 49 | Non-Compliant |

### Seeded Test Personas
| Persona | Scenario |
|---|---|
| Aisha Mehta | Fully compliant — consent obtained, adult, recent data |
| Rahul Sharma | Missing active consent |
| Karan Gupta | Minor with parental consent |
| Arjun Rao | Minor without parental consent (fails children's privacy check) |

---

## Invocable Apex Action API (Agentforce)

Exposed for Agentforce Copilot integration in [`AgentforceComplianceActions.cls`](force-app/main/default/classes/AgentforceComplianceActions.cls):

**`Run Compliance Assessment`**
- Apex method: `runAssessment`
- Input: `List<String> names` — names for the new assessment runs
- Output: `List<String>` — generated assessment ID strings
- Schedules and runs a compliance audit across the full contact database.

**`Get Readiness Report`**
- Apex method: `getReadinessReport`
- Input: `List<String> ids` — assessment IDs
- Output: `List<String>` — textual report summary
- Returns score, level, and prioritized remediation actions for a given assessment.

---

## Agentforce & LLM Orchestration

Agentforce runs as a read-only explainer layer, kept deliberately out of the scoring path:

1. **Query** — a user asks, for example, why a given contact is non-compliant.
2. **Retrieval** — Agentforce calls `getReadinessReport`, which queries the persisted `Compliance_Result__c` records for the latest assessment.
3. **Explanation** — the LLM converts the structured, already-computed results into a plain-language explanation for the compliance officer.
4. **Audit** — every query/response cycle is written to the immutable `Compliance_Audit__c` object for regulatory traceability.

---

## Database Schema & Custom Objects

| Object | API Name | Purpose |
|---|---|---|
| Contact | `Contact` | Standard object extended with `Consent_Status__c`, `Is_Minor__c`, `Parental_Consent__c`. |
| Compliance Assessment | `Compliance_Assessment__c` | Header record: run timestamp, overall risk score, compliance status. |
| Compliance Rule | `Compliance_Rule__c` | Rule metadata: severity, type, max retention limit. |
| Compliance Result | `Compliance_Result__c` | Junction object: pass/fail, deduction, and reason, per contact. |
| Compliance Recommendation | `Compliance_Recommendation__c` | Prioritized remediation steps with projected score improvement and effort estimate. |
| Compliance Audit | `Compliance_Audit__c` | Immutable log of assessment runs, query trails, and simulations. |

---

## Quality Assurance & Test Coverage

Apex unit tests target 90%+ coverage across core classes:

- [`DPDPRuleEngineServiceTest.cls`](force-app/main/default/classes/DPDPRuleEngineServiceTest.cls) — rule engine correctness; edge cases for minors, consent status, date math.
- [`RiskScoringServiceTest.cls`](force-app/main/default/classes/RiskScoringServiceTest.cls) — score band boundaries.
- [`BlastRadiusServiceTest.cls`](force-app/main/default/classes/BlastRadiusServiceTest.cls) — database-wide contact vulnerability ratios.
- [`FixSimulatorServiceTest.cls`](force-app/main/default/classes/FixSimulatorServiceTest.cls) — transactional integrity of the simulator.
- [`ReadinessAdvisorServiceTest.cls`](force-app/main/default/classes/ReadinessAdvisorServiceTest.cls) — prioritized recommendation output.
- [`ComplianceAssessmentServiceTest.cls`](force-app/main/default/classes/ComplianceAssessmentServiceTest.cls) — bulk operations stay within governor limits.

> Run `sf apex run test --target-org <your-org> --code-coverage --result-format human` and paste the actual coverage percentage here once verified.

---

## Installation & Local Setup

### Prerequisites
- Salesforce CLI (`sf` or `sfdx`) installed locally
- An active Salesforce Developer Org, Scratch Org, or Sandbox

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/VedantVH/ComplyLens.git
cd ComplyLens/salesforce-compass-program/salesforce
```

**2. Authorize your org**
```bash
sf org login web -a complylens-org
```

**3. Deploy metadata**
```bash
sf project deploy start --target-org complylens-org
```

**4. Run the automated test suite**
```bash
sf apex run test --target-org complylens-org --wait 10
```

---

## Security & FLS Compliance

- **CRUD/FLS enforcement** — Apex operations respect the running user's Field-Level Security and object CRUD permissions.
- **Data isolation** — service classes use `with sharing` to respect sharing rules and prevent cross-tenant data access.
- **Safe simulation** — all simulation services are isolated by design, so compliance officers can forecast fixes without mutating real contact data.

---

## Author
**Vedant Vishwanath Honnangi** — built as part of the Salesforce Compass 2.0 Cohort.
[GitHub](https://github.com/VedantVH)
