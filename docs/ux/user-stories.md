# User Stories

## 1. Overview

This document defines the initial user stories for FinScope AI's Minimum Viable Product (MVP).

The primary target audience is **beginner investors** who want to understand company financial reports and improve their financial literacy.

These stories are derived from our provisional primary persona, **PER-001 — The Curious Beginner Investor**.

The stories describe what users want to achieve and why, rather than prescribing technical implementation.

## 2. User Story Format

Each user story follows the standard format:

**As a** [type of user],  
**I want to** [perform an action],  
**So that** [I achieve a goal].

Each story includes:

- **Story ID:** Unique identifier.
- **User Story:** The desired user capability and its purpose.
- **Priority:** MoSCoW classification.
- **Acceptance Criteria:** Conditions that must be satisfied for the story to be considered complete.

## 3. Prioritisation Method

We use the **MoSCoW** prioritisation method.

| Priority | Meaning |
|---|---|
| Must Have | Essential for the proposed MVP. |
| Should Have | Important but can be deferred if necessary. |
| Could Have | Desirable enhancement, subject to available resources. |
| Won't Have (for now) | Explicitly excluded from the current release. |

Priorities are provisional until the MVP scope is approved.

---

## 4. MVP User Stories

### US-001 — Upload a Financial Report

**Priority:** Must Have

**User Story:**

As a beginner investor, I want to upload a company's financial report so that I can analyse its financial information without manually entering the figures.

**Acceptance Criteria:**

- The user can select and upload a PDF financial report.
- The system validates the file format and permitted file size.
- The user receives confirmation when the upload succeeds.
- The system provides an understandable error message if the upload fails.
- A successfully uploaded report can be submitted for analysis.

### US-002 — View Document Processing Status

**Priority:** Must Have

**User Story:**

As a beginner investor, I want to see the processing status of my uploaded report so that I know whether the analysis is in progress, completed or unsuccessful.

**Acceptance Criteria:**

- The user receives feedback when processing begins.
- The interface communicates whether analysis is in progress.
- The user is notified when the analysis completes.
- The user receives an understandable message if processing fails.

### US-003 — Understand Financial Performance

**Priority:** Must Have

**User Story:**

As a beginner investor, I want a plain-language summary of a company's financial performance so that I can understand its financial position without advanced accounting knowledge.

**Acceptance Criteria:**

- The system presents a readable financial summary.
- The summary uses beginner-friendly language.
- Important financial findings are clearly identified.
- The system distinguishes supported findings from unavailable or uncertain information.
- The summary is based on information extracted from the uploaded report.

### US-004 — Understand Key Financial Metrics

**Priority:** Must Have

**User Story:**

As a beginner investor, I want to identify and understand important financial metrics so that I can evaluate different aspects of a company's financial performance.

**Acceptance Criteria:**

- The system identifies relevant financial metrics available in the report.
- Each displayed metric includes a clear label and value.
- The system explains what the metric represents.
- Missing metrics are not presented as confirmed values.
- Units and reporting periods are clearly communicated.

### US-005 — Explain Financial Terminology

**Priority:** Must Have

**User Story:**

As a beginner investor, I want unfamiliar financial terms and abbreviations explained so that I can understand the language used in financial reports.

**Acceptance Criteria:**

- The system provides beginner-friendly explanations of supported financial terms.
- Explanations avoid unnecessary technical jargon.
- Abbreviations are expanded where appropriate.
- Explanations help users understand the relevance of terms to financial analysis.

### US-006 — Verify Financial Information

**Priority:** Must Have

**User Story:**

As a beginner investor, I want to trace financial figures and explanations back to the uploaded report so that I can verify the information presented.

**Acceptance Criteria:**

- Financial figures are linked to identifiable source information.
- The user can determine where a reported figure originated.
- The system does not present unsupported figures as verified.
- The user is informed when a source cannot be reliably identified.

### US-007 — Visualise Financial Performance

**Priority:** Should Have

**User Story:**

As a beginner investor, I want financial information presented through simple visualisations so that I can recognise important patterns and trends.

**Acceptance Criteria:**

- The system displays charts for supported financial data.
- Charts include clear labels and units.
- Reporting periods are identifiable.
- Visualisations accurately represent the extracted values.
- Users can understand the underlying figures without relying only on colour.

### US-008 — Understand Performance Drivers

**Priority:** Should Have

**User Story:**

As a beginner investor, I want explanations of the factors influencing a company's financial performance so that I can understand why important financial results have changed.

**Acceptance Criteria:**

- The system identifies relevant performance changes when sufficient data is available.
- Explanations distinguish reported causes from possible interpretations.
- Unsupported causal claims are avoided.
- Explanations use understandable language.

### US-009 — Ask Questions About a Report

**Priority:** Could Have

**User Story:**

As a beginner investor, I want to ask questions about an uploaded financial report so that I can explore information I do not understand.

**Acceptance Criteria:**

- The user can submit questions about the uploaded report.
- Responses use the report as their primary information source.
- The system communicates when the report does not contain sufficient information.
- Responses avoid presenting investment recommendations as definitive instructions.

### US-010 — Revisit Previous Analyses

**Priority:** Could Have

**User Story:**

As a beginner investor, I want to revisit previously analysed financial reports so that I can review what I have learned without repeating the analysis.

**Acceptance Criteria:**

- The user can access previously saved analyses.
- Analyses are associated with the correct uploaded reports.
- The system preserves relevant analysis information.
- Access to saved reports and analyses is appropriately controlled.

---

## 5. User Story Summary

| ID | User Story | Priority |
|---|---|---|
| US-001 | Upload a Financial Report | Must |
| US-002 | View Document Processing Status | Must |
| US-003 | Understand Financial Performance | Must |
| US-004 | Understand Key Financial Metrics | Must |
| US-005 | Explain Financial Terminology | Must |
| US-006 | Verify Financial Information | Must |
| US-007 | Visualise Financial Performance | Should |
| US-008 | Understand Performance Drivers | Should |
| US-009 | Ask Questions About a Report | Could |
| US-010 | Revisit Previous Analyses | Could |

## 6. Scope and Validation

These stories represent an initial proposed backlog, not a final commitment to deliver every capability in the first release.

Before implementation, the team should:

1. Review each story against the primary persona's needs.
2. Compare proposed features with the existing FinScope AI prototype.
3. Confirm the MVP's technical and delivery constraints.
4. Finalise priorities and acceptance criteria.
5. Convert approved stories into GitHub Issues.

## 7. Related Documentation

- [Primary User Persona](personas.md)
- [User Journeys](user-journeys.md)