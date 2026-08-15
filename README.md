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

This project was built to demonstrate enterprise-grade software engineering practices inside the Salesforce ecosystem:

- **Stateless functional rule engine** — the core evaluator in `DPDPRuleEngineService` is a pure function: it takes list collections, processes rules in memory, and returns results with no database mutation. This keeps it unit-testable and avoids CPU timeout exceptions.
- **Governor limit optimization** — built with a strict bulkified pattern; database queries and DML operations in `ComplianceAssessmentService` are explicitly aggregated outside of loops, so the engine scales to thousands of concurrent contact evaluations.
- **In-memory scenario simulation** — `FixSimulatorService` is a projection engine that lets risk compliance officers simulate compliance fixes (e.g. obtaining consent, deleting stale data) and preview projected scores in real time, without persisting changes to the master record.
- **LLM explanation layer decoupling** — instead of delegating deterministic scoring to non-deterministic AI models, scoring logic is strictly handled in Apex. Agentforce/LLMs are used *exclusively* as a reading/explanation layer over structured compliance results, ensuring legal reliability.
- **Continuous Integration (CI/CD)** — backed by a GitHub Actions CI pipeline running static code analysis via Apex PMD, to ensure adherence to Salesforce security and design best practices. *(Add a workflow badge/link here once the pipeline file is committed, so this claim is verifiable at a glance.)*

---

## System Architecture

### Process Flow Diagram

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

The backend consists of four native layers:

| Layer | Responsibility |
|---|---|
| **Presentation Layer** | Lightning Web Components (LWC) and Agentforce Copilot provide interactive dashboards and natural language querying capabilities. |
| **Service Orchestration** | Apex controllers and service classes (`force-app/main/default/classes/`) manage evaluation workflows, simulate remediation scenarios, and aggregate risk indices. |
| **Core Rule Logic** | The deterministic, functional `DPDPRuleEngineService` processes records against individual DPDP regulations. |
| **Database Persistence** | Custom Salesforce Objects model the compliance rules, individual contact assessment results, audit records, and recommendation lists. |

---

## Compliance Rules & Scoring Methodology

Every contact begins with a base score of `100`. Compliance violations result in deterministic deductions based on severity:

| Code | Rule | Severity | Deduction | Deterministic Check |
|---|---|:---:|:---:|---|
| `DPDP-001` | Consent Validation | Critical | 30 | Contact has `Consent_Status__c == 'Obtained'` |
| `DPDP-002` | Data Retention | High | 20 | Contact age is within `Max_Retention_Days__c` limits |
| `DPDP-003` | Children's Privacy | High | 50 | Minor contact must have `Parental_Consent__c == 'Obtained'` |

### Score Bands

| Range | Status |
|---|---|
| 80 – 100 | Compliant |
| 50 – 79 | At Risk |
| 0 – 49 | Non-Compliant |

### Seeded Mock Personas

The project includes predefined scenario-based personas to validate rule boundaries:

| Persona | Scenario |
|---|---|
| Aisha Mehta | Fully compliant (consent obtained, adult, recent data) |
| Rahul Sharma | Missing active consent |
| Karan Gupta | Minor with parental consent |
| Arjun Rao | Minor without parental consent (fails children's privacy check) |

---

## Invocable Apex Action API (Agentforce)

To support integration with Agentforce Copilots, the backend exposes the following public `@InvocableMethod` endpoints in [`AgentforceComplianceActions.cls`](force-app/main/default/classes/AgentforceComplianceActions.cls):

### 1. Run Compliance Assessment
- **Apex Method**: `runAssessment`
- **Input**: `List<String> names` (names for the new assessment runs)
- **Output**: `List<String>` (generated assessment ID strings)
- **Description**: Programmatically schedules and runs a compliance audit across the entire contact database.

### 2. Get Readiness Report
- **Apex Method**: `getReadinessReport`
- **Input**: `List<String> ids` (assessment IDs)
- **Output**: `List<String>` (textual report summary)
- **Description**: Pulls the score, level, and prioritized remediation actions for a specific assessment.

---

## Agentforce & LLM Orchestration

Agentforce is configured as a read-only explainer layer to keep AI actions secure:

1. **Query Handling** — when a user asks, for example, *"Why is Arjun Rao non-compliant?"*, Agentforce calls the `getReadinessReport` invocable action.
2. **Context Retrieval** — the method queries the database for persisted `Compliance_Result__c` records associated with the latest assessment.
3. **Response Generation** — the LLM consumes the structured results and explains the deterministic findings to the compliance officer in plain language.
4. **Audit Logs** — every LLM query and response cycle is written to the immutable `Compliance_Audit__c` custom object for regulatory auditability.

---

## Database Schema & Custom Objects

| Object | API Name | Purpose |
|---|---|---|
| Contact | `Contact` | Standard object extended with custom fields: `Consent_Status__c`, `Is_Minor__c`, `Parental_Consent__c`. |
| Compliance Assessment | `Compliance_Assessment__c` | Header record tracking run timestamp, overall risk score, and compliance status. |
| Compliance Rule | `Compliance_Rule__c` | Metadata configuration storing rule severity, type, and max data retention limit. |
| Compliance Result | `Compliance_Result__c` | Junction object mapping assessment status (Pass/Fail), severity deduction, and reason to a Contact. |
| Compliance Recommendation | `Compliance_Recommendation__c` | Prioritized remediation steps mapping projected score improvements and estimated effort. |
| Compliance Audit | `Compliance_Audit__c` | Immutable logging system storing assessment execution runs, query trails, and simulations. |

---

## Quality Assurance & Test Coverage

The project is protected by a comprehensive Apex unit test suite targeting 90%+ code coverage across all core classes:

- [`DPDPRuleEngineServiceTest.cls`](force-app/main/default/classes/DPDPRuleEngineServiceTest.cls) — validates the functional rule engine and checks edge cases for minors, consent status, and date math.
- [`RiskScoringServiceTest.cls`](force-app/main/default/classes/RiskScoringServiceTest.cls) — asserts score bands and validation logic boundaries.
- [`BlastRadiusServiceTest.cls`](force-app/main/default/classes/BlastRadiusServiceTest.cls) — validates database-wide contact vulnerability ratios.
- [`FixSimulatorServiceTest.cls`](force-app/main/default/classes/FixSimulatorServiceTest.cls) — tests the transactional integrity of the simulator.
- [`ReadinessAdvisorServiceTest.cls`](force-app/main/default/classes/ReadinessAdvisorServiceTest.cls) — validates prioritized recommendation outputs.
- [`ComplianceAssessmentServiceTest.cls`](force-app/main/default/classes/ComplianceAssessmentServiceTest.cls) — ensures bulk operations perform within standard governor limits.

> Run `sf apex run test --target-org <your-org> --code-coverage --result-format human` and record the actual coverage percentage here once verified, so the 90%+ figure is backed by a reproducible source.

---

## Installation & Local Setup

### Prerequisites
- Salesforce CLI (`sf` or `sfdx`) installed locally
- An active Salesforce Developer Org, Scratch Org, or Sandbox

### Step-by-Step Installation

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

**4. Execute the automated test suite**
```bash
sf apex run test --target-org complylens-org --wait 10
```

---

## Security & FLS Compliance

- **Enforced CRUD/FLS** — Apex operations respect the running user's Field-Level Security and Object CRUD permissions.
- **Data Isolation** — service classes utilize the `with sharing` keyword to respect sharing rules and prevent unauthorized cross-tenant data access.
- **Mock Verification** — all simulation services are design-isolated, meaning compliance officers can forecast fixes without mutating real contact data.

---

## Author
**Vedant Vishwanath Honnangi** — Salesforce Compass 2.0 Cohort
[GitHub](https://github.com/VedantVH)
