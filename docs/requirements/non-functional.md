# Non-Functional Requirements Specification

**Product:** FinScope AI  
**Document ID:** NFRS-001  
**Version:** 0.1 — Draft  
**Status:** Proposed — Pending review and validation  
**Target Release:** MVP

---

## 1. Introduction

### 1.1 Purpose

This document defines the proposed non-functional requirements for FinScope AI's Minimum Viable Product (MVP).

Non-functional requirements describe the quality attributes, operational constraints and engineering standards that influence how the platform is designed, implemented, deployed and maintained.

### 1.2 Scope

The specification covers:

- Performance and responsiveness
- Security
- Privacy and data protection
- Reliability and availability
- Usability
- Accessibility
- Maintainability and testability
- Scalability
- Observability
- Compatibility
- Financial analysis quality

### 1.3 Requirement Conventions

Each requirement has a unique identifier, priority and proposed verification method.

| Priority | Meaning |
|---|---|
| Must | Essential for the proposed MVP |
| Should | Important quality objective |
| Could | Desirable future improvement |

All thresholds and targets require approval before being treated as release acceptance criteria.

---

## 2. Performance Requirements

**Quality Attribute:** Performance

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-001 | The system shall provide visible feedback within 1 second of a user initiating a document upload, under normal operating conditions. | Must | UI performance testing |
| NFR-002 | The system shall complete analysis of at least 90% of supported test PDF reports of up to 10 MB within 60 seconds under an agreed reference workload. | Should | Performance testing |
| NFR-003 | The system shall respond to at least 95% of ordinary non-analysis API requests within 1 second under an agreed reference workload, excluding network latency. | Should | API load testing |
| NFR-004 | The interface shall remain responsive while document analysis is in progress. | Must | UI testing |

**Note:** The 10 MB, 60-second and response-time thresholds are provisional. They must be assessed against representative financial reports and the available infrastructure.

---

## 3. Security Requirements

**Quality Attribute:** Security

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-005 | The production application shall use HTTPS for communication between users and the platform. | Must | Deployment security testing |
| NFR-006 | The system shall validate uploaded files before processing them. | Must | File validation and security tests |
| NFR-007 | The system shall protect uploaded documents against unauthorised access. | Must | Access-control testing |
| NFR-008 | The system shall not expose credentials, API keys or other secrets in frontend code or version-controlled configuration. | Must | Secret scanning and code review |
| NFR-009 | The backend shall validate untrusted inputs and handle malformed requests safely. | Must | API security testing |
| NFR-010 | Production errors shall not expose stack traces, credentials or sensitive implementation details to users. | Must | Error-handling tests |

### 3.1 Security Principles

FinScope AI should apply:

- Least-privilege access.
- Secure handling of uploaded documents.
- Input validation.
- Secure configuration management.
- Dependency vulnerability monitoring.
- Separation of development and production secrets.

---

## 4. Privacy and Data Protection

**Quality Attribute:** Privacy

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-011 | The platform shall clearly communicate how uploaded documents are processed and retained. | Must | Privacy notice review |
| NFR-012 | The system shall retain uploaded documents only for an explicitly defined and documented retention period or purpose. | Must | Data lifecycle testing |
| NFR-013 | The system shall provide a documented method for removing uploaded documents and associated analysis data when applicable. | Must | Data deletion testing |
| NFR-014 | The system shall not expose uploaded financial documents through publicly accessible storage or unrestricted endpoints. | Must | Storage and endpoint security review |
| NFR-015 | The platform shall document relevant third-party services that process uploaded financial information. | Must | Data flow and privacy review |

### 4.1 Regulatory Considerations

FinScope AI should assess its obligations under applicable privacy legislation, including South Africa's Protection of Personal Information Act (POPIA) where relevant.

The final privacy controls will depend on the types of documents processed, deployment architecture, third-party integrations and whether personal information is collected.

---

## 5. Reliability and Availability

**Quality Attribute:** Reliability

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-016 | The system shall handle unsuccessful document analysis without causing the application to crash. | Must | Failure testing |
| NFR-017 | The system shall communicate processing failures to users in understandable language. | Must | Integration testing |
| NFR-018 | The system shall prevent incomplete or failed analyses from being presented as successful results. | Must | State transition testing |
| NFR-019 | The production service should target 99% monthly availability, excluding agreed maintenance windows. | Should | Availability monitoring |
| NFR-020 | The system shall provide a documented recovery procedure for critical deployment failures. | Should | Recovery exercise |

The proposed availability target is subject to infrastructure cost and operational feasibility.

---

## 6. Usability Requirements

**Quality Attribute:** Usability

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-021 | The platform shall use clear, beginner-friendly language throughout the primary document analysis journey. | Must | Usability testing |
| NFR-022 | At least 80% of representative beginner-investor test participants should be able to complete the upload-and-review journey without assistance. | Should | Moderated usability testing |
| NFR-023 | The interface shall provide understandable feedback for user actions, errors and processing states. | Must | UI acceptance testing |
| NFR-024 | The platform shall present financial information with appropriate labels, units and reporting periods. | Must | Content and UI review |
| NFR-025 | The interface shall provide consistent navigation across the primary MVP screens. | Must | UI review |

The 80% usability target is provisional and requires a defined test sample and task procedure.

---

## 7. Accessibility Requirements

**Quality Attribute:** Accessibility

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-026 | The primary MVP user journey shall target WCAG 2.2 Level AA accessibility conformance. | Must | Accessibility audit |
| NFR-027 | Interactive controls shall be operable using a keyboard. | Must | Keyboard testing |
| NFR-028 | Important information shall not be communicated through colour alone. | Must | Accessibility review |
| NFR-029 | Form controls and error messages shall have understandable accessible labels or descriptions. | Must | Screen reader and UI testing |
| NFR-030 | Financial charts shall provide accessible labels and an alternative way to access the represented numerical values. | Must | Accessibility testing |

---

## 8. Maintainability and Testability

**Quality Attribute:** Maintainability

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-031 | The codebase shall maintain a documented separation between frontend, backend and supporting services. | Must | Architecture review |
| NFR-032 | Automated tests shall run as part of the continuous integration workflow. | Must | CI pipeline verification |
| NFR-033 | Changes to the main development branches shall pass required automated quality checks before merging. | Must | Branch protection and CI review |
| NFR-034 | Public API interfaces shall be documented and updated when their contracts change. | Must | API documentation review |
| NFR-035 | Significant architectural decisions shall be recorded using Architecture Decision Records (ADRs). | Should | Documentation review |
| NFR-036 | The project should maintain an agreed automated test coverage threshold for critical application components. | Should | Coverage reporting |

Test coverage targets should be chosen based on the importance of tested behaviour, not coverage percentage alone.

---

## 9. Scalability Requirements

**Quality Attribute:** Scalability

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-037 | The architecture should support independent scaling of document analysis workloads where practical. | Should | Architecture review |
| NFR-038 | The system shall enforce configured limits on upload size and resource-intensive processing operations. | Must | Load and boundary testing |
| NFR-039 | The platform should support future processing concurrency controls without requiring a complete redesign. | Should | Architecture review |

No specific concurrent-user capacity is committed until a reference workload and deployment environment have been established.

---

## 10. Observability Requirements

**Quality Attribute:** Observability

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-040 | The backend shall record application errors and failed analysis operations in structured or consistently formatted logs. | Must | Log inspection |
| NFR-041 | Logs shall avoid exposing uploaded document contents, credentials or unnecessary personal information. | Must | Logging security review |
| NFR-042 | The production deployment shall provide a health-check mechanism for critical application services. | Must | Deployment testing |
| NFR-043 | The platform should collect operational metrics for request failures, response times and document processing outcomes. | Should | Monitoring verification |

---

## 11. Compatibility Requirements

**Quality Attribute:** Compatibility

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-044 | The application shall support the latest stable versions of Chrome, Edge and Firefox selected for the release test matrix. | Must | Cross-browser testing |
| NFR-045 | The primary user journey shall remain usable on supported desktop and mobile viewport sizes. | Must | Responsive UI testing |
| NFR-046 | The system shall communicate when an uploaded document cannot be processed because of unsupported content or format. | Must | Document compatibility testing |

---

## 12. Financial Analysis Quality

**Quality Attribute:** Accuracy, Explainability and Trust

| ID | Non-Functional Requirement | Priority | Verification |
|---|---|---|---|
| NFR-047 | Financial figures presented as verified shall match their identified source values, units and reporting periods. | Must | Reference report comparison |
| NFR-048 | The platform shall distinguish supported financial findings from uncertain or unavailable information. | Must | Analysis evaluation |
| NFR-049 | Financial explanations shall avoid unsupported investment recommendations or guarantees. | Must | Content evaluation |
| NFR-050 | The team shall evaluate extraction and analysis accuracy using a representative set of financial reports before release. | Must | Evaluation dataset testing |
| NFR-051 | The platform should provide sufficient context for users to understand the limitations of AI-generated financial explanations. | Should | Usability and content review |

---

## 13. Quality Attribute Overview

```mermaid
flowchart TD
    A["FinScope AI Quality Requirements"]

    A --> B["Performance"]
    A --> C["Security and Privacy"]
    A --> D["Reliability"]
    A --> E["Usability and Accessibility"]
    A --> F["Maintainability"]
    A --> G["Scalability"]
    A --> H["Observability"]
    A --> I["Compatibility"]
    A --> J["Financial Analysis Quality"]

    classDef root fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef group fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B

    class A root
    class B,C,D,E,F,G,H,I,J group
```

---

## 14. Verification and Approval

Before these requirements become release commitments, the team should:

1. Review proposed quality targets against available resources.
2. Define representative financial reports and test workloads.
3. Confirm the intended deployment environment.
4. Establish appropriate automated and manual testing procedures.
5. Assign ownership of each requirement.
6. Approve measurable release acceptance thresholds.

Requirements should be tracked as Proposed, Approved, Implemented or Verified.

---

## 15. Related Documentation

- [Product Vision](../product/vision.md)
- [MVP Scope](../product/mvp-scope.md)
- [Functional Requirements](functional.md)
- [User Stories](../ux/user-stories.md)