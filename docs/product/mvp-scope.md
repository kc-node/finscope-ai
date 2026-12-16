# Minimum Viable Product (MVP) Scope

## 1. Overview

This document defines the proposed scope of FinScope AI's first release.

The Minimum Viable Product (MVP) is intended to validate whether beginner investors can better understand company financial reports through accessible financial explanations and AI-assisted analysis.

**Document Status:** Draft — Pending scope approval  
**Target Release:** MVP  
**Primary Persona:** PER-001 — The Curious Beginner Investor

## 2. Problem Statement

Beginner investors often struggle to understand company financial reports because of unfamiliar terminology, complex financial statements and large amounts of numerical information.

Although financial reports contain valuable information about a company's performance, users may lack the financial knowledge needed to interpret the information confidently.

FinScope AI aims to reduce this complexity by transforming financial reports into understandable explanations and meaningful insights.

## 3. MVP Objective

Enable beginner investors to upload a company financial report and understand important financial information through clear, educational and verifiable explanations.

The MVP should demonstrate the value of simplifying financial information without positioning the platform as a substitute for professional financial advice.

## 4. Target Audience

### Primary Audience

Beginner investors who want to understand company financial reports and improve their financial literacy.

### Primary Persona

**PER-001 — The Curious Beginner Investor**

The primary persona represents individuals who recognise the importance of investing but struggle to interpret financial statements and understand financial performance.

## 5. Proposed MVP Features

### 5.1 Must-Have Features

| ID | Feature | Description | Related Story |
|---|---|---|---|
| MVP-001 | Financial Report Upload | Allow users to upload supported PDF financial reports. | US-001 |
| MVP-002 | Processing Feedback | Communicate upload and analysis progress, completion and failures. | US-002 |
| MVP-003 | Financial Summary | Present understandable summaries of the company's financial performance. | US-003 |
| MVP-004 | Financial Metrics | Extract and explain relevant financial indicators from the uploaded report. | US-004 |
| MVP-005 | Financial Terminology | Explain unfamiliar financial terms and abbreviations. | US-005 |
| MVP-006 | Source Verification | Allow users to identify the source of financial figures and important findings. | US-006 |

### 5.2 Should-Have Features

| ID | Feature | Description | Related Story |
|---|---|---|---|
| MVP-007 | Financial Visualisations | Present relevant financial information through understandable charts. | US-007 |
| MVP-008 | Performance Drivers | Explain significant financial changes when supported by report evidence. | US-008 |

These features are important but may be deferred if delivery constraints require a smaller initial release.

### 5.3 Could-Have Features

| ID | Feature | Description | Related Story |
|---|---|---|---|
| MVP-009 | Report Questions | Allow users to ask questions about uploaded financial reports. | US-009 |
| MVP-010 | Analysis History | Allow users to revisit previously analysed reports. | US-010 |

These features are candidates for future development and are not required to validate the initial product concept.

## 6. Proposed MVP User Flow

```mermaid
flowchart TD
    A([Start])
    B["Open FinScope AI"]
    C["Upload Financial Report"]
    D{"Valid Document?"}
    E["Display Validation Error"]
    F["Analyse Financial Report"]
    G{"Analysis Successful?"}
    H["Display Analysis Error"]
    I["Present Financial Summary"]
    J["Display Key Financial Metrics"]
    K["Explain Financial Terminology"]
    L["Verify Financial Information"]
    M([End])

    A --> B --> C --> D
    D -->|No| E --> C
    D -->|Yes| F --> G
    G -->|No| H --> C
    G -->|Yes| I --> J --> K --> L --> M
```

This diagram illustrates the intended MVP experience rather than the confirmed implementation.

## 7. Out of Scope

The following capabilities are not proposed for the first release:

- Automated buy, sell or hold investment recommendations.
- Personalised portfolio management.
- Automated stock trading.
- Brokerage integrations.
- Real-time market trading functionality.
- Support for every possible financial document format.
- Enterprise financial reporting and business accounting workflows.

These exclusions help maintain a focused educational product.

## 8. MVP Success Criteria

The MVP should be evaluated against the following outcomes:

| ID | Success Criterion |
|---|---|
| SC-001 | A user can upload a supported financial report successfully. |
| SC-002 | The system communicates analysis progress and errors clearly. |
| SC-003 | A user can understand the main findings presented in the financial summary. |
| SC-004 | Key financial metrics are explained in accessible language. |
| SC-005 | Users can understand supported financial terminology. |
| SC-006 | Users can verify important financial figures against the source report. |
| SC-007 | Usability testing provides evidence about whether the platform improves users' understanding. |

Quantitative targets and evaluation methods should be established before formal MVP validation.

## 9. Constraints and Assumptions

### Assumptions

- The initial target audience is beginner investors.
- Users will provide financial reports in a supported PDF format.
- Reports may vary in structure, quality and completeness.
- Financial explanations must be grounded in available report information.

### Constraints

- The first release must remain achievable within available development resources.
- Financial extraction accuracy may vary across different report formats.
- The platform must communicate uncertainty and unsupported findings.
- Uploaded financial documents must be handled securely.

## 10. MVP Validation Plan

The proposed validation process includes:

1. Recruit beginner investors or representative participants.
2. Observe participants using FinScope AI to analyse a financial report.
3. Evaluate whether users understand the presented financial information.
4. Assess the clarity of financial terminology and metric explanations.
5. Collect feedback on usability, accuracy and trust.
6. Identify improvements for future releases.

## 11. Scope Approval

The MVP scope remains provisional until the team reviews:

- Feature feasibility.
- Existing prototype capabilities.
- Technical dependencies.
- Development effort.
- User research findings.
- Delivery constraints.

## 12. Related Documentation

- [Primary User Persona](../ux/personas.md)
- [User Stories](../ux/user-stories.md)
- [User Journeys](../ux/user-journeys.md)