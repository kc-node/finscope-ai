# Architecture Decision Records

**Product:** FinScope AI  
**Document Status:** Draft  
**Architecture:** Angular (Frontend) + FastAPI (Backend)

## 1. Purpose

Architecture Decision Records (ADRs) document significant technical decisions made during the development of FinScope AI.
Each record explains the context, selected approach, alternatives, consequences and current status of a decision.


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


### Alternatives to Evaluate

- React
- Vue.js

React is a UI library and Vue is a framework where Angular is an all in one platform, suitable for applications with a sizeable teams where strict architecuture and maintenance is a important goal. 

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

**Status:** Existing choice — rationale pending review

### Context

FinScope AI requires a backend capable of accepting financial documents, processing PDF content and exposing functionality to the frontend.

Python provides access to document processing and AI-related libraries.

### Decision

Use FastAPI with Python for backend development.

### Alternatives to Evaluate

- Django
- Flask
- Spring Boot

### Consequences

**Benefits**

- Python ecosystem for document processing.
- Pydantic-based data validation.
- Automatic OpenAPI generation.
- Support for asynchronous endpoints.
- Clear API development patterns.

**Trade-offs**

- CPU-intensive processing may require workers or background processing.
- Application structure must be designed and maintained by the development team.

---

## ADR-003: Use OpenAPI for API Contracts

**Status:** Proposed

### Context

The Angular frontend and FastAPI backend require consistent API definitions.

Manually maintaining endpoint documentation separately from the backend creates a risk of documentation becoming outdated.

### Decision

Use FastAPI-generated OpenAPI specifications as the primary technical API contract.

Use Swagger UI for interactive API exploration and testing.

Use MkDocs to document API conventions and architectural decisions.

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

## 3. Pending Architecture Decisions

| ADR | Decision Area | Key Question |
|---|---|---|
| ADR-004 | Document Storage | How should uploaded PDFs and analysis results be stored and deleted? |
| ADR-005 | AI Integration | Which AI processing approach best supports reliable financial explanations? |
| ADR-006 | Deployment | Where and how should FinScope AI services be deployed? |
| ADR-007 | Background Processing | Should long-running financial analysis execute asynchronously in background workers? |
| ADR-008 | Authentication | Does the MVP require user accounts and authentication? |

These decisions will be documented individually as their requirements and technical constraints become clearer.

## 4. Related Documentation

- [Software Architecture Overview](overview.md)
- [API Contracts](api-contracts.md)
- [Functional Requirements](../requirements/functional.md)
- [Non-Functional Requirements](../requirements/non-functional.md)