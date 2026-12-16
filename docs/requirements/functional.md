# Functional Requirements Specification

**Product:** FinScope AI  
**Document ID:** FRS-001  
**Version:** 0.1 — Draft  
**Status:** Proposed — Pending review  
**Target Release:** MVP  
**Primary Persona:** PER-001 — The Curious Beginner Investor

---

## 1. Introduction

### 1.1 Purpose

This document specifies the proposed functional requirements for FinScope AI's Minimum Viable Product (MVP).

Functional requirements define the capabilities, operations and behaviours the system must provide to support the needs of its intended users.

These requirements are derived from the Product Vision, MVP Scope and User Stories documentation.

### 1.2 Scope

The MVP focuses on helping beginner investors understand company financial reports by providing document analysis, accessible financial explanations and relevant financial insights.

The functional scope includes:

- Financial report upload and validation.
- Document processing and analysis feedback.
- Financial performance summaries.
- Financial metric identification and explanations.
- Financial terminology explanations.
- Source verification.

Additional capabilities are identified separately as proposed enhancements.

### 1.3 Requirement Conventions

Each requirement uses a unique identifier and the keyword **shall** to describe expected system behaviour.

| Attribute | Description |
|---|---|
| Requirement ID | Unique identifier, such as FR-001 |
| Requirement | Behaviour the system must provide |
| Priority | Must, Should or Could |
| Source | Related user story |
| Status | Proposed until reviewed and approved |

Requirements are numbered independently of user story IDs because a single user story may generate multiple requirements.

---

## 2. Functional Requirements

### 2.1 Financial Report Upload

**Related User Story:** US-001

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-001 | The system shall allow users to select and upload a financial report in PDF format. | Must |
| FR-002 | The system shall validate that the uploaded file uses a supported format. | Must |
| FR-003 | The system shall reject files exceeding the configured maximum upload size. | Must |
| FR-004 | The system shall notify the user when an upload succeeds. | Must |
| FR-005 | The system shall display an understandable error message when an upload fails. | Must |

### 2.2 Document Processing and Analysis Status

**Related User Story:** US-002

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-006 | The system shall communicate when document analysis has started. | Must |
| FR-007 | The system shall indicate when document analysis is in progress. | Must |
| FR-008 | The system shall notify the user when document analysis has completed successfully. | Must |
| FR-009 | The system shall communicate when document analysis fails. | Must |
| FR-010 | The system shall provide understandable error information when a document cannot be processed. | Must |

### 2.3 Financial Performance Summary

**Related User Story:** US-003

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-011 | The system shall generate a financial performance summary based on information extracted from an uploaded report. | Must |
| FR-012 | The system shall present the financial summary using beginner-friendly language. | Must |
| FR-013 | The system shall identify important financial findings supported by the uploaded report. | Must |
| FR-014 | The system shall communicate when available report information is insufficient to support a finding. | Must |

### 2.4 Financial Metrics

**Related User Story:** US-004

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-015 | The system shall identify relevant financial metrics available in the uploaded report. | Must |
| FR-016 | The system shall display extracted financial metrics with appropriate labels and values. | Must |
| FR-017 | The system shall explain the meaning of supported financial metrics. | Must |
| FR-018 | The system shall identify the reporting period and units associated with displayed financial metrics. | Must |
| FR-019 | The system shall distinguish unavailable financial metrics from confirmed values. | Must |

### 2.5 Financial Terminology

**Related User Story:** US-005

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-020 | The system shall provide beginner-friendly explanations of supported financial terms. | Must |
| FR-021 | The system shall explain supported financial abbreviations. | Must |
| FR-022 | The system shall provide contextual explanations of financial terminology where sufficient information is available. | Must |

### 2.6 Source Verification

**Related User Story:** US-006

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-023 | The system shall associate supported financial findings with identifiable source information from the uploaded report. | Must |
| FR-024 | The system shall allow users to identify the source of displayed financial figures. | Must |
| FR-025 | The system shall communicate when a financial finding cannot be reliably verified against the report. | Must |

---

## 3. Proposed Enhancement Requirements

The following requirements support Should-Have and Could-Have user stories. They are not mandatory for the initial MVP unless approved during scope refinement.

### 3.1 Financial Visualisations

**Related User Story:** US-007  
**Priority:** Should

| ID | Functional Requirement |
|---|---|
| FR-026 | The system shall generate visualisations for supported financial data. |
| FR-027 | The system shall display clear labels, values, units and reporting periods for financial charts. |
| FR-028 | The system shall provide access to the numerical values represented by financial visualisations. |

### 3.2 Performance Driver Explanations

**Related User Story:** US-008  
**Priority:** Should

| ID | Functional Requirement |
|---|---|
| FR-029 | The system shall identify significant changes in supported financial metrics when comparable data is available. |
| FR-030 | The system shall explain reported factors contributing to financial performance when supported by report evidence. |
| FR-031 | The system shall distinguish reported explanations from interpretations or uncertain conclusions. |

### 3.3 Questions About Financial Reports

**Related User Story:** US-009  
**Priority:** Could

| ID | Functional Requirement |
|---|---|
| FR-032 | The system shall allow users to submit questions about an uploaded financial report. |
| FR-033 | The system shall generate responses grounded in the uploaded report. |
| FR-034 | The system shall communicate when available report information is insufficient to answer a question. |

### 3.4 Analysis History

**Related User Story:** US-010  
**Priority:** Could

| ID | Functional Requirement |
|---|---|
| FR-035 | The system shall allow users to access previously saved analyses. |
| FR-036 | The system shall associate saved analyses with their corresponding financial reports. |
| FR-037 | The system shall restrict access to saved reports and analyses according to applicable access permissions. |

---

## 4. Functional Requirements Traceability

The following matrix maps each user story to its corresponding functional requirements.

| User Story | Functional Requirements | Priority |
|---|---|---|
| US-001 | FR-001 – FR-005 | Must |
| US-002 | FR-006 – FR-010 | Must |
| US-003 | FR-011 – FR-014 | Must |
| US-004 | FR-015 – FR-019 | Must |
| US-005 | FR-020 – FR-022 | Must |
| US-006 | FR-023 – FR-025 | Must |
| US-007 | FR-026 – FR-028 | Should |
| US-008 | FR-029 – FR-031 | Should |
| US-009 | FR-032 – FR-034 | Could |
| US-010 | FR-035 – FR-037 | Could |

This traceability helps ensure that proposed system functionality is connected to identified user needs.

---

## 5. Functional Requirements Overview

```mermaid
flowchart TD
    A["FinScope AI MVP"]

    A --> B["Document Management"]
    A --> C["Financial Analysis"]
    A --> D["Financial Education"]
    A --> E["Source Verification"]

    B --> B1["Upload PDF"]
    B --> B2["Validate Document"]
    B --> B3["Processing Feedback"]

    C --> C1["Financial Summary"]
    C --> C2["Financial Metrics"]

    D --> D1["Explain Metrics"]
    D --> D2["Explain Terminology"]

    E --> E1["Identify Sources"]
    E --> E2["Communicate Uncertainty"]

    classDef core fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef group fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B
    classDef feature fill:#FFF4D6,stroke:#FFBF0B,color:#1E1B4B

    class A core
    class B,C,D,E group
    class B1,B2,B3,C1,C2,D1,D2,E1,E2 feature
```

---

## 6. Verification Approach

Functional requirements should be verified through appropriate testing.

| Verification Method | Purpose |
|---|---|
| Unit Testing | Verify individual processing and business logic components. |
| Integration Testing | Verify interactions between document upload, extraction and analysis components. |
| API Testing | Verify supported backend operations and error responses. |
| UI Testing | Verify that users can interact with required features. |
| Acceptance Testing | Confirm that implemented features satisfy approved user stories. |
| Usability Testing | Assess whether beginner investors can understand and use the product. |

Test cases and measurable acceptance thresholds will be developed during implementation planning.

---

## 7. Implementation Status

This document defines intended functionality rather than confirming implementation.

The existing FinScope AI prototype includes an initial document upload and analysis workflow, but its current behaviour must be reviewed against the requirements in this specification.

Each requirement should eventually receive an implementation status:

- Not Started
- In Progress
- Implemented
- Verified

Requirements must not be marked as implemented or verified without supporting evidence.

---

## 8. Assumptions and Dependencies

- The initial release supports PDF financial reports.
- Financial extraction accuracy depends on document structure and quality.
- AI-generated explanations require safeguards against unsupported findings.
- Source verification depends on retaining sufficient information about extracted content.
- Requirements may change following user research and technical feasibility assessments.

---

## 9. Related Documentation

- [Product Vision](../product/vision.md)
- [MVP Scope](../product/mvp-scope.md)
- [Primary User Persona](../ux/personas.md)
- [User Stories](../ux/user-stories.md)
- [User Journeys](../ux/user-journeys.md)