# CareerPilot AI

### Explainable, Evidence-Aware Job Intelligence and Human-Governed Application Preparation

**Python | FastAPI | LLM Integration | Document Intelligence | Explainable Ranking | SQLite | AI Governance**

A local-first AI-assisted platform that transforms resumes and public job listings into structured candidate intelligence, explainable opportunity recommendations, organized application workflows, and editable application materials.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![CI](https://github.com/mahmmooudian/careerpilot-ai/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mahmmooudian/careerpilot-ai/actions/workflows/ci.yml)
[![Release](https://img.shields.io/badge/Release-v1.0.0--local-blue)](https://github.com/mahmmooudian/careerpilot-ai/releases/tag/v1.0.0-local)

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Problem Definition](#problem-definition)
- [Project Objectives](#project-objectives)
- [System Scope](#system-scope)
- [Key Capabilities](#key-capabilities)
- [Product Preview](#product-preview)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Resume Intelligence](#resume-intelligence)
- [Candidate Profile Architecture](#candidate-profile-architecture)
- [LLM Integration Architecture](#llm-integration-architecture)
- [Evidence Validation and Grounding](#evidence-validation-and-grounding)
- [Job Discovery Engine](#job-discovery-engine)
- [Retrieval and Ranking Algorithms](#retrieval-and-ranking-algorithms)
- [Job Grouping and Diversification](#job-grouping-and-diversification)
- [Advanced Job Intelligence](#advanced-job-intelligence)
- [Opportunity Management](#opportunity-management)
- [Application Assistant](#application-assistant)
- [Saved Search Intelligence](#saved-search-intelligence)
- [Database Architecture](#database-architecture)
- [API Reference](#api-reference)
- [Security Architecture](#security-architecture)
- [AI Governance](#ai-governance)
- [Data Governance and Privacy](#data-governance-and-privacy)
- [Reliability and Failure Handling](#reliability-and-failure-handling)
- [Operational Tooling](#operational-tooling)
- [Testing Architecture](#testing-architecture)
- [Verified Engineering Results](#verified-engineering-results)
- [AI Evaluation Strategy](#ai-evaluation-strategy)
- [Engineering Design Decisions](#engineering-design-decisions)
- [Installation and Quick Start](#installation-and-quick-start)
- [Configuration Reference](#configuration-reference)
- [Usage](#usage)
- [Docker Deployment](#docker-deployment)
- [Backup and Recovery](#backup-and-recovery)
- [Reproducibility](#reproducibility)
- [Known Issues](#known-issues)
- [System Limitations](#system-limitations)
- [Production Readiness](#production-readiness)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Status](#project-status)
- [Author](#author)
- [License](#license)

---

## Executive Summary

CareerPilot AI is a local-first, single-user, AI-assisted job intelligence platform designed to support the complete analytical workflow between resume interpretation and application preparation.

Job searching involves more than retrieving vacancy links.

Candidates must interpret their own experience, understand inconsistent employer requirements, distinguish technical relevance from geographic eligibility, identify missing evidence, manage opportunities, and prepare accurate application materials.

CareerPilot AI consolidates these activities into a structured analytical workspace.

The platform combines:

- Local PDF and DOCX document processing
- Consent-gated large language model integration
- Structured candidate profile extraction
- Resume evidence validation
- Multi-source public job discovery
- Explainable heuristic ranking
- Geographic vacancy grouping
- Advanced opportunity filtering
- Local opportunity management
- Manual saved-search comparisons
- Deterministic application drafting
- Local security controls
- Database integrity and recovery tooling
- Automated regression testing

The system is designed to assist human decisions rather than replace them.

It does not automatically submit job applications, communicate with recruiters, determine legal work eligibility, or predict the probability of being hired.

---

## Problem Definition

The job discovery and application process contains multiple information and engineering challenges.

| Challenge | Engineering Problem |
| --- | --- |
| Unstructured resumes | Candidate evidence is embedded in documents rather than structured records |
| Fragmented job sources | Public opportunities appear across heterogeneous providers |
| Inconsistent job descriptions | Requirements vary in format, completeness, and terminology |
| Duplicate listings | Similar vacancies may appear across different sources and regions |
| Opaque recommendations | Ranking systems may not explain why a position is considered relevant |
| Geographic restrictions | Remote availability does not establish work authorization |
| Missing publication dates | Vacancy freshness cannot always be determined |
| Application preparation | Generated documents may introduce unsupported claims |
| Scattered tracking | Candidates manage opportunities across separate tools |
| Sensitive information | Resume content and application notes require careful handling |

CareerPilot AI addresses these problems through modular ingestion, evidence-aware processing, explainable ranking, and locally managed user state.

---

## Project Objectives

### Primary Objectives

1. Extract readable information from supported resume documents.
2. Convert resume content into structured candidate profiles.
3. Enforce explicit consent before external AI processing.
4. Validate model-generated structured output.
5. Associate extracted information with supporting resume evidence.
6. Retrieve opportunities from implemented public job sources.
7. Normalize heterogeneous provider responses.
8. Rank opportunities using interpretable scoring rules.
9. Preserve meaningful geographic posting variants.
10. Support advanced opportunity filtering.
11. Provide local opportunity and application tracking.
12. Generate editable application drafts.
13. Preserve human control over consequential decisions.
14. Support database integrity, backup, and recovery.
15. Maintain automated regression tests.

### Engineering Objectives

- Separation of concerns
- Predictable API contracts
- Explicit trust boundaries
- Bounded external processing
- Explainable algorithms
- Local-first data management
- Controlled failure handling
- Reproducible testing
- Transparent system limitations

---

## System Scope

CareerPilot AI is an AI-assisted analytical application rather than a fully autonomous employment agent.

### Implemented Scope

| Capability | Status |
| --- | --- |
| Local PDF parsing | Implemented |
| Local DOCX parsing | Implemented |
| Consent-gated AI profiling | Implemented |
| Structured response validation | Implemented |
| Evidence checking | Implemented with known limitations |
| Public job discovery | Implemented |
| Multi-role searching | Implemented |
| Candidate-aware ranking | Implemented |
| Geographic job grouping | Implemented |
| Company diversification | Implemented |
| Advanced opportunity filtering | Implemented |
| Local opportunity tracking | Implemented |
| Manual saved-search checks | Implemented |
| Application text drafting | Implemented |
| Local security middleware | Implemented |
| SQLite backup | Implemented |
| Isolated restore verification | Implemented |
| Automated testing | Implemented |
| GitHub Actions CI | Implemented |
| Docker configuration | Available |

### Explicitly Excluded Scope

- Autonomous job applications
- Automatic recruiter messaging
- Employer account automation
- LinkedIn scraping
- Automated hiring decisions
- Hiring-probability prediction
- Legal work-authorization verification
- Scheduled vacancy monitoring
- Automatic notification delivery
- Hosted multi-user authentication
- Public SaaS deployment
- Automated model training
- Fine-tuned employment prediction models

---

## Key Capabilities

### 1. Resume Intelligence

- Local PDF and DOCX parsing
- File-size and format validation
- PDF page-count limits
- DOCX archive validation
- Structured text extraction
- Document readability warnings
- Detection of possible resume-editing commentary
- Optional AI-assisted profile extraction

### 2. Structured Candidate Intelligence

- Candidate identity metadata
- Technical skills
- Work experience
- Projects
- Education
- Certifications
- Suggested target roles
- Supporting source quotations
- Extraction reliability warnings

### 3. Multi-Source Job Discovery

- Remotive public job feed
- Configured Greenhouse employer boards
- Configured Lever employer sites
- Configured Ashby job boards
- Response normalization
- Source-specific error reporting
- In-memory caching
- Duplicate reduction
- Multi-role opportunity retrieval

### 4. Explainable Job Matching

- Title relevance assessment
- Skill overlap scoring
- Evidence-aware project relevance
- Freshness contribution
- Seniority-related penalties
- Experience-related review flags
- Missing technology indicators
- Technical relevance explanations

### 5. Advanced Job Intelligence

- Seniority filtering
- Source filtering
- Remote-status filtering
- Location filtering
- Required keywords
- Excluded keywords
- Publication-age filtering
- Unknown-date handling
- Description completeness filtering
- Experience-year mention filtering

### 6. Opportunity Management

- Local SQLite persistence
- Saved opportunity records
- Duplicate URL handling
- Application status tracking
- Private notes
- Follow-up dates
- Interview scheduling metadata
- Activity history
- Search and stage filtering

### 7. Application Assistant

- Editable resume text drafts
- Editable cover-letter drafts
- Job-specific skill alignment
- Relevant project selection
- Technologies requiring verification
- Human review indicators
- Deterministic local generation

### 8. Operational Engineering

- Local access middleware
- Sensitive response-cache controls
- Database integrity inspection
- Consistent backups
- Non-destructive restore drills
- Local release checks
- Automated testing
- Version-matrix continuous integration

---

## Product Preview

The following screenshots illustrate the local browser-based application.

They represent development-session examples rather than guaranteed live vacancy availability.

### Discover and Match

![CareerPilot AI Discovery](docs/screenshots/discovery-overview.png)

### Advanced Job Intelligence

![CareerPilot AI Advanced Intelligence](docs/screenshots/advanced-intelligence.png)

### Application Studio

![CareerPilot AI Application Studio](docs/screenshots/application-studio.png)

---

## System Architecture

CareerPilot AI follows a modular, layered, API-driven architecture.

The architecture separates browser interaction, API validation, document processing, AI integration, analytical services, persistent state, and operational tooling.

### Existing Architecture Diagram

![CareerPilot AI Architecture](docs/assets/architecture.svg)

### High-Level Logical Architecture

```mermaid
flowchart TD
    A["Local Browser Dashboard"] --> B["Local Security Middleware"]
    B --> C["FastAPI and Pydantic"]
    C --> D["Resume Intelligence"]
    C --> E["Job Intelligence"]
    C --> F["Application Drafting"]
    C --> G["SQLite Persistence"]
    D -->|Explicit Consent| H["External LLM Provider"]
    E --> I["Public Job Feeds"]
```

### Architectural Layers

| Layer | Responsibility | Implementation |
| --- | --- | --- |
| Presentation | Interactive user workspace | HTML, CSS, JavaScript |
| Security | Local access and browser boundary | ASGI middleware |
| API | HTTP request handling | FastAPI |
| Validation | Structured data contracts | Pydantic |
| Document Intelligence | Local resume extraction | PyMuPDF, python-docx |
| AI Intelligence | Candidate profile extraction | OpenAI-compatible API |
| Retrieval | Public opportunity discovery | HTTPX |
| Ranking | Explainable technical relevance | Deterministic rules |
| Persistence | Local opportunity and search state | SQLite |
| Operations | Integrity, backup, recovery | Python CLI |

### End-to-End Workflow

```mermaid
flowchart TD
    A["Upload Resume"] --> B["Document Validation"]
    B --> C["Local Text Extraction"]
    C --> D{"External AI Consent"}
    D -->|Granted| E["Structured Profile Extraction"]
    D -->|Not Granted| F["Local Parsing Only"]
    E --> G["Evidence Review"]
    G --> H["Candidate Profile"]
    I["Public Job Sources"] --> J["Normalized Listings"]
    J --> K["Matching and Grouping"]
    H --> K
    K --> L["Human Opportunity Review"]
    L --> M["Local Draft Preparation"]
    M --> N["Manual Application"]
```

### Architectural Boundary

No external application submission mechanism exists.

The final application step remains a manual action performed by the user outside the automated processing workflow.

---

## Technology Stack

| Category | Technology |
| --- | --- |
| Programming Language | Python 3.10+ |
| Backend Framework | FastAPI |
| API Validation | Pydantic v2 |
| ASGI Server | Uvicorn |
| PDF Processing | PyMuPDF |
| DOCX Processing | python-docx |
| File Uploads | python-multipart |
| HTTP Integration | HTTPX |
| AI Integration | OpenAI-compatible Chat Completions API |
| Example AI Provider | Groq |
| Configuration | python-dotenv |
| Database | SQLite |
| Frontend | HTML5 |
| Styling | CSS3 |
| Browser Logic | Vanilla JavaScript |
| Testing | pytest |
| Continuous Integration | GitHub Actions |
| Packaging | setuptools |
| Containerization | Docker |
| Local Container Configuration | Docker Compose |
| Version Control | Git |
| Documentation | Markdown, Mermaid, Graphviz |

---

## Repository Structure

```text
careerpilot-ai/
|
|-- app/
|   |-- api/
|   |   |-- application_routes.py
|   |   |-- grouped_recommendation_routes.py
|   |   |-- grouped_routes.py
|   |   |-- intelligence_routes.py
|   |   |-- job_routes.py
|   |   |-- job_watch_routes.py
|   |   |-- multi_routes.py
|   |   |-- opportunity_routes.py
|   |   |-- recommendation_routes.py
|   |   `-- routes.py
|   |
|   |-- core/
|   |   |-- config.py
|   |   |-- maintenance.py
|   |   |-- release.py
|   |   `-- security.py
|   |
|   |-- ops/
|   |   `-- __main__.py
|   |
|   |-- schemas/
|   |   |-- application.py
|   |   |-- candidate.py
|   |   |-- grouped.py
|   |   |-- jobs.py
|   |   |-- matching.py
|   |   |-- multi.py
|   |   |-- opportunities.py
|   |   `-- resume.py
|   |
|   |-- services/
|   |   |-- application_drafting.py
|   |   |-- candidate_extractor.py
|   |   |-- grouped_recommendations.py
|   |   |-- job_discovery.py
|   |   |-- job_grouping.py
|   |   |-- job_intelligence.py
|   |   |-- job_matching.py
|   |   |-- job_watch_store.py
|   |   |-- multi_job_discovery.py
|   |   |-- opportunity_store.py
|   |   `-- resume_parser.py
|   |
|   |-- web/
|   |   |-- advanced-intelligence.js
|   |   |-- application-studio.js
|   |   |-- careerpilot.css
|   |   |-- careerpilot.js
|   |   |-- index.html
|   |   `-- opportunity-board.js
|   |
|   `-- main.py
|
|-- tests/
|-- docs/
|   |-- assets/
|   |-- screenshots/
|   |-- architecture.md
|   |-- design-decisions.md
|   |-- github-release-notes.md
|   |-- portfolio-copy.md
|   |-- publish-to-github-fa.md
|   |-- release-checklist.md
|   `-- setup-windows.md
|
|-- .github/
|   `-- workflows/
|       `-- ci.yml
|
|-- .dockerignore
|-- .env.example
|-- .gitignore
|-- CHANGELOG.md
|-- Dockerfile
|-- compose.yaml
|-- PUBLICATION_START_HERE_FA.md
|-- pyproject.toml
|-- SECURITY.md
`-- README.md
```

Package initialization files are omitted from this structural diagram for readability.

### Component Responsibilities

| Component | Responsibility |
| --- | --- |
| app/api | HTTP contracts and endpoint orchestration |
| app/core | Configuration, security, and operational utilities |
| app/schemas | Validated request and response models |
| app/services | Domain-specific processing and analytical logic |
| app/web | Bundled browser interface |
| app/ops | Local administrative command-line tools |
| tests | Automated behavior and regression verification |
| docs | Architecture, setup, design, and release documentation |

---

## Resume Intelligence

Resume ingestion is the first processing boundary.

Uploaded files are interpreted locally before optional external AI processing.

### Supported Document Formats

| Format | Processing Library |
| --- | --- |
| PDF | PyMuPDF |
| DOCX | python-docx |

### Operational Limits

| Constraint | Configured Value |
| --- | --- |
| Maximum Resume Upload | 8 MiB |
| Maximum PDF Pages | 20 |
| Maximum DOCX Expanded Size | 40 MiB |
| Maximum DOCX Archive Members | 500 |
| Supported Extensions | PDF, DOCX |
| OCR Processing | Not implemented |

### Document Processing Pipeline

```mermaid
flowchart TD
    A["Uploaded Document"] --> B["Filename and Format Validation"]
    B --> C["Size and Resource Checks"]
    C --> D{"Document Type"}
    D -->|PDF| E["PyMuPDF Extraction"]
    D -->|DOCX| F["DOCX Content Extraction"]
    E --> G["Text Normalization"]
    F --> G
    G --> H["Readability and Quality Warnings"]
    H --> I["Structured Parse Response"]
```

### PDF Processing

The PDF parser:

- Checks the PDF signature.
- Rejects unsupported or corrupted documents.
- Rejects password-protected PDFs.
- Enforces the page limit.
- Extracts selectable text.
- Normalizes whitespace and line endings.

### DOCX Processing

The DOCX parser:

- Validates archive structure.
- Checks expanded content size.
- Checks archive member count.
- Extracts document paragraphs.
- Extracts tables and nested table content.
- Includes header and footer text.
- Reduces repeated merged-cell content.

### Readability Handling

The system generates warnings when:

- No selectable text is available.
- Very little text is extracted.
- Possible resume-editing commentary is detected.

Scanned documents require OCR outside the current implementation.

### Persistence Boundary

The resume parser does not intentionally retain original uploaded documents in the application database.

Framework-managed temporary artifacts and operating-system behavior remain outside this persistence guarantee.

---

## Candidate Profile Architecture

The candidate profile converts unstructured resume information into a validated analytical contract.

### Candidate Profile Schema

| Field | Purpose |
| --- | --- |
| full_name | Candidate name |
| headline | Professional headline |
| location | Candidate-reported location |
| skills | Technical skill evidence |
| experiences | Recorded work experience |
| projects | Resume-derived projects |
| education | Recorded education information |
| certifications | Recorded certifications |
| recommended_roles | Suggested target roles |

### Evidence-Aware Data Contracts

Individual profile items include supporting source quotations where defined by the schema.

For example, a technical skill contains:

- Skill name
- Source quotation

Projects contain:

- Project name
- Technology list
- Source quotation

Work experience contains:

- Job title
- Organization
- Start date
- End date
- Source quotation

### Illustrative Candidate Profile

```json
{
  "full_name": "Example Candidate",
  "headline": "Machine Learning Engineer",
  "location": null,
  "skills": [
    {
      "name": "Python",
      "source_quote": "Technical skills: Python, SQL"
    },
    {
      "name": "SQL",
      "source_quote": "Technical skills: Python, SQL"
    }
  ],
  "experiences": [],
  "projects": [],
  "education": [],
  "certifications": [],
  "recommended_roles": [
    {
      "title": "Machine Learning Engineer",
      "rationale": "Relevant technical skills for further review"
    }
  ]
}
```

The example is synthetic and is not an output benchmark or an actual candidate record.

### Facts Versus Recommendations

The system separates resume-derived profile fields from recommended roles.

Recommended roles are model-generated suggestions rather than independently verified qualifications.

They are intentionally excluded from the direct skill-evidence input of the matching algorithm.

---

## LLM Integration Architecture

Candidate profile extraction uses a configurable OpenAI-compatible external model provider.

The example configuration targets Groq.

### Consent-Gated Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant P as Local Parser
    participant L as External LLM
    participant V as Validator

    U->>A: Upload resume with explicit consent
    A->>P: Validate and extract text
    P-->>A: Extracted resume text
    A->>L: Request structured profile
    L-->>A: Model response
    A->>V: Validate schema and evidence
    V-->>U: Profile and review warnings
```

Without explicit consent, the resume-analysis request is rejected before external AI processing.

### Provider Configuration

| Setting | Default Example |
| --- | --- |
| API Type | Chat Completions |
| Provider | Groq |
| API Base URL | https://api.groq.com/openai/v1 |
| Model | openai/gpt-oss-120b |
| Response Format | JSON object |
| Request Timeout | 90 seconds |
| Maximum Resume Text | 40,000 characters |
| Maximum Initial Completion Tokens | 9,000 |
| Maximum Retry Completion Tokens | 12,000 |

The provider and model are configurable.

Their continued availability, access permissions, pricing, and response behavior depend on the configured external service.

### Structured Output

The processing workflow validates that the response:

1. Contains an expected completion structure.
2. Contains a readable response body.
3. Is not explicitly truncated.
4. Is not a refusal.
5. Contains valid JSON.
6. Conforms to the candidate profile schema.
7. Passes implemented evidence checks.

### Bounded Retry Strategy

```mermaid
flowchart TD
    A["Model Response"] --> B{"Valid Structured Output"}
    B -->|Yes| C["Evidence Validation"]
    B -->|No| D{"Eligible Output Failure"}
    D -->|Yes| E["One Compact Retry"]
    D -->|No| F["Return Controlled Error"]
    E --> G{"Valid Output"}
    G -->|Yes| C
    G -->|No| F
```

The model-extraction component permits one additional attempt for eligible malformed, empty, schema-invalid, or truncated model output.

Provider HTTP failures, explicit refusals, and request timeouts do not trigger this output-recovery retry.

The maximum number of model extraction requests within this retry policy is two.

### Prompt Boundary

Resume content is presented to the model as data to be interpreted.

Structured output and evidence checks reduce certain failure modes.

They do not constitute a complete defense against prompt injection, hallucination, or incorrectly associated evidence.

---

## Evidence Validation and Grounding

Evidence validation is a central design principle of CareerPilot AI.

The purpose is to reduce unsupported extraction rather than to establish complete factual certainty.

### Implemented Evidence Checks

- Source quotation normalization
- Source quotation existence checking
- Candidate name verification
- Project name verification
- Project heading reconciliation
- Certain resume metadata reconciliation
- Unsupported item removal
- Extraction warning generation

### Evidence Validation Principle

```text
A source quotation must be present in the normalized resume text.
```

For projects, the project name is additionally checked against the normalized source text.

### Evidence Alignment Limitation

Quote existence does not necessarily establish semantic support for the associated claim.

The following synthetic example illustrates the distinction:

```json
{
  "name": "Kubernetes",
  "source_quote": "Python"
}
```

If the resume contains only the word Python, the currently implemented quotation-presence check can retain the incorrectly associated Kubernetes skill.

The matching component may then use that skill as candidate evidence.

This behavior was reproduced during the repository audit.

### Grounding Requirements for Future Improvement

A stronger evidence-validation process should separately verify:

```text
Source quotation exists
AND
Source quotation supports the associated claim
AND
Claim remains consistent with its original context
```

Potential improvements include:

- Claim-to-evidence lexical alignment
- Context-aware skill validation
- Evidence spans and document offsets
- Per-field provenance
- Semantic entailment evaluation
- Explicit verified and unverified evidence states
- Adversarial evidence tests

These are proposed improvements rather than implemented guarantees.

### Human Review

Users must review extracted:

- Skills
- Project technologies
- Organizations
- Experience dates
- Education records
- Certifications
- Candidate recommendations

The source resume remains the reference for factual verification.

---

## Job Discovery Engine

The discovery engine retrieves opportunities from supported public job feeds.

It does not log in to employer accounts or perform application submission.

### Supported Providers

| Provider | Integration | Configuration |
| --- | --- | --- |
| Remotive | Public remote job feed | Enabled by default |
| Greenhouse | Public employer board | Configured board identifiers |
| Lever | Public employer postings | Configured site identifiers |
| Ashby | Public job board feed | Configured board identifiers |

### Provider Architecture

```mermaid
flowchart TD
    A["Job Search Request"] --> B["Discovery Service"]
    B --> C["Remotive"]
    B --> D["Greenhouse"]
    B --> E["Lever"]
    B --> F["Ashby"]
    C --> G["Normalization"]
    D --> G
    E --> G
    F --> G
    G --> H["Common Job Listing Schema"]
```

### Normalized Job Listing Contract

| Field | Description |
| --- | --- |
| id | Provider-oriented listing identifier |
| source | Originating provider |
| title | Job title |
| company | Employer name or configured board identifier |
| location | Source-provided location |
| remote | Remote status, when known |
| description | Normalized job description |
| url | Original listing URL |
| published_at | Provider-derived date metadata |
| salary | Source-provided compensation information |

### Normalization Responsibilities

The discovery services perform:

- Provider response parsing
- Required field checking
- URL validation
- HTML-to-text conversion
- Description normalization
- Source-specific field mapping
- Preservation of available location information
- Missing metadata handling

### Provider Date Semantics

Provider date fields do not always represent the same event.

| Provider | Current Date Mapping |
| --- | --- |
| Remotive | publication_date |
| Greenhouse | updated_at |
| Lever | Unknown in current normalization |
| Ashby | publishedAt |

Greenhouse update timestamps are not necessarily original publication timestamps.

They must therefore be interpreted as update metadata unless the actual publication date is independently established.

### Provider Request Limits

| Parameter | Value |
| --- | --- |
| Remotive Cache Lifetime | 6 hours |
| Multi-Search Employer Board Cache | 15 minutes |
| Remotive Request Budget | 4 requests per UTC day per discovery instance |
| Maximum Configured Identifiers | 8 per provider configuration |
| Maximum Multi-Search Roles | 5 |
| Public Multi-Search Result Limit | 30 |
| Internal Retrieved Candidate Pool | Up to 200 |
| Single-Search API Result Limit | 50 |
| Public Feed Request Timeout | 12 seconds |
| Normalized Description Length | Up to 5,000 characters |

The request budget and caches are in-memory controls.

They are not globally distributed rate limiters.

Some routes use separate discovery instances, while multi-search and recommendation workflows share an underlying discovery instance.

Restarting processes or deploying multiple workers may change effective request accounting.

### Provider Failure Isolation

If one supported provider fails, the discovery workflow can continue with other available providers.

Warnings describe unavailable sources and limitations of the result set.

Successful results do not imply that every configured source responded successfully.

---

## Retrieval and Ranking Algorithms

CareerPilot AI distinguishes between two analytical scoring tasks:

1. Job retrieval ranking.
2. Candidate-aware technical matching.

These scores have different meanings and must not be used interchangeably.

### 1. Keyword Retrieval Score

A simple retrieval rule evaluates query-token matches against job titles and descriptions.

```text
Token contribution:

5 points when the token occurs in the title
1 point when the token occurs only in the description
0 points otherwise
```

The retrieval score is:

```text
Retrieval Score = Sum of query-token contributions
```

Common low-information query terms are excluded by the implemented token-processing rules.

This is a deterministic keyword retrieval method, not embedding similarity or a trained information retrieval model.

### 2. Multi-Role Retrieval

The multi-role discovery mechanism first identifies title-relevant opportunities for the requested roles.

Additional title-based weights prioritize more direct role alignment.

| Title Strength | Weight |
| --- | ---: |
| Direct role phrase in title | 32 |
| Relevant engineering or research title | 28 |
| Architect title | 22 |
| Other accepted relevant title | 16 |

For each accepted role:

```text
Role Retrieval Score =
    Title Strength Weight + Keyword Retrieval Score
```

The listing receives the maximum score across its matched target roles.

```text
Multi-Role Retrieval Score =
    Maximum Role Retrieval Score
```

### Role Relevance Rules

For certain engineering queries, the multi-role matcher explicitly avoids unrelated job-title categories such as:

- Sales
- Marketing
- Recruiting
- Product management
- Data annotation
- Other identified non-engineering titles

This reduces irrelevant results caused by generic mentions of artificial intelligence.

The exclusion rules are heuristic and may require future domain expansion.

---

### 3. Candidate-Aware Technical Matching

The matching engine evaluates retrieved jobs against candidate profile evidence.

It does not make an additional large language model request for each opportunity.

### Technical Scoring Formula

```text
Raw Technical Score =
      Title Score
    + Skill Overlap Score
    + Project Bonus
    + Freshness Bonus
    - Experience Penalty

Technical Score =
    Clamp Raw Technical Score to the interval [0, 100]
```

For listings without a usable description:

```text
Technical Score =
    Minimum of Technical Score and 35
```

### Scoring Components

| Component | Maximum Contribution |
| --- | ---: |
| Title relevance | 37 |
| Skill overlap | 36 |
| Project relevance | 6 |
| Freshness | 7 |
| Seniority penalty | -12 |
| Explicit early-career exclusion penalty | -15 |

### Title Relevance

The current matcher uses explicit role families and title relevance rules.

| Condition | Example Contribution |
| --- | ---: |
| Exact matching role phrase in supported family | 37 |
| Relevant AI role family | 30 |
| Relevant data role family | 29 |
| Relevant backend role family | 27 |
| Accepted unfamiliar query with meaningful title overlap | 35 |
| Unrelated title | Excluded |

These weights are manually defined engineering parameters.

They were not optimized using historical hiring labels.

### Skill Overlap

Define:

```text
M = Number of matched recognized skills

U = Number of recognized technology mentions
    requiring additional verification
```

The implemented skill overlap score is:

```text
Skill Overlap Score =
    Round(36 * M / Max(3, M + U))
```

The denominator floor prevents very small overlap sets from automatically receiving the maximum contribution.

The matching taxonomy contains aliases for recognized technologies, including:

- Python
- SQL
- PyTorch
- TensorFlow
- Scikit-learn
- XGBoost
- RAG
- LLMs
- LangChain
- LangGraph
- Docker
- Kubernetes
- AWS
- Azure
- GCP
- Computer Vision
- Power BI
- Vector database technologies

The taxonomy is intentionally limited and is not a comprehensive skills ontology.

### Alternative Technology Requirements

The matcher includes special handling for certain alternative technology patterns.

For example:

```text
Pinecone or Weaviate
```

A candidate with evidence of one accepted alternative should not necessarily be penalized for lacking the other.

This handling applies to recognized patterns rather than implementing a general logical requirement parser.

### Project Relevance Bonus

The project bonus is applied when a job-matched technology is supported by both:

- Candidate project technology information.
- Candidate skill evidence.

```text
Project Bonus =
    6 when the implemented relevance conditions hold
    0 otherwise
```

Projects alone are not intended to provide an unconditional relevance boost.

### Freshness Bonus

| Source-Derived Listing Age | Bonus |
| --- | ---: |
| 0 to 30 days | 7 |
| 31 to 90 days | 3 |
| More than 90 days | 0 |
| Missing or unparseable date | 0 |

Freshness depends on the source-provided date field and its semantics.

It is not proof that the employer is currently accepting applications.

### Experience Penalty

The matcher reduces the technical score for recognized seniority-related title signals and explicit early-career exclusion patterns.

```text
Experience Penalty =
    12 if a seniority-related flag is present
    + 15 if explicit early-career exclusion is detected
```

Experience-year mentions are also surfaced as review information.

The algorithm does not establish the candidate's actual years of commercial experience from resume date arithmetic.

### Worked Example

Consider a synthetic opportunity with:

```text
Title Score = 37
Matched Skills = 4
Other Technology Mentions = 2
Project Bonus = 6
Freshness Bonus = 7
Experience Penalty = 0
```

The overlap score is:

```text
Skill Overlap Score =
    Round(36 * 4 / Max(3, 4 + 2))

Skill Overlap Score = 24
```

The final technical score is:

```text
Technical Score =
    37 + 24 + 6 + 7

Technical Score = 74
```

This example demonstrates the implemented heuristic mechanics.

It does not represent a measured probability of candidate success.

### Score Interpretation

| Technical Score | Relevance Classification |
| --- | --- |
| 65 or higher | Strong |
| 40 to 64 | Partial |
| Below 40 | Low |

### Score Range Limitation

Although the schema accepts values between zero and one hundred, the current maximum positive contributions sum to 86.

```text
Maximum Positive Score =
    37 + 36 + 6 + 7

Maximum Positive Score = 86
```

The score should therefore be treated as an ordinal technical ranking indicator rather than a calibrated percentage.

---

## Job Grouping and Diversification

The discovery engine distinguishes duplicate reduction from grouping.

### Duplicate Reduction

The implemented discovery key includes normalized:

- Company
- Job title
- Location

Listings considered duplicate are reduced during retrieval.

Multi-role retrieval additionally tracks repeated listing identifiers.

### Group Identity

The grouping algorithm uses:

```text
Group Key =
    Normalized Company + Normalized Job Title
```

Location is intentionally excluded from the group identity.

This allows related opportunities across different regions to appear within the same group.

### Geographic Variant Preservation

```mermaid
flowchart TD
    A["Employer and Job Title"] --> B["Grouped Opportunity"]
    B --> C["Location Variant A"]
    B --> D["Location Variant B"]
    B --> E["Location Variant C"]
    C --> F["Original Posting URL"]
    D --> G["Original Posting URL"]
    E --> H["Original Posting URL"]
```

The variants surviving retrieval deduplication retain their individual listing data and source links.

Grouping does not necessarily establish that separate employer requisitions represent the same underlying vacancy.

### Stable Group Identifier

The group identifier is derived from a SHA-256 hash of normalized company and title information.

The implementation uses the first 16 hexadecimal characters of the digest.

This provides a deterministic identifier for the normalized group key.

### Group Match Score

For candidate-aware grouping:

```text
Group Match Score =
    Maximum Technical Score among scored variants
```

The best-scored variant indicates technical relevance only.

It does not establish geographic eligibility.

### Company Diversification

To reduce excessive dominance by a single company, the group selector can apply a soft diversification adjustment.

```text
Adjusted Group Score =
    Original Group Score
    - 6 * Min(Selected Groups From Same Company, 2)
```

The maximum diversification penalty is 12 points.

The adjustment affects selection priority, not the underlying candidate technical score.

---

## Advanced Job Intelligence

Advanced intelligence operates on the retrieved public opportunity pool.

It extends discovery with additional analytical filters.

### Supported Filters

| Filter | Purpose |
| --- | --- |
| Roles | Target opportunity categories |
| Source | Select supported providers |
| Seniority | Title-based seniority classification |
| Remote Only | Require explicit remote status |
| Location | Text-based location matching |
| Work Country | Geographic review context |
| Required Keywords | Require specified phrases |
| Excluded Keywords | Remove specified phrases |
| Maximum Posting Age | Filter source-derived date metadata |
| Include Unknown Dates | Retain unavailable-date results when configured |
| Maximum Years Mentioned | Filter recognized experience-year wording |
| Minimum Description Characters | Filter incomplete descriptions |
| Diversification | Adjust company representation |
| Limit | Restrict displayed groups |

### Seniority Classification

The current seniority classifier uses job-title wording.

| Classification | Example Signals |
| --- | --- |
| Junior | Junior, intern, graduate, trainee |
| Senior | Senior, lead, staff, principal, architect |
| Mid | Default when recognized junior or senior signals are absent |

A default mid classification does not establish the employer's actual seniority expectations.

### Date Interpretation

```text
Posting Age =
    Reference UTC Time - Source-Derived Date
```

Missing or invalid timestamps are classified as unknown.

The advanced date parser applies additional checks to obviously invalid historical or future timestamp values.

### Freshness Classification

```text
Recent  = Valid age of 30 days or less
Older   = Valid age greater than 30 days
Unknown = Missing or invalid date
```

Unknown dates are never automatically interpreted as recent.

However, provider-specific date provenance remains important, particularly for Greenhouse update timestamps.

### Analytical Coverage

Advanced filtering operates on a bounded internal pool of up to 200 retrieved title-relevant listings.

It does not represent exhaustive filtering of every opportunity available on the internet.

---

## Opportunity Management

The opportunity management component records user-selected public listings in a local SQLite database.

### Opportunity Lifecycle Labels

The application supports the following user-recorded stages:

| Stage | Meaning |
| --- | --- |
| saved | Opportunity recorded for review |
| researching | User investigating the opportunity |
| ready_to_apply | User preparing an application |
| applied | User reports having applied |
| interview | Interview stage recorded |
| offer | Offer stage recorded |
| rejected | Rejection recorded |
| withdrawn | User withdrawal recorded |
| archived | Opportunity archived |

These stages are user-maintained status values.

The system does not implement a strict transition graph or independently verify employer-side status changes.

### Conceptual Application Workflow

```mermaid
flowchart TD
    A["Saved"] --> B["Researching"]
    B --> C["Ready to Apply"]
    C --> D["Applied Manually"]
    D --> E["Interview"]
    E --> F["Offer"]
    D --> G["Rejected"]
    B --> H["Archived or Withdrawn"]
```

The diagram illustrates a possible user workflow rather than enforced database state transitions.

### Opportunity Operations

- Create opportunity
- Retrieve saved opportunities
- Retrieve individual opportunity
- Update permitted tracking fields
- Inspect activity history
- Delete opportunity

### Duplicate Prevention

The SQLite opportunity URL has a uniqueness constraint.

The save operation checks whether the URL already exists.

```text
New opportunity URL:

Create a record and return HTTP 201

Previously saved URL:

Return the existing record and HTTP 200
```

The implementation also handles certain concurrent duplicate insertion conditions.

### Tracking Data

Users can record:

- Application stage
- Private notes
- Next action date
- Interview datetime

Interview datetime validation requires timezone information.

### Activity History

The system records relevant local activities, including:

- Opportunity creation
- Stage changes
- Notes updates
- Follow-up changes
- Interview scheduling changes

The activity history is a local operational record.

It is not a tamper-resistant governance audit log.

---

## Application Assistant

The Application Assistant generates editable application materials using a supplied candidate profile and the original job description.

### Drafting Architecture

```mermaid
flowchart TD
    A["Candidate Profile"] --> C["Local Drafting Service"]
    B["Original Job Description"] --> C
    C --> D["Skill Alignment"]
    C --> E["Project Prioritization"]
    D --> F["Resume Text Draft"]
    E --> G["Cover Letter Draft"]
    F --> H["Human Verification"]
    G --> H
```

### Draft Request

The request contains:

- Candidate profile
- Job title
- Company
- Optional location
- Original job description

The job description must contain between 30 and 18,000 characters.

A candidate profile with relevant supplied skills, projects, or experience is required.

### Draft Response

| Field | Purpose |
| --- | --- |
| generation | Identifies the local generation strategy |
| job_title | Target job title |
| company | Target company |
| matched_skills | Recognized aligned skills |
| technologies_to_verify | Technologies requiring additional evidence |
| experience_year_mentions | Detected experience-related wording |
| resume_text | Editable resume draft |
| cover_letter_text | Editable cover-letter draft |
| review_notes | User verification guidance |

### Local Generation Strategy

The drafting component uses deterministic templates and matching rules rather than another external LLM request.

This reduces additional external transmission and makes draft generation more predictable.

### Drafting Boundaries

The drafting service does not intentionally:

- Submit applications.
- Contact employers.
- Perform external model requests.
- Persist generated drafts in SQLite.
- Claim verified work authorization.
- Independently verify candidate achievements.

The output depends on the integrity of the supplied profile.

Incorrect or unsupported candidate fields can still propagate into generated drafts.

Users must review every claim against the original resume.

### Document Output

The current implementation generates editable text.

It does not provide a complete formatted PDF or DOCX export pipeline.

---

## Saved Search Intelligence

Saved searches allow users to persist advanced search configurations and manually compare subsequently observed listing URLs.

### Search Comparison Workflow

```mermaid
flowchart TD
    A["Save Search Configuration"] --> B["Manual Search Check"]
    B --> C{"First Check"}
    C -->|Yes| D["Establish URL Baseline"]
    C -->|No| E["Compare Against Seen URLs"]
    E --> F["Identify Newly Observed URLs"]
    D --> G["Persist Search State"]
    F --> G
```

### Comparison Definition

```text
Newly Observed URLs =
    Current Displayed URLs
    minus
    Previously Recorded URLs
```

The first successful comparison establishes a baseline rather than reporting all current results as newly observed opportunities.

### Saved Search Properties

- Search name
- Advanced filter configuration
- Creation timestamp
- Last checked timestamp
- Previously observed listing URLs
- First-seen metadata

The current implementation supports up to 20 saved searches.

### Failure Handling

When the implemented unavailable-source condition indicates that no usable source responded, the manual check returns an error without updating the baseline.

Partial-source failures and limited result windows remain relevant comparison constraints.

### Interpretation Boundary

A newly observed URL is not equivalent to a newly published job.

Possible explanations include:

- Changes in provider availability
- Ranking changes
- Updated filter context
- Changes in the displayed result window
- Newly discovered existing postings
- Actual new publication

The feature is manual, not a scheduled monitoring service.

---

## Database Architecture

CareerPilot AI uses SQLite for local user-managed state.

### Entity Relationship Diagram

```mermaid
erDiagram
    OPPORTUNITIES ||--o{ ACTIVITIES : records
    JOB_WATCHES ||--o{ JOB_WATCH_SEEN : tracks
    OPPORTUNITIES {
        string id PK
        string title
        string company
        string url UK
        string source
        string stage
        string notes
    }
    ACTIVITIES {
        integer id PK
        string opportunity_id FK
        string kind
        string description
        string created_at
    }
    JOB_WATCHES {
        string id PK
        string name
        string filters_json
        string last_checked_at
    }
    JOB_WATCH_SEEN {
        string watch_id PK, FK
        string url PK
        string first_seen_at
    }
```

The diagram summarizes the principal database entities.

SQLite internal tables and additional metadata fields are omitted for clarity.

### Table Inventory

| Table | Responsibility |
| --- | --- |
| opportunities | Saved job opportunities |
| activities | Opportunity activity records |
| job_watches | Saved search definitions |
| job_watch_seen | Previously observed listing URLs |

### Opportunities Schema

| Column | Responsibility |
| --- | --- |
| id | Unique opportunity identifier |
| title | Job title |
| company | Employer |
| url | Unique original job URL |
| source | Source provider |
| source_job_id | Provider-specific identifier |
| location | Recorded location |
| technical_score | Optional technical relevance score |
| stage | User-recorded application stage |
| notes | Private user notes |
| next_action_on | Follow-up date |
| interview_at | Interview datetime |
| created_at | Creation timestamp |
| updated_at | Most recent update timestamp |

### Database Engineering Controls

- Primary key constraints
- Unique URL constraints
- Foreign key enforcement
- Cascading dependent-row deletion
- Parameterized SQL
- Explicit update-field allowlist
- Short-lived database connections
- Transaction commit and rollback
- Configured SQLite busy timeout
- Local filesystem permission restrictions on supported platforms
- Indexes for selected tracking queries

### SQLite Connection Configuration

The opportunity store configures:

```text
Connection timeout: 10 seconds

Busy timeout: 10,000 milliseconds

Foreign key enforcement: Enabled
```

### Default Database Locations

| Environment | Location |
| --- | --- |
| Native Windows | %LOCALAPPDATA%/CareerPilotAI/opportunities.sqlite3 |
| Native Unix-like system | ~/.careerpilot_ai/opportunities.sqlite3 |
| Docker | /data/opportunities.sqlite3 |
| Custom | CAREERPILOT_DATA_DIR override |

The native and Docker installations do not automatically share their database contents.

### Storage Boundary

The application database is intended to store opportunity metadata, tracking information, notes, activity records, saved search definitions, and observed URLs.

It is not intended to store original resume files, raw candidate profile documents, complete job descriptions, provider API keys, or generated application drafts.

User-entered notes may nevertheless contain sensitive information.

---

## API Reference

The FastAPI application exposes 21 documented HTTP operations, including the health endpoint.

Interactive API documentation is available through the local Swagger interface.

### Resume Intelligence

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/v1/resumes/parse | Local resume parsing |
| POST | /api/v1/resumes/analyze | Consent-gated candidate analysis |

### Job Discovery

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /api/v1/jobs/search | Single-role discovery |
| POST | /api/v1/jobs/recommend | Candidate-aware recommendations |
| GET | /api/v1/jobs/search/multi | Multi-role discovery |
| POST | /api/v1/jobs/recommend/multi | Multi-role candidate recommendations |
| GET | /api/v1/jobs/search/multi/grouped | Grouped discovery |
| POST | /api/v1/jobs/recommend/multi/grouped | Grouped candidate recommendations |
| GET | /api/v1/jobs/intelligence/search | Advanced job intelligence |

### Opportunity Management

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/v1/opportunities | Save an opportunity |
| GET | /api/v1/opportunities | List opportunities |
| GET | /api/v1/opportunities/{identifier} | Retrieve opportunity |
| PATCH | /api/v1/opportunities/{identifier} | Update tracking fields |
| GET | /api/v1/opportunities/{identifier}/activity | Retrieve activity history |
| DELETE | /api/v1/opportunities/{identifier} | Delete opportunity |

### Saved Searches

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/v1/job-watches | Create saved search |
| GET | /api/v1/job-watches | List saved searches |
| DELETE | /api/v1/job-watches/{identifier} | Delete saved search |
| POST | /api/v1/job-watches/{identifier}/check | Run manual comparison |

### Application Assistant

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/v1/application/draft | Generate local application drafts |

### Operations

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /health | Basic application liveness |

### Browser and Documentation Routes

```text
/              Redirects to dashboard
/app           Browser dashboard
/docs          Interactive Swagger documentation
/openapi.json  OpenAPI schema
```

### Example Health Response

```json
{
  "status": "ok",
  "service": "careerpilot-ai",
  "version": "1.0.0"
}
```

The health endpoint provides basic liveness information.

It does not independently verify every provider, database, or AI service dependency.

### Example Resume Parsing Request

```bash
curl -X POST \
  http://127.0.0.1:8000/api/v1/resumes/parse \
  -F "file=@example-resume.pdf"
```

This endpoint performs local parsing without external AI processing.

### Example Public Job Search

```bash
curl "http://127.0.0.1:8000/api/v1/jobs/search?query=AI%20Engineer&limit=10&remote_only=true"
```

Availability depends on the configured public providers.

### Example Opportunity Record

```json
{
  "title": "Machine Learning Engineer",
  "company": "Example Company",
  "url": "https://example.com/careers/example-job",
  "source": "manual",
  "location": "Remote",
  "technical_score": 74
}
```

This is a synthetic API example rather than a real vacancy.

### Error Handling

| HTTP Status | Typical Meaning |
| --- | --- |
| 200 | Successful request |
| 201 | Newly created record |
| 204 | Successful deletion without response content |
| 400 | Invalid operation or missing required consent |
| 403 | Local access or origin restriction |
| 404 | Requested local resource not found |
| 413 | Resource or payload limit exceeded |
| 415 | Unsupported document format |
| 422 | Input validation or unreadable document |
| 502 | External provider or model-response failure |
| 503 | Required provider configuration or availability problem |
| 504 | External AI request timeout |

Specific status behavior depends on the endpoint and failure category.

---

## Security Architecture

CareerPilot AI is intentionally designed for local, single-user operation.

> [!WARNING]
> The current release is not a publicly accessible, authenticated, multi-user application. Do not expose it through public proxies, tunnels, LAN interfaces, or cloud ingress without a separate security architecture.

### Local Security Boundary

```mermaid
flowchart TD
    A["Incoming HTTP Request"] --> B["Local Security Middleware"]
    B --> C{"Allowed Peer and Host"}
    C -->|No| D["Reject Request"]
    C -->|Yes| E{"Write Request"}
    E -->|Yes| F["Origin and Request Checks"]
    E -->|No| G["Route Handler"]
    F --> H{"Checks Passed"}
    H -->|No| D
    H -->|Yes| G
```

### Implemented Security Controls

| Control | Implementation |
| --- | --- |
| Local peer restriction | ASGI middleware |
| Host validation | Local host allowlist |
| Cross-origin write checks | Origin validation |
| Cross-site write checks | Fetch metadata validation when present |
| Declared body-size limit | Early request rejection |
| Resume upload limits | Parser-specific validation |
| DOCX archive limits | Expanded size and member checks |
| Sensitive cache controls | No-store response headers |
| Content Security Policy | Dashboard response |
| Clickjacking mitigation | Frame restrictions |
| Content-type protection | No-sniff headers |
| Referrer control | No-referrer policy |
| Browser permission restriction | Permissions-Policy |
| SQL input handling | Parameterized queries |
| Secret separation | Environment configuration |
| Database filesystem controls | Supported local permissions |

### Request Size Boundary

The security middleware rejects supported mutating requests declaring content larger than 10 MiB.

This is a declared Content-Length check.

It is not a complete streaming request-body limit.

Resume-specific validation provides an additional 8 MiB file limit.

### Local Authentication Boundary

Loopback restrictions do not authenticate the human user.

Other processes with access to the same local machine may interact with the service.

Docker bridge support similarly does not establish user identity or authorization.

### External Provider Security

The configured AI endpoint must use HTTPS according to the implemented configuration checks.

Default outbound HTTP clients disable redirects.

Provider authentication information remains in environment configuration rather than being returned through normal API responses.

Outbound request restrictions do not eliminate risks associated with selecting an untrusted AI provider.

---

## AI Governance

AI governance in this project focuses on controlling how model-assisted processing is invoked and how generated information is used.

### Governance Principles

| Principle | Implementation |
| --- | --- |
| Explicit Consent | External resume processing requires opt-in |
| Structured Output | Candidate profile schema validation |
| Evidence Awareness | Source quotation checks |
| Bounded Recovery | Limited output retry |
| Human Oversight | Candidate and draft review |
| Explainable Ranking | Inspectable technical score |
| Action Restriction | No automatic applications |
| Scope Transparency | Explicit local-only limitations |

### Human-Governed Action Boundary

```mermaid
flowchart TD
    A["AI-Generated Profile"] --> B["Evidence Review"]
    B --> C["Technical Recommendations"]
    C --> D["Human Opportunity Selection"]
    D --> E["Local Application Draft"]
    E --> F["Human Fact Checking"]
    F --> G["Manual Submission"]
```

### Decision Authority

| Decision | Responsible Entity |
| --- | --- |
| External resume processing | User |
| Candidate profile acceptance | User |
| Job recommendation generation | Application |
| Technical ranking | Deterministic engine |
| Eligibility interpretation | User and relevant employer |
| Opportunity selection | User |
| Acceptance of generated text | User |
| Application submission | User |
| Hiring decision | Employer |

### Geographic Eligibility

The current system intentionally returns review-oriented geographic assessments.

The presence of terms such as:

- Remote
- Worldwide
- Global
- Anywhere

does not prove legal work authorization, residency eligibility, employer acceptance, or unrestricted employment availability.

The platform does not provide a verified employment eligibility determination.

### Ranking Governance

Technical ranking scores must not be interpreted as:

- Probability of hiring
- Probability of receiving an interview
- Verified candidate qualification
- Employer approval
- Work authorization confirmation
- Validated comparative candidate merit

---

## Data Governance and Privacy

CareerPilot AI minimizes intentional persistent storage of sensitive resume-related data.

### Data Handling Matrix

| Data | Local Processing | External Transmission | Intentional SQLite Storage |
| --- | --- | --- | --- |
| Original Resume | Yes | Not as original file in current integration | No |
| Extracted Resume Text | Yes | With explicit AI consent | No |
| Candidate Profile | Yes | Derived through configured AI provider | No |
| Search Query | Yes | Where required by public source integration | Optional |
| Public Job Metadata | Yes | Retrieved from providers | Selected records |
| Original Job Description | Yes | Not additionally transmitted by drafting | No |
| Opportunity Notes | Yes | Not by implemented tracking workflow | Yes |
| Application Status | Yes | No employer-side submission | Yes |
| Generated Drafts | Yes | No additional LLM call | No |
| Saved Search Definitions | Yes | Used in discovery workflows | Yes |
| Observed Listing URLs | Yes | Public source references | Yes |

### Trust Boundaries

```mermaid
flowchart TD
    A["User-Controlled Local Data"] --> B["Local Application"]
    B -->|Explicit Resume Consent| C["Configured AI Provider"]
    B -->|Public Discovery Requests| D["Job Feed Providers"]
    B --> E["Local SQLite Database"]
    E --> F["Private Backup Storage"]
```

### Privacy Limitations

The application does not provide:

- SQLite encryption at rest
- Backup encryption
- Guaranteed deletion of system temporary artifacts
- External AI provider retention control
- Multi-user data isolation
- A comprehensive privacy-compliance certification

The user must review the configured provider's data handling terms before consenting to resume processing.

### Repository Publication Hygiene

Never publish:

- Real API keys
- Private `.env` files
- Original resumes
- Raw private candidate-profile exports
- SQLite databases
- Private backups
- Personal notes
- Unredacted screenshots
- Sensitive application logs

Ignoring a file does not remove sensitive information that was already committed to Git history.

See [SECURITY.md](SECURITY.md) for additional publication safeguards.

---

## Reliability and Failure Handling

Reliability controls are distributed across document processing, provider integration, validation, database operations, and operational tooling.

### Failure Handling Matrix

| Failure | Implemented Response |
| --- | --- |
| Unsupported resume format | Reject upload |
| Empty resume upload | Return controlled error |
| Oversized document | Reject resource-intensive input |
| Corrupted PDF | Return parsing error |
| Invalid DOCX archive | Return parsing error |
| Scanned document without text | Readability warning or analysis rejection |
| Missing AI consent | Reject external analysis |
| Missing provider API key | Return configuration error |
| AI HTTP failure | Return controlled provider error |
| AI timeout | Return timeout error |
| Invalid structured output | One eligible bounded retry |
| Persistent invalid model output | Reject profile |
| Individual job-source failure | Return warnings and continue where possible |
| Duplicate saved URL | Return existing opportunity |
| Invalid database operation | Roll back transaction |
| Missing local resource | Return not-found response |
| Failed backup verification | Reject or remove incomplete backup |
| Invalid restore candidate | Return restore validation failure |

### Reliability Boundaries

The application does not currently implement:

- Distributed retries
- Circuit breakers
- Background task queues
- Distributed caching
- Production monitoring infrastructure
- Service-level availability guarantees
- Distributed transaction coordination

These mechanisms may become relevant in a different deployment architecture.

---

## Operational Tooling

Operational commands are exposed through the local Python CLI.

### Available Commands

| Command | Responsibility |
| --- | --- |
| python -m app.ops check | Local database and configuration inspection |
| python -m app.ops backup | Consistent SQLite backup |
| python -m app.ops restore-drill | Non-destructive restore verification |
| python -m app.ops release-check | Offline local release assessment |

### Database Integrity Inspection

The integrity command performs a read-oriented SQLite inspection and reports whether the expected local data store is initialized and healthy.

A missing database is treated differently from database corruption.

### Local Release Assessment

The release-check component evaluates conditions including:

- Required repository artifacts
- Database status
- Expected application tables
- HTTPS provider configuration
- AI key presence as a separate reported flag
- Remaining manual verification tasks

The local readiness calculation does not directly require an AI API key.

An initialized healthy database and valid remaining release conditions may produce:

```text
local_ready: true

ai_key_present: false

public_deployment_ready: false
```

AI-assisted candidate extraction still requires a valid provider configuration and key.

### Liveness Versus Readiness

```text
Liveness:
    The application can respond to a basic health request.

Local Release Readiness:
    Selected offline configuration and database conditions pass.

Production Readiness:
    Not established by either of the above.
```

---

## Testing Architecture

CareerPilot AI contains an automated pytest regression suite.

The testing architecture validates multiple application subsystems.

### Test Categories

| Category | Coverage Area |
| --- | --- |
| API Testing | Request and response behavior |
| Resume Parsing | PDF and DOCX processing |
| Candidate Extraction | Structured model responses and evidence checks |
| Job Discovery | Provider normalization and filtering |
| Matching | Technical relevance rules |
| Multi-Role Search | Multiple requested roles |
| Grouping | Geographic variant handling |
| Recommendations | Candidate-aware grouped results |
| Profile Reliability | Resume metadata reconciliation |
| Dashboard | Selected browser asset and endpoint behavior |
| Application Assistant | Draft-generation contracts |
| Opportunity Management | Local state operations |
| Search Intelligence | Advanced filters and manual baselines |
| Security | Local host and origin restrictions |
| Release Checks | Local readiness behavior |
| Backup and Recovery | SQLite backup and restore validation |

### Example Test Files

| File | Primary Responsibility |
| --- | --- |
| tests/test_api.py | Basic API behavior |
| tests/test_resume_parser.py | Document ingestion |
| tests/test_candidate_extractor.py | AI profile validation |
| tests/test_job_discovery.py | Public source integration logic |
| tests/test_job_matching.py | Technical ranking |
| tests/test_phase3_6_grouped.py | Geographic grouping |
| tests/test_phase3_7_grouped_recommendations.py | Candidate-aware group scoring |
| tests/test_phase5_application_assistant.py | Local drafting |
| tests/test_phase6_job_intelligence.py | Advanced search |
| tests/test_phase7_security.py | Security boundaries |
| tests/test_phase8_release.py | Release readiness |
| tests/test_phase8_restore_drill.py | Recovery validation |

### Test Execution

```bash
python -m pytest -q
```

### Continuous Integration

```mermaid
flowchart TD
    A["Git Push or Pull Request"] --> B["GitHub Actions"]
    B --> C["Python 3.10 Environment"]
    B --> D["Python 3.11 Environment"]
    C --> E["Dependency Installation"]
    D --> F["Dependency Installation"]
    E --> G["Pytest Regression Suite"]
    F --> H["Pytest Regression Suite"]
    G --> I["CI Results"]
    H --> I
```

The workflow:

- Runs on pushes to main.
- Runs on pull requests.
- Uses an Ubuntu runner.
- Tests Python 3.10 and Python 3.11.
- Installs the project with development dependencies.
- Executes the pytest suite.

See [.github/workflows/ci.yml](.github/workflows/ci.yml).

---

## Verified Engineering Results

### Repository Audit Snapshot

The current engineering review was anchored to the following repository commit:

```text
e949f48613d232fe8bf56e1147e0cc1a9ddaac6b
```

At that snapshot:

| Repository Property | Verified Value |
| --- | ---: |
| Tracked Files | 94 |
| Source Python Modules in app/ | 41 |
| Test Files | 23 |
| Documented API Operations | 21 |
| Supported Public Provider Integrations | 4 |
| Principal SQLite Application Tables | 4 |
| Published Local Release | v1.0.0-local |

### Verified CI Results

The GitHub Actions run associated with the audited main-branch commit completed successfully.

| Environment | Passed | Failed | Warnings | Reported Duration |
| --- | ---: | ---: | ---: | ---: |
| Python 3.10 | 178 | 0 | 1 | 2.20 seconds |
| Python 3.11 | 178 | 0 | 1 | 1.75 seconds |

Source: [Verified GitHub Actions run](https://github.com/mahmmooudian/careerpilot-ai/actions/runs/38771395895).

The warning concerns a TestClient dependency deprecation.

The durations describe the recorded test execution, not production latency or end-to-end application performance.

### Independent Local Verification

Additional smoke checks were performed using synthetic records and an isolated temporary database.

| Verification | Result |
| --- | --- |
| Health endpoint | Passed |
| Dashboard response | Passed |
| OpenAPI response | Passed |
| Untrusted host rejection | Passed |
| Cross-origin write rejection | Passed |
| Resume analysis without consent | Rejected as expected |
| Opportunity creation | Passed |
| Duplicate opportunity handling | Passed |
| Opportunity updates | Passed |
| Activity history recording | Passed |
| Saved search creation | Passed |
| Database integrity | Passed |
| Backup creation | Passed |
| Isolated restore verification | Passed |

The local smoke checks did not require a real resume or a live AI provider request.

The full pytest suite was verified from the recorded GitHub Actions logs rather than independently re-executed during this audit.

### Illustrative Discovery Snapshot

The supplied dashboard screenshot displays:

| Indicator | Displayed Value |
| --- | ---: |
| Listings Assessed | 430 |
| Job Groups | 8 |
| Geographic Variants | 14 |
| Sources Checked | 4 |

These values represent one historical development-session snapshot.

They do not establish current vacancy availability, ranking accuracy, provider completeness, or hiring outcomes.

### Verification Boundary

No measured hiring success rate, retrieval precision, resume extraction accuracy, or production performance benchmark is claimed.

Live provider availability and target-machine Docker operation require separate verification.

---

## AI Evaluation Strategy

The existing automated tests validate implemented behavior, API contracts, and selected regression cases.

Engineering correctness and AI recommendation quality are distinct evaluation problems.

### Proposed Retrieval Evaluation

A future evaluation dataset should include:

- Representative job queries
- Candidate profiles
- Relevant job listings
- Irrelevant job listings
- Ambiguous requirements
- Geographic restrictions
- Human relevance annotations

### Precision at K

Measures the proportion of retrieved top-K results considered relevant.

```text
Precision@K =
    Relevant Results in Top K / K
```

### Recall at K

Measures the proportion of known relevant items retrieved within the top-K results.

```text
Recall@K =
    Relevant Results in Top K / Total Relevant Items
```

Recall evaluation requires a defined and sufficiently annotated candidate pool.

### Mean Reciprocal Rank

Measures the rank of the first relevant result across evaluation queries.

```text
Reciprocal Rank =
    1 / Rank of First Relevant Result

MRR =
    Mean Reciprocal Rank Across Queries
```

Queries without a retrieved relevant result receive a reciprocal rank of zero.

### Normalized Discounted Cumulative Gain

NDCG evaluates ranked results using graded relevance judgments.

```text
DCG@K =
    Sum from rank 1 to K of:

    (2^relevance - 1) / log2(rank + 1)

NDCG@K =
    DCG@K / Ideal DCG@K
```

A documented convention is required for queries with zero ideal gain.

### Proposed Evidence Evaluation

Future profile-extraction evaluation should measure:

- Claim-level accuracy
- Unsupported claim rate
- Skill extraction precision
- Skill extraction recall
- Evidence alignment accuracy
- Date extraction accuracy
- Project identification accuracy
- Missing information rate
- Schema validity rate

### Unsupported Claim Rate

```text
Unsupported Claim Rate =
    Number of Unsupported Extracted Claims
    / Total Evaluated Extracted Claims
```

A future evaluation should explicitly define unsupported claims and denominator behavior.

### Evaluation Status

These metrics are proposed engineering evaluation targets.

The repository does not yet include a validated labeled ranking benchmark or measured results for these metrics.

---

## Engineering Design Decisions

### Decision 1: Local-First Architecture

**Decision:** Run the analytical workspace primarily on the user's local machine.

**Rationale:** Resume information, job notes, and application tracking may be sensitive.

**Benefits:**

- Reduced unnecessary hosted storage
- Simpler deployment
- Local control over opportunity records

**Trade-off:** No built-in multi-user synchronization or hosted account infrastructure.

---

### Decision 2: Consent-Gated AI Processing

**Decision:** Require explicit consent before sending extracted resume text to the configured model provider.

**Rationale:** Resume information may contain personal and professional details.

**Benefits:**

- Explicit external-processing boundary
- User control
- Local parsing remains separately available

**Trade-off:** External candidate profiling depends on provider availability and consent.

---

### Decision 3: Structured Candidate Contracts

**Decision:** Validate model-generated profiles using Pydantic schemas.

**Rationale:** Free-form model output is unsuitable as an unrestricted analytical contract.

**Benefits:**

- Predictable fields
- Structured downstream processing
- Input and output validation
- Regression testability

**Trade-off:** Schema validity does not establish factual correctness.

---

### Decision 4: Deterministic Matching

**Decision:** Use inspectable heuristic relevance rules rather than an opaque hiring prediction model.

**Rationale:** Users should understand why an opportunity is ranked.

**Benefits:**

- Explainability
- Reproducible scoring for fixed inputs and reference time
- Direct rule inspection
- No additional LLM request per listing

**Trade-off:** Limited semantic coverage and manually defined scoring weights.

---

### Decision 5: Read-Only Public Job Discovery

**Decision:** Retrieve supported public job information without employer account automation.

**Rationale:** Discovery should remain separate from consequential external actions.

**Benefits:**

- Reduced operational risk
- Clear provider boundaries
- No automated submissions

**Trade-off:** Vacancy coverage depends on the explicitly configured sources.

---

### Decision 6: Geographic Variant Preservation

**Decision:** Group normalized company and title matches while retaining surviving regional variants.

**Rationale:** Related job titles may have different geographical restrictions.

**Benefits:**

- Reduced visual repetition
- Preserved location information
- Independent review of source links

**Trade-off:** Heuristic grouping may merge distinct requisitions.

---

### Decision 7: Local Application Drafting

**Decision:** Generate editable application text using deterministic local templates.

**Rationale:** Application materials require factual control and human review.

**Benefits:**

- No additional model request
- Predictable generation
- Reduced external data transmission

**Trade-off:** Limited personalization and potential propagation of incorrect supplied profile fields.

---

### Decision 8: SQLite Persistence

**Decision:** Use SQLite for the single-user workspace.

**Rationale:** The implemented scope does not require distributed database infrastructure.

**Benefits:**

- Lightweight deployment
- Transaction support
- Local storage
- Consistent backup mechanisms

**Trade-off:** No hosted access isolation or built-in application-level encryption.

---

### Decision 9: Non-Destructive Restore Verification

**Decision:** Restore backup content into isolated in-memory SQLite for validation.

**Rationale:** Recovery tests should not overwrite active user state.

**Benefits:**

- Integrity checking
- Table verification
- Foreign key verification
- Record-count comparison
- Reduced risk to the live database

**Trade-off:** It does not represent a complete disaster-recovery or production failover exercise.

---

### Decision 10: Localhost-Only Deployment

**Decision:** Restrict the intended operating environment to a local single-user service.

**Rationale:** The application does not implement account authentication or multi-tenant authorization.

**Benefits:**

- Smaller intended network exposure
- Clear operational boundary
- Simpler local deployment

**Trade-off:** Public deployment requires a new security and infrastructure design.

Additional design rationale is documented in [docs/design-decisions.md](docs/design-decisions.md).

---

## Installation and Quick Start

### Prerequisites

- Python 3.10 or later
- Git
- Windows PowerShell for the documented native commands
- Internet access for dependency installation
- Internet access for public job feeds
- AI provider API key only for external AI-assisted resume processing

Python 3.10 and 3.11 are the versions verified by the recorded CI workflow.

### Step 1: Clone the Repository

```powershell
git clone https://github.com/mahmmooudian/careerpilot-ai.git
cd careerpilot-ai
```

### Step 2: Create a Virtual Environment

```powershell
py -3 -m venv .venv
```

### Step 3: Install Dependencies

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip

.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

### Step 4: Configure the Environment

```powershell
Copy-Item .env.example .env
```

Open the new `.env` file using a local editor.

Configure an AI key only if external candidate-profile extraction is required.

Never publish the real `.env` file.

### Step 5: Execute Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

### Step 6: Start CareerPilot AI

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### Step 7: Open the Application

| Resource | URL |
| --- | --- |
| Dashboard | http://127.0.0.1:8000/app |
| API Documentation | http://127.0.0.1:8000/docs |
| Health Endpoint | http://127.0.0.1:8000/health |
| OpenAPI Schema | http://127.0.0.1:8000/openapi.json |

For an existing private installation, preserve existing data and configuration rather than overwriting them with a fresh public repository checkout.

---

## Configuration Reference

The supplied `.env.example` contains non-secret configuration examples.

### AI Configuration

```dotenv
AI_API_KEY=
AI_BASE_URL=https://api.groq.com/openai/v1
AI_MODEL=openai/gpt-oss-120b
```

### Job Provider Configuration

```dotenv
JOB_REMOTIVE_ENABLED=true

JOB_GREENHOUSE_BOARDS=
JOB_LEVER_SITES=
JOB_ASHBY_BOARDS=
```

Employer board configuration accepts supported public board or site identifiers rather than arbitrary endpoint URLs.

### Configuration Variables

| Variable | Purpose |
| --- | --- |
| AI_API_KEY | External AI provider authentication |
| AI_BASE_URL | Configured HTTPS model provider endpoint |
| AI_MODEL | Selected external model |
| JOB_REMOTIVE_ENABLED | Enable or disable Remotive discovery |
| JOB_GREENHOUSE_BOARDS | Configured Greenhouse board identifiers |
| JOB_LEVER_SITES | Configured Lever site identifiers |
| JOB_ASHBY_BOARDS | Configured Ashby board identifiers |
| CAREERPILOT_DATA_DIR | Optional local database directory |
| CAREERPILOT_DOCKER_LOCAL | Explicit Docker-local boundary mode |

The Docker-local control is intended for the supplied loopback-published Compose configuration and should not be used to expand public network access.

### API Key Boundary

Public job discovery does not require an AI provider key.

Resume-aware external profile extraction does require a configured and usable key.

---

## Usage

### Workflow 1: Local Resume Parsing

1. Open the dashboard.
2. Upload a supported PDF or DOCX resume.
3. Inspect the extracted text.
4. Review document quality warnings.

Local parsing does not require external AI consent.

### Workflow 2: AI-Assisted Profile Extraction

1. Upload a supported resume.
2. Review external processing information.
3. Explicitly grant consent.
4. Request structured profile extraction.
5. Review candidate fields and evidence warnings.
6. Correct unsupported or incomplete information before using it.

### Workflow 3: Job Discovery

1. Specify one or more target roles.
2. Configure optional location and remote filters.
3. Retrieve public job listings.
4. Inspect provider warnings.
5. Review original source links.

### Workflow 4: Candidate-Aware Matching

1. Provide the resume and required consent.
2. Specify target roles.
3. Review the extracted candidate evidence.
4. Inspect technical scores.
5. Review matched skills and verification flags.
6. Confirm actual employer eligibility requirements.

### Workflow 5: Opportunity Tracking

1. Save a selected listing.
2. Update its application stage.
3. Record private notes.
4. Set a follow-up date.
5. Add interview datetime information if applicable.
6. Review activity history.

### Workflow 6: Application Preparation

1. Provide a reviewed candidate profile.
2. Provide the original job description.
3. Generate local resume and cover-letter text.
4. Inspect matched technologies.
5. Review unsupported or unverified requirements.
6. Edit all generated claims.
7. Submit the application manually if appropriate.

### Workflow 7: Saved Search Comparison

1. Define an advanced search configuration.
2. Save the search profile.
3. Run a manual check to establish a baseline.
4. Run later manual checks.
5. Review newly observed links.
6. Verify whether each listing is actually available.

---

## Docker Deployment

The repository includes Docker and Docker Compose configuration for optional local operation.

### Container Characteristics

- Python 3.11 slim base image
- Non-root application user
- Local data volume
- Health check
- Host-loopback port publication
- Read-only container filesystem configuration
- Dropped Linux capabilities
- No-new-privileges configuration
- Temporary filesystem for required temporary files

### Start the Local Container

```bash
docker compose up --build -d
```

### Inspect Container Status

```bash
docker compose ps
```

### Inspect Recent Logs

```bash
docker compose logs --tail 30
```

### Local Access

```text
http://127.0.0.1:8000/app
```

### Network Boundary

The supplied Compose configuration publishes the host port using:

```text
127.0.0.1:8000:8000
```

The process listens on the container interface internally.

This does not authorize public exposure or untrusted Docker network access.

### Stop the Container

```bash
docker compose down
```

The named volume remains available under normal Compose shutdown.

Deleting the volume also deletes its application database.

Do not remove the volume without an appropriate backup.

### Deployment Verification Boundary

The configuration files are included in the repository.

Successful container startup, local networking, and persistent storage behavior must be verified on the target machine.

The Docker configuration was inspected but not independently executed during the repository audit.

---

## Backup and Recovery

The application provides local database backup and restore verification commands.

### Database Health Check

```powershell
.\.venv\Scripts\python.exe -m app.ops check
```

### Create a Private Backup Directory

```powershell
$backupDir = "$env:USERPROFILE\Documents\CareerPilotBackups"

New-Item -ItemType Directory -Force -Path $backupDir
```

### Create a Backup

```powershell
.\.venv\Scripts\python.exe -m app.ops backup --destination $backupDir
```

The backup destination must already exist and must be separate from the live database directory.

The backup process uses SQLite's consistent backup mechanism.

### Select the Latest Backup

```powershell
$backup = Get-ChildItem "$backupDir\careerpilot_backup_*.sqlite3" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1
```

### Execute a Restore Drill

```powershell
.\.venv\Scripts\python.exe -m app.ops restore-drill --backup "$($backup.FullName)"
```

### Recovery Verification Workflow

```mermaid
flowchart TD
    A["Live SQLite Database"] --> B["Consistent Backup"]
    B --> C["Backup Integrity Review"]
    C --> D["Restore into Isolated Memory"]
    D --> E["Validate Required Tables"]
    E --> F["Foreign Key Check"]
    F --> G["Compare Record Counts"]
    G --> H["Discard Test Database"]
```

### Restore Safety

The restore drill:

- Does not overwrite the live database.
- Opens the supplied backup for verification.
- Copies backup contents into isolated memory.
- Validates required application tables.
- Checks database integrity.
- Checks foreign key consistency.
- Compares record counts.
- Discards the in-memory restoration.

A restore drill is verification of backup recoverability within the implemented test procedure, not a full operational disaster-recovery plan.

---

## Reproducibility

The repository supports source-level reproducibility through versioned Python code, dependency declarations, automated tests, configuration templates, and documented setup procedures.

### Reproducibility Artifacts

| Artifact | Responsibility |
| --- | --- |
| pyproject.toml | Project metadata and dependencies |
| .env.example | Non-secret configuration template |
| .github/workflows/ci.yml | CI test workflow |
| tests/ | Automated behavior verification |
| Dockerfile | Container build definition |
| compose.yaml | Local deployment configuration |
| CHANGELOG.md | Release development history |
| docs/ | Engineering documentation |
| Git Tag | Versioned source release |

### Release Reference

[v1.0.0-local](https://github.com/mahmmooudian/careerpilot-ai/releases/tag/v1.0.0-local)

### Current Reproducibility Limitations

- Dependency versions are specified using ranges.
- A fully resolved dependency lockfile is not included.
- Provider responses may change.
- Public job availability changes over time.
- External AI responses may vary.
- Time-derived ranking contributions depend on the reference time.
- Docker base-image contents may change.
- External service configuration differs between environments.

### Deterministic Processing Boundary

The matching and drafting components use deterministic rules.

Equivalent verified inputs and equivalent reference conditions are required for equivalent results.

External model generation and live job discovery remain variable inputs.

---

## Known Issues

### 1. Partial Semantic Evidence Validation

**Priority: High**

The current evidence-validation implementation verifies quotation presence but does not independently establish semantic entailment for every extracted field.

A synthetic test demonstrated that an unsupported skill label can survive when its source quotation is present but unrelated.

Required improvements:

- Skill-name and quotation alignment
- Context-aware evidence verification
- Explicit evidence trust states
- Unsupported claim regression tests

### 2. Greenhouse Timestamp Semantics

**Priority: Medium**

The current normalization maps Greenhouse `updated_at` into the common `published_at` field.

Update time does not necessarily represent original publication time.

This can affect freshness-related filtering and scoring.

Required improvements:

- Separate publication and update timestamps
- Preserve date provenance
- Use explicit source-date semantics in filtering

### 3. Candidate Ranking Evaluation Gap

**Priority: Medium**

The project has automated behavioral tests but does not include a validated labeled relevance benchmark.

Technical score quality and ranking effectiveness have not been independently measured using Precision@K, Recall@K, MRR, or NDCG.

### 4. Score Calibration

**Priority: Medium**

The current technical scoring schema accepts a zero-to-one-hundred range, but the theoretical maximum contribution is 86.

The score is an uncalibrated ranking indicator rather than a statistical percentage.

Its presentation and interpretation should remain explicit.

### 5. Dependency Locking

**Priority: Medium**

Dependency versions use permitted version ranges rather than a fully resolved lockfile.

Future installations may resolve different compatible dependency versions.

### 6. Provider Request Accounting

**Priority: Medium**

Remotive request accounting and provider caching are maintained in memory.

The implementation is not a globally synchronized or distributed request-budget system.

### 7. Heuristic Deduplication

**Priority: Medium**

Company, title, and location normalization may reduce listings that represent distinct employer requisitions.

A stronger identity model could preserve additional provider-specific requisition metadata.

### 8. Saved Opportunity Context Handoff

**Priority: Improvement**

Preparing application drafts from saved opportunities may still require manually supplying the original job description and candidate profile.

### 9. TestClient Deprecation Warning

**Priority: Maintenance**

The verified CI executions completed with one dependency-related TestClient deprecation warning.

Dependency compatibility should be reviewed before future upgrades.

### 10. Legacy Release Documentation

**Priority: Documentation**

Some supporting setup and release documents imply that an absent AI key can directly prevent local readiness.

The current implementation reports key presence separately from its local readiness calculation.

The supporting documentation should be aligned with the actual behavior.

### 11. Missing Repository License

**Priority: Owner Decision**

The repository is publicly visible but does not include an explicit open-source license.

A future license selection requires the repository owner's deliberate approval.

---

## System Limitations

### AI Limitations

- External model output may contain inaccuracies.
- Evidence checks do not guarantee semantic correctness.
- Recommended roles are suggestions.
- No trained hiring-probability model exists.
- No independently validated extraction accuracy is reported.
- No calibrated candidate opportunity probability is available.

### Retrieval Limitations

- Only implemented public providers are searched.
- Configured employer boards determine coverage.
- Result pools are bounded.
- External providers may change or become unavailable.
- Candidate ranking uses a limited skill taxonomy.
- Location filtering is heuristic.
- Publication dates may be missing or ambiguous.
- Duplicate reduction may merge distinct postings.

### Operational Limitations

- No automated job applications.
- No employer account actions.
- No recruiter messaging.
- No scheduled background monitoring.
- No automatic search notifications.
- No distributed request coordination.

### Security Limitations

- No public authentication.
- No multi-user authorization.
- No database encryption at rest.
- No encrypted backup mechanism.
- No comprehensive platform rate-limiting system.
- No full streaming payload enforcement.
- No independently verified production security assessment.

### Engineering Limitations

- No fully resolved dependency lockfile.
- No established production observability infrastructure.
- No versioned ranking benchmark.
- No comprehensive end-to-end browser automation claim.
- No independently verified Docker execution during the repository audit.

---

## Production Readiness

The current release is intended for individual localhost use.

It should not be described as a production-ready public SaaS platform.

### Current and Future Engineering Capabilities

| Capability | Current Implementation | Production Requirement |
| --- | --- | --- |
| Authentication | Local network boundary | Verified user authentication |
| Authorization | Single-user operation | Explicit access policies |
| Persistence | Local SQLite | Managed and isolated data storage |
| Encryption | No application-level at-rest encryption | Appropriate encryption controls |
| Secret Management | Environment configuration | Managed secret lifecycle |
| Rate Limiting | Limited provider instance controls | Managed service-level policies |
| Monitoring | Basic local health tooling | Structured operational observability |
| Recovery | Local backup and restore drill | Documented disaster recovery |
| Deployment | Native local and optional Compose | Hardened deployment infrastructure |
| AI Governance | Consent and review controls | Expanded evidence and policy verification |
| AI Evaluation | Behavioral regression tests | Versioned relevance and evidence benchmarks |

Any future hosted deployment requires a separate threat model, architecture review, privacy assessment, and security implementation.

---

## Roadmap

The v1.0.0-local feature baseline is intentionally frozen.

The following items represent possible future engineering improvements.

### Phase 1: Evidence Reliability

- [ ] Enforce claim-to-evidence alignment.
- [ ] Introduce explicit evidence trust states.
- [ ] Validate unsupported skill assertions.
- [ ] Strengthen project technology grounding.
- [ ] Add field-level provenance.
- [ ] Expand adversarial profile validation.

### Phase 2: Ranking Evaluation

- [ ] Build a labeled opportunity relevance dataset.
- [ ] Establish retrieval baselines.
- [ ] Implement Precision@K evaluation.
- [ ] Implement Recall@K evaluation.
- [ ] Implement MRR evaluation.
- [ ] Implement NDCG evaluation.
- [ ] Evaluate taxonomy coverage.
- [ ] Analyze false-positive recommendations.
- [ ] Review score normalization and interpretation.

### Phase 3: Discovery Engineering

- [ ] Separate publication and update timestamps.
- [ ] Strengthen provider-specific identity handling.
- [ ] Review duplicate reduction behavior.
- [ ] Introduce more precise requirement extraction.
- [ ] Improve shared provider request accounting.
- [ ] Evaluate additional authorized public sources.

### Phase 4: Application Workflow

- [ ] Improve saved-opportunity context handoff.
- [ ] Add richer draft-review workflows.
- [ ] Add formatted document export.
- [ ] Improve candidate evidence annotations.
- [ ] Add user-controlled application templates.

### Phase 5: Reproducibility and Quality

- [ ] Introduce dependency locking.
- [ ] Introduce dependency vulnerability checks.
- [ ] Add code-quality checks to CI.
- [ ] Expand automated browser tests.
- [ ] Introduce versioned evaluation datasets.
- [ ] Add deterministic evaluation commands.
- [ ] Document updated Architecture Decision Records.
- [ ] Align supporting release documentation with implementation.

### Phase 6: Operational Extensions

- [ ] Evaluate opt-in scheduled search checks.
- [ ] Introduce explicitly authorized notifications.
- [ ] Expand local operational diagnostics.
- [ ] Improve backup management.
- [ ] Document recovery procedures.
- [ ] Evaluate encrypted local storage options.

### Phase 7: Hosted Architecture Research

- [ ] Define a separate threat model.
- [ ] Implement authentication and authorization.
- [ ] Establish account-level data isolation.
- [ ] Introduce managed service-level rate limits.
- [ ] Implement robust request-body controls.
- [ ] Design secure hosted deployment.
- [ ] Establish privacy and data retention policies.
- [ ] Introduce production monitoring and auditing.

### Repository Governance

- [ ] Select an explicit repository license.
- [ ] Maintain versioned releases.
- [ ] Update documentation with verified behavior changes.

None of the unchecked roadmap items should be interpreted as existing functionality.

---

## Documentation

| Resource | Description |
| --- | --- |
| [Technical Architecture](docs/architecture.md) | Architecture layers, data flows, and trust boundaries |
| [Engineering Design Decisions](docs/design-decisions.md) | Architectural decisions and trade-offs |
| [Windows Setup Guide](docs/setup-windows.md) | Native installation and local deployment |
| [Security and Privacy Policy](SECURITY.md) | Security boundaries and publication requirements |
| [Release Checklist](docs/release-checklist.md) | Release verification and manual checks |
| [Release Notes](docs/github-release-notes.md) | Initial local release description |
| [Changelog](CHANGELOG.md) | Version history |
| [Portfolio Description](docs/portfolio-copy.md) | Project presentation material |
| [GitHub Publication Guide](docs/publish-to-github-fa.md) | Repository publication guidance |
| [Publication Start Guide](PUBLICATION_START_HERE_FA.md) | Initial publication instructions |
| [CI Workflow](.github/workflows/ci.yml) | Automated test configuration |
| [Published Release](https://github.com/mahmmooudian/careerpilot-ai/releases/tag/v1.0.0-local) | Versioned local release |

---

## Skills Demonstrated

### Artificial Intelligence Engineering

- Large language model integration
- Structured AI output validation
- Consent-gated model processing
- Evidence-aware extraction
- Prompt design
- Human-in-the-loop workflows
- AI output reliability
- Explainable analytical systems
- AI governance boundaries

### Information Retrieval

- Multi-source retrieval
- Query processing
- Title relevance rules
- Keyword ranking
- Skill overlap scoring
- Duplicate reduction
- Result grouping
- Diversification
- Advanced filtering

### Backend Engineering

- Python application architecture
- FastAPI
- Pydantic data modeling
- REST API design
- External HTTP integrations
- Request validation
- Error handling
- Domain service separation
- Configuration management

### Data Engineering

- Document ingestion
- Structured data extraction
- Data normalization
- Metadata handling
- Schema validation
- Relational data modeling
- SQLite transaction management
- Data provenance

### Security and Privacy Engineering

- Local access boundaries
- Origin validation
- Browser security headers
- Sensitive configuration handling
- File-processing constraints
- Data minimization principles
- Controlled external processing
- Private data storage boundaries

### Software Quality Engineering

- Unit and integration testing
- Regression testing
- Mocked provider interactions
- GitHub Actions
- Python version-matrix testing
- Backup verification
- Restore validation
- Release assessment
- Technical documentation

### Deployment Engineering

- Local ASGI application operation
- Python virtual environments
- Application packaging
- Docker configuration
- Docker Compose
- Local persistent volumes
- Health checks
- Operational command-line tooling

---

## Project Status

**Available Release: v1.0.0-local**

**Engineering Status: Implemented Local-First AI-Assisted Job Intelligence Platform**

### Available Components

- Working local browser dashboard
- FastAPI backend
- Structured candidate extraction
- Public job discovery integrations
- Explainable technical matching
- Geographic opportunity grouping
- Advanced filtering
- Local opportunity management
- Manual saved-search comparison
- Local application drafting
- SQLite persistence
- Security middleware
- Backup and restore tooling
- Automated regression suite
- GitHub Actions continuous integration
- Docker configuration
- Engineering documentation

### Verified Quality Evidence

- 178 passing tests in the audited GitHub Actions run.
- Successful recorded CI jobs for Python 3.10 and 3.11.
- Successful additional isolated local smoke checks.
- Verified temporary SQLite backup and restore exercise.
- Documented AI governance and local deployment boundaries.

### Remaining Engineering Work

- Stronger semantic evidence validation
- Versioned ranking and extraction evaluation
- Provider timestamp semantics
- Dependency reproducibility
- Expanded automated quality checks
- Outstanding documentation inconsistencies
- Explicit repository licensing

CareerPilot AI demonstrates the integration of AI-assisted document intelligence, explainable information retrieval, analytical application workflows, local data management, and controlled engineering boundaries.

The system is intended to support informed human decisions without automating consequential employment actions.

---

## Author

**Amir Mohammad Mahmoudian**

AI Engineer | Machine Learning | LLM Systems | AI Agents | Data Engineering | Applied Artificial Intelligence

- [GitHub](https://github.com/mahmmooudian)
- [LinkedIn](https://www.linkedin.com/in/amirmohmmadmahmoudian/)
- [Portfolio](https://mahmmooudian.github.io/)

---

## License

No explicit open-source license has been selected for this repository.

Public source visibility alone does not establish open-source licensing permissions.

A license may be added after a deliberate decision by the repository owner.

---

**CareerPilot AI**

**Evidence-Aware Intelligence | Explainable Recommendations | Human-Governed Decisions**
