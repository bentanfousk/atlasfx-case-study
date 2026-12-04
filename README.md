
# AtlasFX — Multi-Agent Financial Intelligence Platform

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-Machine_Learning-2E8B57)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> Technical portfolio case study — original source code, proprietary
> algorithms, model artifacts and confidential datasets are not included.

## Overview

AtlasFX is an end-to-end financial intelligence platform designed
to analyze foreign exchange markets through a combination of
machine learning, financial time-series analysis, multi-agent
systems and full-stack software engineering.

The system combines heterogeneous financial information, including
market prices, macroeconomic indicators, economic events and
cross-asset relationships, to generate structured analytical
insights and short-term market direction assessments.

Rather than relying on a single predictive model, AtlasFX adopts
a modular multi-agent architecture that separates predictive
modeling, contextual analysis, market regime identification,
decision aggregation and risk assessment.

The project bridges the gap between experimental machine learning
workflows and integrated software systems by incorporating automated
data ingestion, scheduled inference, asynchronous backend services,
relational databases and an interactive frontend.

---

## Project Highlights

| Engineering Area | Technical Scope |
|---|---|
| Multi-Agent Architecture | 7 specialized analytical and decision-making components |
| Machine Learning | Classification, gradient boosting and clustering |
| Financial Analytics | Technical, macroeconomic, sentiment and cross-asset analysis |
| Time-Series Engineering | Multi-frequency data processing and temporal alignment |
| Model Evaluation | Walk-forward validation and chronological data splitting |
| Model Integration | Standardized interfaces and serialized model artifacts |
| Inference | Automated, scheduled analytical execution |
| Backend | Asynchronous REST API and real-time communication architecture |
| Database | Relational persistence and version-controlled schema migrations |
| Frontend | Interactive financial intelligence dashboard |
| Infrastructure | Containerized multi-service development environment |

---

## 1. System Architecture

AtlasFX separates the machine learning lifecycle from application
services and presentation logic.

The following diagram provides a simplified conceptual representation
of the platform. Proprietary interactions, internal decision rules
and implementation details are intentionally omitted.

```mermaid
flowchart TD
    A["Market Data"] --> ING["Data Ingestion"]
    B["Macroeconomic Data"] --> ING
    C["Economic Events"] --> ING
    D["Cross-Asset Data"] --> ING

    ING --> DATA["Data Processing and Persistence"]
    DATA --> FE["Temporal Feature Engineering"]

    FE --> AG1["Technical Analysis"]
    FE --> AG2["Sentiment Analysis"]
    FE --> AG3["Macroeconomic Analysis"]
    FE --> AG4["Correlation Analysis"]
    FE --> AG5["Market Regime Analysis"]

    AG1 --> ORCH["Analytical Orchestration"]
    AG2 --> ORCH
    AG3 --> ORCH
    AG4 --> ORCH
    AG5 --> ORCH

    ORCH --> DEC["Decision and Risk Assessment"]
    DEC --> API["Application Services"]
    API <--> DB[("PostgreSQL")]
    API --> UI["Interactive Dashboard"]
```

### Architectural Principles

- Separation of machine learning logic from backend services.
- Modular analytical components with standardized interfaces.
- Explicit input and output contracts.
- Centralized pipeline orchestration.
- Independent model training and inference workflows.
- Persistent storage of analytical outputs.
- Separation between offline experimentation and runtime execution.
- Type-safe communication between frontend and backend.
- Containerized service integration.

---

## 2. Multi-Agent Analytical System

The analytical architecture consists of seven specialized
components, each addressing a distinct financial or
decision-making objective.

| Agent | Responsibility |
|---|---|
| Technical Agent | Machine learning-based analysis of historical market behavior and short-term price direction |
| Sentiment Agent | Analysis of economic event surprises and associated market context |
| Correlation Agent | Identification of relationships between currencies and external financial variables |
| Macroeconomic Agent | Analysis of broader economic conditions and fundamental indicators |
| Regime Agent | Identification of changing market conditions using unsupervised learning |
| Meta Agent | Integration and aggregation of heterogeneous analytical outputs |
| Overload Agent | Assessment of uncertainty, conflicting information and elevated market risk |

### Agent Design

The analytical components follow a modular software architecture.

Each component encapsulates its own:

- Feature engineering logic.
- Model loading and prediction workflow.
- Input and output specifications.
- Analytical responsibilities.
- Training and evaluation procedures, where applicable.

The architecture separates predictive components from contextual
and rule-based analytical components rather than treating every
agent as an independent directional predictor.

Agents are coordinated through an orchestration layer instead
of directly depending on one another.

This approach supports maintainability, independent testing,
component replacement and integration into application services.

---

## 3. Financial Data Engineering

Financial machine learning introduces engineering challenges
related to heterogeneous data sources, asynchronous updates
and different observation frequencies.

The platform incorporates information from multiple financial
data categories:

- Historical foreign exchange market prices.
- Open, high, low and close price observations.
- Macroeconomic indicators.
- Economic calendar events.
- Cross-asset financial relationships.
- Historical and newly available market information.

### Data Engineering Challenges

The data pipeline addresses:

- Integration of heterogeneous financial data sources.
- Temporal alignment across different observation frequencies.
- Historical data backfilling.
- Missing and irregular observations.
- Feature availability at prediction time.
- Consistent representation of market information.
- Separation of historical training data from runtime data.
- Prevention of future-information leakage.

### External System Integration

The project also addresses integration between external financial
software and a containerized Python application environment.

A dedicated connector and bridge approach enables communication
between financial data providers and backend ingestion services,
including situations where external software cannot execute
directly inside the containerized environment.

This illustrates an engineering challenge extending beyond
conventional machine learning model development.

---

## 4. Machine Learning and Time-Series Analysis

The machine learning workflow is designed around the specific
challenges associated with financial time-series data.

Unlike conventional independent and identically distributed
datasets, financial observations exhibit temporal dependencies,
changing distributions and evolving market conditions.

### Feature Engineering

The analytical workflows incorporate feature categories such as:

- Historical price movements.
- Lagged observations.
- Rolling statistical indicators.
- Volatility measures.
- Market session information.
- Economic event surprise indicators.
- Cross-asset relationships.
- Macroeconomic indicators.
- Multi-timeframe market context.

Features are constructed with consideration for chronological
availability and temporal consistency.

### Modeling Approaches

The project explores several complementary machine learning
and analytical techniques:

| Technique | Application |
|---|---|
| LightGBM | Supervised financial classification |
| Logistic Regression | Comparative supervised modeling |
| Probability Calibration | Interpretation of classification probabilities |
| K-Means Clustering | Unsupervised market regime identification |
| Statistical Feature Engineering | Representation of financial time-series behavior |
| Rule-Based Analysis | Contextual aggregation and risk assessment |

The combination of supervised learning, unsupervised learning
and deterministic analytical logic allows different components
to address different aspects of financial market analysis.

### Temporal Validation

Model evaluation incorporates chronological and walk-forward
validation strategies.

```mermaid
flowchart LR
    A["Historical Training Data"] --> B["Future Validation Window"]
    B --> C["Advance Time Window"]
    C --> D["Updated Training Window"]
    D --> E["Next Validation Window"]
```

Key methodological considerations include:

- Chronological separation of training and evaluation data.
- Avoidance of random time-series shuffling.
- Prevention of look-ahead bias.
- Evaluation across changing market conditions.
- Handling of class imbalance.
- Probability-based model outputs.

Detailed predictive metrics, proprietary feature definitions
and model hyperparameters are intentionally omitted.

---

## 5. Market Regime Identification

Financial markets do not behave consistently over time.

Predictive relationships that are useful under one market
condition may become unreliable under another.

AtlasFX incorporates unsupervised learning to characterize
different market environments using statistical properties
of financial observations.

The regime analysis workflow considers information related to:

- Market volatility.
- Changes in volatility behavior.
- Cross-market stress.
- Multi-timeframe market conditions.

The resulting contextual information supports downstream
analysis without requiring a single predictive model to
represent every possible market environment.

---

## 6. Decision Aggregation and Risk Awareness

Financial analytical components can produce conflicting or
uncertain outputs.

The platform therefore separates directional prediction
from contextual interpretation and risk-oriented assessment.

The decision architecture considers general concepts such as:

- Agreement and disagreement between analytical components.
- Predictive confidence.
- Changing market conditions.
- Elevated volatility.
- Economic event context.
- Reliability of the available analytical information.

Rather than exposing model predictions directly as unconditional
decisions, the system introduces additional analytical layers
for contextual interpretation.

The exact aggregation logic, decision policies, weighting
mechanisms and risk thresholds remain confidential.

---

## 7. Automated Inference and Orchestration

The project extends offline machine learning experiments into
an automated analytical application.

A dedicated orchestration layer coordinates:

- Availability of newly ingested financial observations.
- Analytical component execution.
- Model inference.
- Validation of structured outputs.
- Persistence of analytical results.
- Availability of results to application services.

```mermaid
flowchart LR
    A["New Market Observation"] --> B["Scheduled Execution"]
    B --> C["Feature Preparation"]
    C --> D["Analytical Components"]
    D --> E["Output Validation"]
    E --> F["Persistent Storage"]
    F --> G["Application API"]
```

The runtime architecture uses serialized model artifacts
and separates model execution from application presentation.

This enables analytical components to be integrated into
backend workflows rather than remaining isolated inside
research notebooks.

### ML Engineering Considerations

- Model artifact loading and management.
- Consistent inference interfaces.
- Input and output validation.
- Separation of training and inference responsibilities.
- Scheduled analytical pipelines.
- Structured error handling.
- Integration of multiple analytical components.
- Independent testing of analytical logic.

---

## 8. Backend and API Engineering

The backend is organized around a layered application
architecture using Python and FastAPI.

```mermaid
flowchart TD
    A["API Layer"] --> B["Application Services"]
    B --> C["Analytical Interfaces"]
    B --> D["Repository Layer"]
    D --> E["Database Models"]
    E --> F[("PostgreSQL")]
```

### Backend Components

- REST API architecture.
- Asynchronous database operations.
- Structured request and response validation.
- Dependency injection.
- Dedicated application service layer.
- Repository-based database access.
- Environment-driven configuration.
- Health and readiness monitoring architecture.
- WebSocket-based live communication architecture.

### Design Patterns

The backend emphasizes several software engineering principles:

| Pattern | Purpose |
|---|---|
| Separation of Concerns | Isolate analytical, application and persistence logic |
| Repository Pattern | Abstract database access from application services |
| Dependency Injection | Manage service dependencies and improve testability |
| Service Layer | Centralize application-level operations |
| Data Transfer Objects | Standardize communication between application layers |
| Abstract Agent Interfaces | Support consistent analytical component integration |

This architecture enables machine learning functionality to
be integrated into a structured application backend.

---

## 9. Database Engineering

PostgreSQL provides relational persistence for financial
observations and analytical outputs.

The persistence architecture addresses:

- Historical market observations.
- Economic and macroeconomic information.
- Analytical component outputs.
- Historical analytical assessments.
- Data consistency and integrity.
- Efficient retrieval of financial time-series records.

### Technologies

- PostgreSQL
- SQLAlchemy
- AsyncPG
- Alembic

Database schema evolution is managed through version-controlled
migrations.

Asynchronous database access supports integration with the
FastAPI application environment.

The runtime persistence layer is separated from offline
machine learning training artifacts.

---

## 10. Frontend and Financial Visualization

The frontend is developed using a modern TypeScript-based
web application stack.

The presentation layer is designed to make complex analytical
information accessible through an interactive financial dashboard.

The dashboard architecture supports the presentation of:

- Financial market information.
- Analytical assessments.
- Historical trends.
- Market context.
- Specialized analytical component outputs.
- Risk-related information.

### Frontend Technologies

- Next.js
- React
- TypeScript
- Tailwind CSS
- Framer Motion

### Frontend–Backend Integration

The architecture uses an OpenAPI-based contract between
the Python backend and TypeScript frontend.

This approach helps maintain consistency between backend
response schemas and frontend data models.

Internal interface screenshots and product-specific
visualizations are not included in this public case study.

---

## 11. Containerized Infrastructure

The application incorporates Docker-based infrastructure
for coordinating multiple software components.

Containerization addresses engineering considerations
including:

- Service isolation.
- Dependency management.
- Environment consistency.
- Inter-service communication.
- Backend and database integration.
- Frontend integration.
- Separation of external connectors from application services.

```mermaid
flowchart TD
    subgraph ENV["Containerized Application Environment"]
        FE["Frontend Service"]
        BE["Backend and Analytical Services"]
        DB[("Database Service")]

        FE <--> BE
        BE <--> DB
    end

    EXT["External Financial Data Environment"] <--> BE
```

This diagram illustrates general infrastructure principles
rather than the original deployment topology.

---

## 12. Technology Stack

| Domain | Technologies and Concepts |
|---|---|
| Programming Languages | Python, TypeScript |
| Machine Learning | LightGBM, Scikit-learn |
| Supervised Learning | Classification, Gradient Boosting, Logistic Regression |
| Unsupervised Learning | K-Means Clustering |
| Data Engineering | Pandas, NumPy, Financial Time-Series Processing |
| Model Evaluation | Walk-Forward Validation, Probability Calibration |
| Backend | FastAPI, Pydantic, Asynchronous Programming |
| Database | PostgreSQL, SQLAlchemy, AsyncPG |
| Database Migrations | Alembic |
| Pipeline Orchestration | APScheduler |
| API Architecture | REST, OpenAPI, WebSockets |
| Frontend | Next.js, React, TypeScript |
| UI Development | Tailwind CSS, Framer Motion |
| Infrastructure | Docker, Docker Compose |
| Testing | Unit Testing, Integration Testing |
| Methodology | TDSP — Team Data Science Process |
| Version Control | Git, GitHub |

---

## 13. Key Engineering Challenges

### Temporal Data Leakage

Ensuring that predictive features are constructed using
information available at the corresponding prediction time.

### Heterogeneous Financial Information

Integrating information with different frequencies, formats
and update schedules into a consistent analytical workflow.

### Changing Market Conditions

Accounting for non-stationary financial behavior and
different market regimes.

### Multi-Agent Integration

Coordinating independently developed analytical components
through consistent interfaces and centralized orchestration.

### From Research to Application

Translating experimental machine learning workflows into
reusable modules integrated with backend application services.

### Cross-Environment Integration

Connecting external financial software with containerized
Python services despite differences in runtime environments.

### Software Architecture

Maintaining clear boundaries between analytical logic,
data persistence, API services and frontend presentation.

---

## 14. Project Methodology

The project follows the Team Data Science Process (TDSP),
combining machine learning experimentation with structured
software development.

The workflow encompasses:

1. Business and problem understanding.
2. Financial data acquisition.
3. Data preparation and feature engineering.
4. Analytical component development.
5. Model training and temporal validation.
6. Multi-agent system integration.
7. Application backend development.
8. Frontend integration.
9. Containerized application development.
10. Testing and technical documentation.

---

## 15. Engineering Competencies Demonstrated

### Artificial Intelligence and Machine Learning

- Applied machine learning.
- Financial time-series analysis.
- Supervised and unsupervised learning.
- Feature engineering.
- Temporal model evaluation.
- Multi-agent analytical systems.
- Model integration and inference pipelines.

### Software Engineering

- Modular and layered software architecture.
- Object-oriented programming.
- API design.
- Asynchronous programming.
- Design patterns.
- Database engineering.
- Full-stack system integration.

### ML Engineering and Infrastructure

- Model serialization.
- Automated analytical workflows.
- Containerized services.
- External system integration.
- Environment management.
- Structured testing and validation.

---

## 16. Academic and Professional Context

Developed within a collaborative engineering project at
ESPRIT School of Engineering during the 2025–2026 academic year.

The project combines applied artificial intelligence,
financial technology, data science and software engineering
within an integrated application development workflow.

---

## 17. Confidentiality and Scope

This repository is a technical portfolio case study and
does not contain the original AtlasFX implementation.

The following information is intentionally excluded:

- Proprietary source code.
- Internal model configurations and artifacts.
- Exact feature definitions and calculations.
- Proprietary decision algorithms.
- Financial strategy parameters and thresholds.
- Internal databases and datasets.
- Credentials and infrastructure configuration.
- Confidential business and product documentation.

Architecture diagrams are simplified conceptual illustrations,
not complete reproductions of the original implementation.

The case study focuses on engineering methodologies,
technical competencies and general system design principles.

This repository does not distribute a trading system or
provide financial or investment recommendations.

---

## Keywords

Artificial Intelligence · Machine Learning · FinTech ·
Financial Intelligence · Multi-Agent Systems ·
Time-Series Analysis · LightGBM · Market Regime Detection ·
ML Engineering · Data Engineering · FastAPI · PostgreSQL ·
Docker · Next.js · Python · Software Architecture · TDSP
