# Software Architecture Specification

**Product:** FinScope AI  
**Document ID:** SAS-001  
**Version:** 0.1  
**Status:** Draft — Architecture under review  
**Target Release:** MVP

---

## 1. Introduction

### 1.1 Purpose

This document describes the software architecture of FinScope AI, including its major components, responsibilities, interactions and architectural considerations.

The architecture aims to support the product's functional requirements while addressing important quality attributes such as security, maintainability, performance, reliability and usability.

### 1.2 Scope

This specification covers:

- System context
- High-level application architecture
- Frontend and backend responsibilities
- Document processing and analysis
- Major data flows
- Architecture constraints
- Proposed architectural improvements

### 1.3 Architectural Approach

FinScope AI follows a web application architecture with a separate frontend and backend.

The frontend provides the user interface, while the backend handles document processing and financial analysis operations.

The internal implementation and deployment architecture will be documented further as development progresses.

---

## 2. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Angular 19 | Web user interface |
| Backend | Python with FastAPI | Backend API and application logic |
| Document Processing | Python PDF processing libraries | Extract information from uploaded financial reports |
| Data Visualisation | Chart.js | Display financial information visually |
| Documentation | MkDocs with Material | Product and technical documentation |
| Version Control | Git and GitHub | Source control and collaboration |
| Continuous Integration | GitHub Actions / existing CI workflows | Automated quality checks, subject to repository verification |

The selection of persistent storage, authentication, AI model providers and production infrastructure remains to be documented.

---

## 3. System Context — C1

### 3.1 Overview

The System Context diagram shows FinScope AI as a single system and identifies its primary user.

The primary user is a beginner investor who uploads financial reports and reviews financial explanations.

### 3.2 System Context Diagram

```mermaid
flowchart LR
    U["Beginner Investor"]
    S["FinScope AI<br/>Financial Report Understanding Platform"]
    R["Company Financial Report<br/>PDF Document"]

    U -->|"Uploads and reviews reports"| S
    R -->|"Provided by user"| S
    S -->|"Financial summaries, metrics and explanations"| U

    classDef user fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef system fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B
    classDef document fill:#FFF4D6,stroke:#FFBF0B,color:#1E1B4B

    class U user
    class S system
    class R document
```

The uploaded financial report is shown as an input artifact rather than an independently operating external system.

External AI providers or other integrations will be added when their interfaces and responsibilities are confirmed.

---

## 4. Container Architecture — C2

### 4.1 Overview

The known application architecture contains two primary software containers:

1. **Frontend Application:** Angular-based user interface.
2. **Backend Application:** FastAPI-based application responsible for document processing and analysis.

The following diagram illustrates the high-level interaction between these containers.

### 4.2 Container Diagram

```mermaid
flowchart TB
    U["Beginner Investor"]

    subgraph FS["FinScope AI"]
        FE["Angular 19 Frontend<br/>User Interface"]
        API["FastAPI Backend<br/>Application API"]
        PDF["PDF Processing<br/>Document Extraction"]
        ANALYSIS["Financial Analysis<br/>Application Logic"]
    end

    U -->|"Uses web application"| FE
    FE -->|"HTTP API requests"| API
    API -->|"Processes uploaded reports"| PDF
    PDF -->|"Extracted document content"| ANALYSIS
    ANALYSIS -->|"Analysis results"| API
    API -->|"API responses"| FE

    classDef frontend fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef backend fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B
    classDef processing fill:#FFF4D6,stroke:#FFBF0B,color:#1E1B4B

    class FE frontend
    class API backend
    class PDF,ANALYSIS processing
```

PDF processing and financial analysis are shown as responsibilities within the backend, not independently deployed services.

Their exact module boundaries must be verified against the source code.

---

## 5. Frontend Architecture

### 5.1 Technology

The frontend is developed using Angular 19.

### 5.2 Responsibilities

The frontend is responsible for:

- Presenting the user interface.
- Allowing users to select and upload financial reports.
- Communicating with the backend API.
- Displaying processing feedback.
- Presenting available analysis results.
- Providing accessible financial explanations and visualisations.

These are architectural responsibilities; some may still require implementation.

### 5.3 Design Considerations

The frontend should aim for:

- Separation of UI components and API communication logic.
- Reusable components.
- Clear loading, success and error states.
- Responsive layouts.
- Accessible interactions.
- Consistent application styling.

---

## 6. Backend Architecture

### 6.1 Technology

The backend uses Python and FastAPI.

### 6.2 Responsibilities

The backend is responsible for:

- Accepting supported document uploads.
- Validating incoming requests.
- Processing PDF documents.
- Extracting financial report content.
- Performing available financial analysis operations.
- Returning structured responses to the frontend.
- Handling application errors.

### 6.3 Known Prototype Interfaces

The prototype has previously used the following API endpoints:

| Method | Endpoint | Intended Purpose |
|---|---|---|
| POST | `/upload` | Submit a document for upload |
| GET | `/analyse/{filename}` | Request analysis of an uploaded document |

These endpoints are historical prototype references. Their current request formats, responses and behaviour require verification before they are treated as approved API contracts.

---

## 7. Document Processing and Analysis

### 7.1 Overview

Document processing is a central capability of FinScope AI.

The system must transform uploaded financial documents into information that can be presented in a more understandable format.

### 7.2 Proposed Processing Flow

```mermaid
flowchart TD
    A["User Selects PDF"]
    B["Frontend Upload Request"]
    C["Backend File Validation"]
    D{"Valid File?"}
    E["Return Validation Error"]
    F["PDF Content Extraction"]
    G["Financial Analysis"]
    H{"Analysis Successful?"}
    I["Return Analysis Error"]
    J["Return Structured Results"]
    K["Frontend Presents Results"]

    A --> B --> C --> D
    D -->|No| E
    D -->|Yes| F --> G --> H
    H -->|No| I
    H -->|Yes| J --> K

    classDef action fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef decision fill:#FFF4D6,stroke:#FB5607,color:#1E1B4B
    classDef error fill:#FFE4ED,stroke:#FF006E,color:#1E1B4B

    class A,B,C,F,G,J,K action
    class D,H decision
    class E,I error
```

This represents the intended processing workflow. The exact implementation sequence and error-handling behaviour must be confirmed through code review.

---

## 8. Architecture Quality Attributes

The architecture must consider the following quality attributes.

| Quality Attribute | Architectural Consideration |
|---|---|
| Performance | Avoid blocking the user interface during document processing. |
| Security | Validate uploads and protect document contents. |
| Privacy | Define how documents are processed, retained and deleted. |
| Reliability | Handle processing failures and incomplete results safely. |
| Maintainability | Separate responsibilities and keep components testable. |
| Scalability | Allow document processing capacity to evolve with demand. |
| Observability | Provide meaningful application logs and health information. |
| Accessibility | Ensure financial information is understandable and usable. |
| Accuracy | Preserve financial values, units, reporting periods and source information. |

Detailed quality requirements are defined in the Non-Functional Requirements Specification.

---

## 9. Architectural Constraints

The initial architecture is influenced by:

- The use of Angular and FastAPI.
- PDF financial reports as the initial document format.
- The need to provide understandable financial explanations.
- The importance of traceable financial information.
- Available development and deployment resources.
- The need to evolve the prototype without unnecessary complexity.

The MVP should avoid introducing additional infrastructure without a demonstrated requirement.

---

## 10. Architectural Decisions to Be Confirmed

The following decisions require further investigation.

| Decision Area | Question |
|---|---|
| Document Storage | Where and for how long should uploaded PDFs be stored? |
| Analysis Processing | Should analysis remain synchronous or use background jobs? |
| AI Integration | Which model or service will provide financial explanations? |
| Persistence | Does the MVP require a database? |
| Authentication | Is user authentication necessary for the first release? |
| Deployment | Where will the frontend and backend be hosted? |
| Source Verification | How will extracted findings retain their source references? |
| Error Handling | How will partial extraction and analysis failures be represented? |

These questions will inform future Architecture Decision Records (ADRs).

---

## 11. Future Architecture Documentation

The following documentation will be developed as implementation details are confirmed:

- C3 frontend component architecture.
- C3 backend component architecture.
- API contracts and response schemas.
- Data models.
- Deployment architecture.
- Architecture Decision Records.
- Security and data flow diagrams.

---

## 12. Related Documentation

- [Product Vision](../product/vision.md)
- [MVP Scope](../product/mvp-scope.md)
- [Functional Requirements](../requirements/functional.md)
- [Non-Functional Requirements](../requirements/non-functional.md)
- [User Journeys](../ux/user-journeys.md)