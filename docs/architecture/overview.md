# Software Architecture Specification

**Product:** FinScope AI  
**Document ID:** SAS-001  
**Version:** 0.2  
**Status:** Draft — Architecture under review  
**Target Release:** MVP

---

## 1. Introduction

### 1.1 Purpose

This document describes the software architecture of FinScope AI, including its major components, responsibilities, interactions and architectural considerations.

The architecture aims to support the product's functional requirements while addressing important quality attributes such as security, maintainability, performance, reliability, accuracy and usability.

### 1.2 Scope

This specification covers:

- System context.
- High-level application architecture.
- Frontend and backend responsibilities.
- AI-powered financial analysis.
- Document processing and background execution.
- Database and file storage.
- Authentication and authorisation.
- Major data flows.
- Deployment architecture.
- Architecture constraints and quality attributes.

### 1.3 Architectural Approach

FinScope AI follows a web application architecture with a separate frontend and backend.

The frontend provides the user interface, while the backend handles application logic, document processing, financial calculations and AI integration.

The architecture adopts a hybrid AI approach, combining deterministic financial calculations with AI-powered financial intelligence and evidence retrieval.

Long-running document analysis is designed to execute asynchronously through dedicated background workers.

Supabase provides the planned database, file storage and authentication services.

The architecture is documented as a target design. Individual components and integrations must be verified during implementation.

---

## 2. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Angular 19 | Web user interface |
| Backend | Python with FastAPI | Backend API and application logic |
| Document Processing | Python PDF processing libraries | Extract information from uploaded financial reports |
| Financial Analysis | Python | Calculate financial ratios, trends and percentage changes |
| AI Integration | LLM provider (to be evaluated) | Intelligent financial analysis and interactive AI features |
| Evidence Retrieval | RAG / document retrieval techniques | Ground AI-generated insights in financial reports |
| Background Processing | Celery | Execute long-running analysis tasks |
| Message Broker | Redis | Queue and distribute background jobs |
| Database | Supabase PostgreSQL | Store users, documents, financial metrics and analysis results |
| File Storage | Supabase Storage | Store uploaded PDF documents |
| Authentication | Supabase Auth | User authentication and identity management |
| Data Visualisation | Chart.js | Display financial information visually |
| Documentation | MkDocs with Material | Product and technical documentation |
| Version Control | Git and GitHub | Source control and collaboration |
| Continuous Integration | GitHub Actions | Automated quality checks and deployment workflows |
| Containerisation | Docker | Package backend and worker services |
| Deployment | Managed hosting platforms | Host frontend, backend and background workers |

The specific AI provider, model and hosting providers remain subject to evaluation.

---

## 3. System Context — C1

### 3.1 Overview

The System Context diagram shows FinScope AI as a single system and identifies its primary user and external dependencies.

The primary user is a beginner investor who uploads financial reports, investigates company performance and interacts with AI-powered financial insights.

### 3.2 System Context Diagram

```mermaid
flowchart LR
    U["Beginner Investor"]
    S["FinScope AI<br/>AI-Powered Financial Research and Learning Platform"]
    R["Company Financial Report<br/>PDF Document"]
    AI["External AI Model Provider"]

    U -->|"Uploads reports and explores insights"| S
    R -->|"Provided by user"| S
    S -->|"Financial analysis, AI insights and learning features"| U
    S <-->|"AI requests and responses"| AI

    classDef user fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef system fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B
    classDef document fill:#FFF4D6,stroke:#FFBF0B,color:#1E1B4B
    classDef external fill:#FFE4ED,stroke:#FF006E,color:#1E1B4B

    class U user
    class S system
    class R document
    class AI external
```

The uploaded financial report is an input artifact rather than an independently operating external system.

The external AI model provider represents a planned integration. Its specific provider and model have not yet been selected.

---

## 4. Container Architecture — C2

### 4.1 Overview

The target application architecture consists of several independently deployable applications and supporting services.

The primary containers and external services are:

1. **Angular Frontend:** Provides the user interface.
2. **FastAPI Backend:** Handles API requests, authentication validation and application logic.
3. **Celery Worker:** Executes long-running document processing and financial analysis tasks.
4. **Redis:** Acts as the message broker and background job queue.
5. **Supabase PostgreSQL:** Stores structured application data.
6. **Supabase Storage:** Stores uploaded PDF documents.
7. **Supabase Auth:** Manages user authentication.
8. **External AI Provider:** Provides LLM capabilities for intelligent financial analysis.

PDF extraction, financial calculations and AI orchestration are internal responsibilities of the backend and worker rather than independently deployed application containers.

### 4.2 Container Diagram

```mermaid
flowchart TB
    U["Beginner Investor"]

    subgraph FS["FinScope AI"]
        FE["Angular 19 Frontend<br/>User Interface"]
        API["FastAPI Backend<br/>Application API and Business Logic"]
        WORKER["Celery Worker<br/>Document Processing and AI Analysis"]
    end

    REDIS["Redis<br/>Message Broker and Job Queue"]

    subgraph SB["Supabase Platform"]
        AUTH["Supabase Auth<br/>Authentication"]
        DB[("Supabase PostgreSQL<br/>Application Data")]
        STORAGE[("Supabase Storage<br/>Private PDF Files")]
    end

    AI["External AI Provider<br/>LLM Services"]

    U -->|"Uses web application"| FE
    FE -->|"HTTPS API requests"| API
    FE -->|"Authentication"| AUTH
    API -->|"Validates JWT"| AUTH
    API -->|"Creates analysis jobs"| REDIS
    REDIS -->|"Distributes jobs"| WORKER
    API -->|"Reads and writes application data"| DB
    API -->|"Manages document access"| STORAGE
    WORKER -->|"Retrieves and stores document data"| STORAGE
    WORKER -->|"Reads and writes analysis results"| DB
    WORKER <-->|"AI requests and responses"| AI
    DB -->|"Document and analysis status"| API
    API -->|"API responses"| FE

    classDef frontend fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef backend fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B
    classDef infrastructure fill:#FFF4D6,stroke:#FFBF0B,color:#1E1B4B
    classDef external fill:#FFE4ED,stroke:#FF006E,color:#1E1B4B

    class FE frontend
    class API,WORKER backend
    class REDIS,DB,STORAGE,AUTH infrastructure
    class AI external
```

### 4.3 Container Responsibilities

| Container / Service | Responsibilities |
|---|---|
| Angular Frontend | User interface, document uploads, authentication screens, analysis presentation and AI interactions |
| FastAPI Backend | API endpoints, request validation, authentication verification, business logic and job creation |
| Celery Worker | PDF extraction, financial calculations, evidence retrieval and AI-powered analysis |
| Redis | Message brokering and distribution of background processing jobs |
| Supabase PostgreSQL | Persistent application data, document metadata, analysis statuses and results |
| Supabase Storage | Private storage of uploaded financial reports |
| Supabase Auth | User identity, registration and authentication |
| External AI Provider | LLM-based financial reasoning, insight generation and interactive question answering |

### 4.4 Architectural Boundaries

The FastAPI backend and Celery worker are separate runtime processes, but they may share the same Python application codebase.

PDF processing, financial calculations and AI integration are internal modules and services within the backend application architecture.

Supabase provides managed services rather than application containers maintained directly by the development team.

---

## 5. Frontend Architecture

### 5.1 Technology

The frontend is developed using Angular 19.

### 5.2 Responsibilities

The frontend is responsible for:

- Presenting the user interface.
- Providing user registration and login interfaces.
- Allowing users to select and upload financial reports.
- Communicating with the backend API.
- Displaying document processing feedback.
- Presenting financial metrics and analysis results.
- Providing interactive AI-powered financial research features.
- Displaying charts and financial trends.
- Providing accessible financial learning experiences.
- Allowing users to explore and revisit available analysis results.

### 5.3 Design Considerations

The frontend should aim for:

- Separation of UI components and API communication logic.
- Reusable components.
- Clear loading, success and error states.
- Responsive layouts.
- Accessible interactions.
- Consistent application styling.
- Secure authentication and session handling.
- Clear presentation of AI-generated insights and their supporting evidence.

The frontend must not be responsible for enforcing security independently. Protected resources must also be secured by the backend, database and storage policies.

---

## 6. Backend Architecture

### 6.1 Technology

The backend uses Python and FastAPI.

### 6.2 Responsibilities

The backend is responsible for:

- Exposing application API endpoints.
- Accepting supported document uploads.
- Validating incoming requests and files.
- Verifying authentication tokens.
- Enforcing application-level authorisation.
- Managing document storage operations.
- Creating background processing jobs.
- Retrieving document and analysis information.
- Managing communication with the database and external AI services.
- Returning structured responses to the frontend.
- Handling application errors.

### 6.3 Internal Backend Responsibilities

The backend application should separate responsibilities into logical modules.

| Module | Responsibility |
|---|---|
| API Layer | Defines HTTP endpoints and request/response schemas |
| Authentication | Validates user identity and access permissions |
| Document Management | Handles uploads, metadata and document ownership |
| PDF Processing | Extracts text, tables and source references |
| Financial Analysis | Performs numerical calculations and financial comparisons |
| AI Integration | Coordinates LLM requests and AI-generated insights |
| Evidence Retrieval | Retrieves relevant report content to ground AI responses |
| Analysis Management | Tracks analysis jobs and persists results |

These represent proposed logical boundaries. Their exact implementation should be determined through the backend component design.

### 6.4 Known Prototype Interfaces

The prototype has previously used the following API endpoints:

| Method | Endpoint | Intended Purpose |
|---|---|---|
| POST | `/upload` | Submit a document for upload |
| GET | `/analyse/{filename}` | Request analysis of an uploaded document |

These endpoints are historical prototype references. Their current request formats, responses and behaviour require verification before they are treated as approved API contracts.

---

## 7. AI-Powered Financial Analysis

### 7.1 Overview

AI is a central product capability of FinScope AI.

The application aims to help beginner investors investigate company financial performance, discover patterns, identify areas that deserve attention and understand financial information.

The architecture adopts a hybrid approach that combines deterministic financial calculations with AI-powered intelligence and evidence retrieval.

### 7.2 Hybrid AI Architecture

The solution separates financial calculations from AI-generated reasoning.

**Deterministic Financial Analysis**

Python performs numerical operations such as:

- Financial ratio calculations.
- Percentage changes.
- Historical comparisons.
- Financial trend calculations.
- Scenario calculations.

**AI-Powered Financial Intelligence**

LLMs support tasks such as:

- Identifying unusual financial movements.
- Investigating relationships between financial metrics.
- Generating contextual financial insights.
- Highlighting potential risks and opportunities.
- Answering questions about financial reports.
- Supporting interactive financial exploration.

**Evidence Retrieval**

Document retrieval techniques, including RAG, provide relevant report passages and financial information to AI models.

AI-generated findings should reference their supporting evidence wherever possible.

### 7.3 AI Processing Flow

```mermaid
flowchart TD
    A["Extracted Financial Report Content"]
    B["Structure Financial Information"]
    C["Python Financial Calculations"]
    D["Evidence Retrieval"]
    E["AI Financial Analysis"]
    F["Validate and Evaluate AI Output"]
    G["Structured Financial Insights"]
    H["Frontend Presentation"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H

    classDef action fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef ai fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B
    classDef validation fill:#FFF4D6,stroke:#FFBF0B,color:#1E1B4B

    class A,B,C,D,G,H action
    class E ai
    class F validation
```

### 7.4 AI Evaluation and Experimentation

The architecture should support systematic AI experimentation.

Areas of evaluation include:

- Prompt engineering.
- Model comparison.
- Financial reasoning accuracy.
- Numerical consistency.
- Evidence grounding.
- Hallucination detection.
- Explanation quality.
- Response consistency.
- Fine-tuning experiments where appropriate.

AI evaluation datasets should contain representative financial questions, expected answers and supporting source information.

The evaluation process should distinguish between errors caused by document extraction, numerical calculations and AI reasoning.

### 7.5 Initial AI Feature Direction

Potential AI-powered features include:

| Feature | Description |
|---|---|
| Financial Detective | Investigates unusual financial movements and identifies supporting evidence |
| Ask FinScope | Provides interactive question answering about uploaded reports |
| AI Trend Investigator | Identifies patterns across reporting periods |
| AI Financial Learning Challenge | Generates interactive learning activities based on financial reports |
| AI Risk and Opportunity Explorer | Highlights indicators that deserve further investigation |
| What-If Financial Explorer | Explores hypothetical financial scenarios using deterministic calculations |

These features will be prioritised through product requirements and MVP planning.

AI-generated conclusions must communicate uncertainty and must not present unsupported claims as established financial facts or personalised investment recommendations.

---

## 8. Document Processing and Background Execution

### 8.1 Overview

Document processing is a central capability of FinScope AI.

The system must transform uploaded financial documents into structured information that can be used for numerical analysis and AI-powered investigation.

Long-running analysis tasks are designed to execute asynchronously.

### 8.2 Background Processing Architecture

The architecture uses Celery workers and Redis for background job processing.

- FastAPI receives requests and creates analysis jobs.
- Redis acts as the message broker and queue.
- Celery workers execute document processing and financial analysis.
- Supabase PostgreSQL stores persistent processing statuses and results.

### 8.3 Proposed Processing Flow

```mermaid
flowchart TD
    A["User Selects PDF"]
    B["Angular Upload Request"]
    C["FastAPI Validates File"]
    D{"Valid File?"}
    E["Return Validation Error"]
    F["Store PDF in Supabase Storage"]
    G["Create Analysis Record"]
    H["Submit Job to Redis"]
    I["Celery Worker Retrieves Job"]
    J["Extract PDF Content"]
    K["Perform Financial Calculations"]
    L["Retrieve Supporting Evidence"]
    M["Execute AI Analysis"]
    N["Validate and Save Results"]
    O["Update Analysis Status"]
    P["Angular Displays Results"]

    A --> B --> C --> D
    D -->|No| E
    D -->|Yes| F --> G --> H --> I
    I --> J --> K
    K --> L --> M --> N --> O --> P

    classDef action fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef decision fill:#FFF4D6,stroke:#FB5607,color:#1E1B4B
    classDef error fill:#FFE4ED,stroke:#FF006E,color:#1E1B4B

    class A,B,C,F,G,H,I,J,K,L,M,N,O,P action
    class D decision
    class E error
```

### 8.4 Processing Statuses

Analysis records should support the following statuses:

| Status | Description |
|---|---|
| PENDING | Analysis job has been created and is waiting for processing |
| PROCESSING | A background worker is processing the document |
| COMPLETED | Processing and analysis have completed successfully |
| FAILED | Processing or analysis has failed |

### 8.5 Reliability Considerations

Background processing should account for:

- Job retries.
- Duplicate job submissions.
- Worker interruptions.
- Processing timeouts.
- Partial document extraction failures.
- AI provider failures.
- Persistent status tracking.
- Recovery and reprocessing of failed jobs.

---

## 9. Data Architecture and Storage

### 9.1 Overview

Supabase is the selected platform for database management, file storage and authentication.

The architecture separates structured application data from uploaded document files.

### 9.2 PostgreSQL

Supabase PostgreSQL will store structured application information, including:

- User references.
- Document metadata.
- Document ownership.
- Analysis records.
- Processing statuses.
- Extracted financial metrics.
- AI-generated insights.
- Analysis history.

The exact relational schema and entity relationships will be defined in the database design documentation.

### 9.3 Supabase Storage

Supabase Storage will store uploaded PDF financial reports.

The initial maximum PDF upload size is 20 MB.

Uploaded documents will be stored in a private bucket.

FastAPI will manage document operations and verify access permissions.

### 9.4 Data Management Considerations

- Document metadata should reference the corresponding storage path.
- Uploaded files should not be stored directly in PostgreSQL columns.
- Documents must be associated with their owners.
- Document deletion should account for associated metadata and analysis records.
- Storage capacity and usage must be monitored.
- Retention and deletion requirements must be defined.

---

## 10. Authentication and Security Architecture

### 10.1 Authentication

Supabase Auth is the selected authentication service.

It will support:

- User registration.
- User login.
- Authentication token management.
- User identity verification.

Angular will provide the authentication interface.

FastAPI will validate JWTs on protected endpoints before allowing access to user-specific resources.

### 10.2 Authorisation

The architecture must ensure that users can only access documents and analysis results they are authorised to view.

Access control will be enforced through:

- Backend authorisation checks.
- PostgreSQL Row Level Security policies.
- Supabase Storage access policies.
- Document ownership verification.

### 10.3 Security Considerations

- Uploaded documents must remain private.
- Supabase service-role credentials must only be available to trusted backend processes.
- Secrets must not be committed to source control.
- File type and size must be validated.
- Authentication tokens must be validated before protected operations.
- Database and storage permissions must be tested.
- External AI requests must be handled with appropriate privacy and data-protection considerations.

---

## 11. Deployment Architecture

### 11.1 Overview

FinScope AI will use managed hosting combined with Docker containerisation and GitHub Actions CI/CD.

This approach reduces infrastructure administration while supporting independently deployed application processes.

### 11.2 Proposed Deployment Arrangement

| Component | Deployment Approach |
|---|---|
| Angular Frontend | Managed static hosting |
| FastAPI Backend | Managed container hosting |
| Celery Worker | Separate managed container process |
| Redis | Managed Redis service or suitable hosted deployment |
| PostgreSQL | Supabase-managed database |
| File Storage | Supabase Storage |
| Authentication | Supabase Auth |
| AI Integration | External AI provider API |
| CI/CD | GitHub Actions |

The specific hosting providers and deployment regions remain subject to evaluation.

### 11.3 Deployment Considerations

- Development and production environments should be separated.
- Docker should provide reproducible backend and worker environments.
- GitHub Actions should automate appropriate testing and deployment steps.
- Secrets should be managed securely.
- Health checks and application logging should be available.
- Backend and worker processes should be independently deployable.
- Hosting limits and costs should be monitored.

---

## 12. Architecture Quality Attributes

The architecture must consider the following quality attributes.

| Quality Attribute | Architectural Consideration |
|---|---|
| Performance | Avoid blocking the user interface during document processing. |
| Security | Validate uploads and protect document contents and user accounts. |
| Privacy | Define how documents and data are processed, retained and deleted. |
| Reliability | Handle processing failures, job retries and incomplete results safely. |
| Maintainability | Separate responsibilities and keep components testable. |
| Scalability | Allow API and document-processing capacity to evolve independently. |
| Observability | Provide meaningful application logs, processing statuses and health information. |
| Accessibility | Ensure financial information is understandable and usable. |
| Accuracy | Preserve financial values, units, reporting periods and source information. |
| AI Reliability | Evaluate AI outputs for grounding, consistency and unsupported claims. |
| Usability | Provide clear feedback throughout document processing and AI interactions. |

Detailed quality requirements are defined in the Non-Functional Requirements Specification.

---

## 13. Architectural Constraints

The initial architecture is influenced by:

- The use of Angular 19 and FastAPI.
- PDF financial reports as the initial document format.
- The need to provide understandable financial information.
- The importance of traceable financial analysis.
- The requirement for AI-powered financial intelligence.
- The use of Supabase for database, storage and authentication.
- The need for asynchronous document processing.
- Available development and deployment resources.
- The need to evolve the prototype without unnecessary complexity.

The MVP should avoid introducing additional infrastructure without a demonstrated requirement.

---

## 14. Architectural Decisions and Related ADRs

The following Architecture Decision Records document the selected technical approaches.

| ADR | Decision Area | Status |
|---|---|---|
| ADR-001 | Angular Frontend | Accepted |
| ADR-002 | FastAPI Backend | Accepted |
| ADR-003 | OpenAPI API Contracts | Proposed |
| ADR-004 | Supabase Database and File Storage | Accepted |
| ADR-005 | Hybrid AI-Powered Financial Analysis | Accepted |
| ADR-006 | Managed Hosting and Containerised Deployment | Accepted |
| ADR-007 | Celery and Redis Background Processing | Accepted |
| ADR-008 | Supabase Auth | Accepted |

---

## 15. Future Architecture Documentation

The following documentation will be developed as implementation details are confirmed:

- C3 frontend component architecture.
- C3 backend component architecture.
- AI integration and evaluation architecture.
- API contracts and response schemas.
- Entity Relationship Diagram (ERD).
- Database schema.
- UML sequence diagrams for key workflows.
- Deployment architecture diagram.
- Data flow and security diagrams.
- Testing and monitoring strategy.

---

## 16. Related Documentation

- [Product Vision](../product/vision.md)
- [MVP Scope](../product/mvp-scope.md)
- [Functional Requirements](../requirements/functional.md)
- [Non-Functional Requirements](../requirements/non-functional.md)
- [Architecture Decision Records](decisions.md)
- [API Contracts](api-contracts.md)
- [User Journeys](../ux/user-journeys.md)