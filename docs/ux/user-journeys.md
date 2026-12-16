# User Journeys

## 1. Overview

This document describes how FinScope AI's primary target user interacts with the platform to achieve their goals.

The purpose of user journey mapping is to understand the user's actions, goals, challenges and emotions throughout their experience.

The journey helps identify opportunities to improve the user experience and informs product requirements and feature prioritisation.

**Status:** Proposed — Requires user research and usability validation.

## 2. Primary User Journey

**Journey ID:** UJ-001  
**Journey Name:** Understanding a Company's Financial Report  
**Primary Persona:** PER-001 — The Curious Beginner Investor  
**Target Release:** MVP

### 2.1 Scenario

A beginner investor wants to research a company before making an investment decision.

They download the company's annual financial report but find it difficult to interpret the financial statements, unfamiliar terminology and large amounts of numerical information.

They discover FinScope AI and use the platform to better understand the report.

### 2.2 User Goal

To understand the company's financial performance, identify important financial indicators and improve their financial literacy.

### 2.3 Journey Stages

| Stage | User Actions | User Thoughts | Pain Points | Opportunities |
|---|---|---|---|---|
| 1. Discover | Searches for a way to understand financial reports and finds FinScope AI. | "Can this help me understand the report?" | Uncertainty about financial analysis tools. | Explain FinScope AI's purpose and capabilities clearly. |
| 2. Upload | Selects and uploads a company financial report. | "Will this report work?" | Uncertainty about supported documents and upload requirements. | Provide clear instructions, validation and feedback. |
| 3. Analyse | Starts the analysis and waits for results. | "Is the analysis working?" | Uncertainty about processing time or failure. | Display processing status and understandable error messages. |
| 4. Understand | Reviews financial summaries, metrics and explanations. | "What do these numbers tell me?" | Unfamiliar terminology and difficulty interpreting financial performance. | Present plain-language explanations and verifiable findings. |
| 5. Learn | Explores financial concepts and available visualisations. | "Why does this metric matter?" | Difficulty connecting financial concepts to real company performance. | Provide educational explanations and accessible visualisations. |
| 6. Reflect | Reviews findings and identifies areas requiring further research. | "What have I learned about this company?" | Uncertainty about what conclusions are supported by the report. | Communicate limitations and encourage informed independent research. |
---

### 2.4 User Journey Diagram

The following diagram illustrates the six stages of the proposed primary user journey.

```mermaid
flowchart LR
    A["1. Discover FinScope AI"]
    B["2. Upload Financial Report"]
    C["3. Analyse Report"]
    D["4. Understand Results"]
    E["5. Learn Financial Concepts"]
    F["6. Reflect and Research"]

    A --> B --> C --> D --> E --> F

    classDef primary fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef secondary fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B
    classDef highlight fill:#FFF4D6,stroke:#FFBF0B,color:#1E1B4B

    class A,B primary
    class C,D secondary
    class E,F highlight
```

---
### 2.5 Detailed User Flow

This flowchart illustrates the proposed interactions, decisions and error-handling paths.

```mermaid
flowchart TD
    A([Start])
    B["Open FinScope AI"]
    C["Select Financial Report"]
    D{"Valid PDF?"}
    E["Display Validation Error"]
    F["Upload Report"]
    G{"Upload Successful?"}
    H["Display Upload Error"]
    I["Process and Analyse Report"]
    J{"Analysis Successful?"}
    K["Display Analysis Error"]
    L["Display Financial Summary"]
    M["Explore Metrics and Explanations"]
    N["Verify Financial Information"]
    O["Reflect and Research Further"]
    P([End])

    A --> B --> C --> D
    D -->|No| E --> C
    D -->|Yes| F --> G
    G -->|No| H --> C
    G -->|Yes| I --> J
    J -->|No| K --> C
    J -->|Yes| L --> M --> N --> O --> P

    classDef action fill:#E8F0FF,stroke:#3A86FF,color:#1E1B4B
    classDef decision fill:#FFF4D6,stroke:#FB5607,color:#1E1B4B
    classDef error fill:#FFE4ED,stroke:#FF006E,color:#1E1B4B
    classDef terminal fill:#F2E9FF,stroke:#8338EC,color:#1E1B4B

    class B,C,F,I,L,M,N,O action
    class D,G,J decision
    class E,H,K error
    class A,P terminal
```

---

## 3. Emotional Journey

The following emotions are hypotheses based on the persona's proposed needs and challenges.

| Stage | Expected Emotion | Reason |
|---|---|---|
| Discover | Curious | The user hopes to find a simpler way to understand financial information. |
| Upload | Hopeful | The user expects the platform to make the report easier to interpret. |
| Analyse | Uncertain | The user is waiting for results and may not know what to expect. |
| Understand | Relieved | Financial information becomes easier to understand. |
| Learn | Engaged | The user develops a better understanding of financial concepts. |
| Reflect | More confident | The user can explain key findings and identify further questions. |

The desired outcome is improved understanding, not guaranteed investment confidence or financial success.

---

## 4. User Touchpoints

Touchpoints are the places where the user interacts with FinScope AI.

| Touchpoint | Purpose |
|---|---|
| Landing Page | Introduce FinScope AI and explain its value. |
| Document Upload | Allow users to submit supported financial reports. |
| Processing Interface | Communicate upload and analysis status. |
| Analysis Results | Present financial summaries and important metrics. |
| Educational Explanations | Help users understand financial terminology and concepts. |
| Source References | Help users verify financial information against the report. |

These touchpoints describe proposed product capabilities and do not confirm that every interface has been implemented.

---

## 5. Journey Success Criteria

The journey is successful when the user can:

1. Understand FinScope AI's purpose before uploading a document.
2. Upload a supported financial report successfully.
3. Understand whether the report has been processed.
4. Identify and explain important financial findings.
5. Understand unfamiliar financial terminology.
6. Verify key financial figures against their source.
7. Identify questions requiring additional research.

---

## 6. Relationship to User Stories

| Journey Stage | Related User Stories |
|---|---|
| Discover | Product onboarding and communication requirements — to be defined |
| Upload | US-001 — Upload a Financial Report |
| Analyse | US-002 — View Document Processing Status |
| Understand | US-003 — Understand Financial Performance; US-004 — Understand Key Financial Metrics; US-006 — Verify Financial Information |
| Learn | US-005 — Explain Financial Terminology; US-007 — Visualise Financial Performance; US-008 — Understand Performance Drivers |
| Reflect | US-003 — Understand Financial Performance; US-006 — Verify Financial Information |

US-009 (Ask Questions About a Report) and US-010 (Revisit Previous Analyses) may extend the journey in future releases.

---

## 7. Assumptions and Validation

This journey is based on the provisional primary persona and the proposed MVP user stories.

It has not yet been validated through direct observation of users.

Future research should investigate:

- How beginner investors currently read financial reports.
- Which parts of reports they find most difficult.
- Whether the upload and analysis process is understandable.
- Which explanations are most useful.
- Whether users can correctly interpret the results.
- Whether users trust and can verify the presented information.

## 8. Related Documentation

- [Primary User Persona](personas.md)
- [User Stories](user-stories.md)