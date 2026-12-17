# Architecture Decision Records

**Product:** FinScope AI  
**Document Status:** Draft  
**Architecture:** Angular 19 (Frontend) + FastAPI (Backend)

---

## 1. Purpose

Architecture Decision Records (ADRs) document significant technical decisions made during the development of FinScope AI.

Each record explains the context, selected approach, alternatives considered, consequences and current status of a decision.

ADRs provide a historical record of architectural decisions and help ensure that technical decisions remain consistent with the product's requirements and long-term direction.

## 2. ADR Format

Each architectural decision follows this structure:

- **ID:** Unique identifier.
- **Title:** Short description of the decision.
- **Status:** Proposed, Accepted, Deprecated or Superseded.
- **Context:** Problem or requirement motivating the decision.
- **Decision:** Selected technical approach.
- **Alternatives:** Other approaches considered.
- **Consequences:** Benefits, limitations and trade-offs.

---

## ADR-001: Use Angular for the Frontend

**Status:** Accepted

### Context

FinScope AI requires a web interface that allows users to upload financial reports, interact with analysis results and understand financial information.

The frontend should support reusable components, API integration and maintainable application development.

### Decision

Use Angular 19 as the frontend framework.

### Alternatives

- React
- Vue.js

Angular was selected because it provides an integrated framework with built-in routing, dependency injection, HTTP integration and structured application development. React and Vue are also viable alternatives, but Angular offers a more opinionated application structure.

### Consequences

**Benefits**

- Component-based application structure.
- TypeScript support.
- Dependency injection.
- Built-in routing and HTTP integration capabilities.
- Support for structured application development.

**Trade-offs**

- Framework concepts introduce a learning curve.
- Angular applications require attention to bundle size and build configuration.

---

## ADR-002: Use FastAPI for the Backend

**Status:** Accepted

### Context

FinScope AI requires a backend capable of accepting financial documents, processing PDF content and exposing functionality to the frontend.

Python provides access to document-processing, data-analysis and AI-related libraries.

### Decision

Use FastAPI with Python for backend development.

### Alternatives

- Django
- Flask
- Spring Boot

### Consequences

**Benefits**

- Python ecosystem for document processing and AI integration.
- Pydantic-based data validation.
- Automatic OpenAPI generation.
- Support for asynchronous endpoints.
- Clear API development patterns.
- Integration with data-processing and machine-learning libraries.

**Trade-offs**

- CPU-intensive processing may require dedicated workers or background processing.
- Application structure must be designed and maintained by the development team.
- External AI integrations introduce additional dependencies and operational costs.

---

## ADR-003: Use OpenAPI for API Contracts

**Status:** Proposed

### Context

The Angular frontend and FastAPI backend require consistent API definitions.

Manually maintaining endpoint documentation separately from the backend creates a risk of documentation becoming outdated.

### Decision

Use FastAPI-generated OpenAPI specifications as the primary technical API contract.

Use Swagger UI for interactive API exploration and testing.

Use MkDocs to document API conventions, architectural decisions and integration guidance.

### Alternatives

- Manually maintained Markdown API documentation.
- Independently maintained OpenAPI YAML files.
- API documentation maintained only in an API testing tool.

### Consequences

**Benefits**

- API documentation generated from application definitions.
- Interactive endpoint testing through Swagger UI.
- Standardised request and response schemas.
- Potential generation of typed Angular API clients.

**Trade-offs**

- API documentation quality depends on accurate route definitions and schemas.
- Generated contracts require validation and compatibility testing.
- Backend changes can introduce breaking API changes.

---

## ADR-004: Use Supabase for Database and File Storage

**Status:** Accepted

### Context

FinScope AI allows users to upload company annual reports and financial documents for analysis.

The application needs a reliable way to store uploaded PDF documents and persist information generated during the analysis process.

Using separate database and file-storage providers would introduce additional infrastructure and integration complexity.

### Decision

Use Supabase for both its relational database and file storage.

- Supabase PostgreSQL will store user information, document metadata, processing statuses, extracted financial metrics and analysis results.
- Supabase Storage will store original uploaded PDF documents in a private storage bucket.
- FastAPI will manage file validation, uploads, document processing and database interactions.
- Angular will communicate with FastAPI through the application's API.

The initial maximum PDF upload size will be 20 MB.

### Alternatives

- Cloudflare R2 combined with a separate PostgreSQL provider.
- Firebase Storage combined with a separate relational database.
- Self-managed PostgreSQL and file storage.

### Consequences

**Benefits**

- PostgreSQL and file storage are available through one platform.
- Reduces infrastructure management and integration complexity.
- Provides a foundation for document ownership and access control.
- Supports structured financial data and analysis history.
- Provides integration opportunities with Supabase Auth.

**Trade-offs and considerations**

- The free storage allowance is limited.
- Supabase availability and free-tier restrictions affect the application.
- Private file access and user permissions must be implemented securely.
- Storage capacity and usage must be monitored as the application grows.

### Security Considerations

- Uploaded documents must remain private.
- Supabase service-role credentials must only be accessible to the backend.
- File ownership must be verified before documents can be accessed or deleted.
- File type and size must be validated before storage.

---

## ADR-005: Adopt a Hybrid AI Architecture for Intelligent Financial Analysis

**Status:** Accepted

### Context

FinScope AI aims to help beginner investors understand company financial reports and make more informed decisions when researching companies.

AI should be a central product capability rather than simply a mechanism for rewriting financial figures into plain language.

The application should be capable of identifying financial patterns, investigating unusual changes, generating insights, answering questions about financial reports and supporting financial literacy.

However, AI-generated financial information must be reliable, explainable and grounded in the source documents.

Relying entirely on a Large Language Model (LLM) for financial calculations and analysis introduces risks such as hallucinations, inaccurate calculations and unsupported conclusions.

### Decision

Adopt a hybrid AI architecture combining deterministic financial calculations, AI-powered analysis and evidence retrieval.

The architecture will separate responsibilities:

**1. Deterministic Financial Analysis**

Use Python to perform numerical calculations, including:

- Financial ratio calculations.
- Percentage changes.
- Historical comparisons.
- Financial trend calculations.
- Other quantitative financial measures.

**2. AI-Powered Financial Intelligence**

Integrate Large Language Models to support intelligent financial analysis, including:

- Identifying unusual financial movements.
- Discovering patterns and potential relationships between financial metrics.
- Investigating possible financial risks and opportunities.
- Generating contextual financial insights.
- Answering questions about uploaded financial reports.
- Supporting interactive financial exploration.

**3. Evidence Retrieval and Grounding**

Use document retrieval techniques, including Retrieval-Augmented Generation (RAG), to provide relevant report content and extracted financial information to AI models.

AI-generated findings should reference supporting information from the uploaded documents wherever possible.

**4. AI Evaluation and Experimentation**

Develop an AI evaluation framework to experiment with:

- Different AI models and providers.
- Prompt engineering techniques.
- Model comparison and evaluation.
- Financial reasoning and accuracy.
- Evidence grounding and hallucination detection.
- Explanation quality and consistency.
- Fine-tuning techniques where appropriate.

AI model selection and experimentation will remain flexible so that different approaches can be evaluated without changing the overall financial analysis architecture.

### Alternatives

- **Direct LLM Processing:** Send extracted document content directly to an LLM and request financial analysis.
- **RAG-Only Approach:** Rely primarily on document retrieval and LLM-generated responses.
- **Traditional Financial Analysis Only:** Use deterministic calculations without AI-powered financial intelligence.

### Consequences

**Benefits**

- Makes AI a central capability of the product.
- Combines numerical accuracy with AI-powered financial reasoning.
- Supports interactive financial research and document-based questions.
- Creates opportunities for experimentation with AI models and techniques.
- Provides a foundation for more advanced intelligent features.
- Allows the AI provider to be changed without redesigning the financial calculation engine.

**Trade-offs and considerations**

- AI-generated insights may contain inaccurate or unsupported conclusions.
- Document extraction quality directly affects downstream AI analysis.
- LLM usage introduces API costs, latency and provider dependencies.
- RAG introduces additional retrieval and indexing complexity.
- AI outputs require systematic evaluation and validation.
- Fine-tuning requires suitable datasets, evaluation and additional resources.

### Initial AI Feature Direction

Potential AI-powered features include:

- Financial Detective: Investigating unusual financial movements.
- Ask FinScope: Interactive financial research and report-based question answering.
- AI Trend Investigator: Identifying financial patterns across reporting periods.
- AI Financial Learning Challenge: Generating interactive learning activities from financial reports.
- AI Risk and Opportunity Explorer: Highlighting financial indicators that deserve further investigation.
- What-If Financial Explorer: Exploring hypothetical financial scenarios using deterministic calculations.

These features will be prioritised through product requirements and MVP planning.

---

## ADR-006: Use Managed Hosting and Containerised Deployment

**Status:** Accepted

### Context

FinScope AI consists of multiple application components, including an Angular frontend, FastAPI backend, background processing workers and Supabase-managed services.

The application requires a deployment approach that supports maintainability, reproducible environments, security and future scalability.

Managing all infrastructure independently would introduce unnecessary operational complexity during initial development.

### Decision

Adopt a managed deployment approach combined with Docker containerisation and GitHub Actions for Continuous Integration and Continuous Deployment (CI/CD).

The proposed deployment arrangement is:

- Angular frontend: Static hosting platform.
- FastAPI backend: Managed application hosting using Docker.
- Background workers: Separately deployed containerised processes.
- Database and file storage: Supabase-managed services.
- CI/CD: GitHub Actions.

Development and production environments will be separated.

Environment variables and secrets management will be used to protect sensitive configuration and credentials.

### Alternatives

- Self-managed cloud virtual machine using Docker and Nginx.
- Fully serverless deployment.
- Platform-specific deployment without containerisation.

### Consequences

**Benefits**

- Reduces infrastructure administration.
- Supports consistent deployment environments.
- Allows backend API and background workers to be deployed independently.
- Supports automated testing and deployment through CI/CD.
- Provides flexibility to change hosting providers.
- Simplifies initial infrastructure management.

**Trade-offs and considerations**

- Managed hosting providers may impose free-tier restrictions.
- Hosting costs may increase as usage grows.
- Provider-specific features can introduce vendor dependency.
- Deployment configuration, monitoring and secrets management still require careful implementation.

---

## ADR-007: Use Asynchronous Background Processing with Celery and Redis

**Status:** Accepted

### Context

Financial document processing can involve multiple time-consuming operations, including PDF extraction, financial data structuring, numerical calculations, evidence retrieval and AI analysis.

Executing the entire process within a single synchronous API request may result in long response times, request timeouts and poor user experience.

The application requires a mechanism for processing long-running analysis tasks independently of incoming API requests.

### Decision

Use asynchronous background processing through a dedicated worker and task queue.

Adopt:

- **Celery:** Background task execution and worker management.
- **Redis:** Message broker and job queue.
- **FastAPI:** Receives requests, validates documents and submits processing jobs.
- **Supabase PostgreSQL:** Stores persistent document and analysis statuses and results.

The proposed workflow is:

1. User uploads a financial document.
2. FastAPI validates and stores the document.
3. FastAPI creates an analysis job.
4. The job is submitted to Redis.
5. A Celery worker retrieves and processes the job.
6. The worker performs document extraction, financial calculations and AI analysis.
7. Processing results and statuses are saved in PostgreSQL.
8. Angular retrieves and displays the analysis results.

Analysis statuses will include:

- PENDING
- PROCESSING
- COMPLETED
- FAILED

The implementation should also consider retries, duplicate job submissions, worker failures and recovery after interruptions.

### Alternatives

- Synchronous processing within FastAPI request handlers.
- FastAPI BackgroundTasks for lightweight background operations.
- Other task queue solutions such as RQ or Dramatiq.

### Consequences

**Benefits**

- Prevents long-running analysis from blocking API requests.
- Improves user experience during document processing.
- Separates API responsibilities from background execution.
- Supports independent worker scaling.
- Provides a foundation for retry and failure-handling mechanisms.
- Supports more complex AI and document-processing workflows.

**Trade-offs and considerations**

- Introduces additional infrastructure and deployment complexity.
- Redis and Celery require configuration and monitoring.
- Job execution must account for retries and duplicate processing.
- Background tasks need persistent status tracking.
- Worker resource consumption must be monitored.

---

## ADR-008: Use Supabase Auth for User Authentication

**Status:** Accepted

### Context

FinScope AI allows users to upload financial reports and generate analysis results.

Uploaded documents and analysis history should be associated with individual users.

The application must prevent users from accessing documents and analysis results belonging to other users.

Implementing authentication and authorisation independently would introduce additional security and development responsibilities.

### Decision

Use Supabase Auth for user authentication and identity management.

The proposed implementation will include:

- User registration and login.
- Supabase-managed authentication.
- JWT-based authentication for protected API requests.
- Token validation within FastAPI.
- User-specific document ownership.
- PostgreSQL Row Level Security (RLS) policies.
- Private Storage bucket access policies.

FastAPI will validate authenticated requests and enforce application-level authorisation.

Database and storage policies will provide additional access protection.

### Alternatives

- Custom authentication implemented within FastAPI.
- Third-party identity providers.
- No authentication for the initial MVP.

### Consequences

**Benefits**

- Reduces the complexity of implementing authentication from scratch.
- Integrates with the existing Supabase architecture.
- Supports user identity and document ownership.
- Provides a foundation for user-specific analysis history.
- Supports database and storage access policies.

**Trade-offs and considerations**

- Introduces dependency on Supabase Auth.
- Authentication and authorisation require careful integration between Angular, FastAPI and Supabase.
- JWT validation and token lifecycle management must be handled correctly.
- RLS and storage policies require thorough security testing.

### Security Considerations

- Authentication must be enforced on protected backend endpoints.
- Users must only access their own documents and analysis results.
- Supabase service-role credentials must never be exposed to the frontend.
- Database and storage permissions must be tested independently of frontend access restrictions.

---

## 3. Architecture Decision Summary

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

## 4. Related Documentation

- [Software Architecture Overview](overview.md)
- [API Contracts](api-contracts.md)
- [Functional Requirements](../requirements/functional.md)
- [Non-Functional Requirements](../requirements/non-functional.md)