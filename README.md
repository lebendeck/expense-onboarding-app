# expense-onboarding-app

## Table of Contents

- [Status](#status)
- [Quick start](#quick-start)
- [Repository layout](#repository-layout)
- [Specs](#specs)
- [Docs - ROADMAP](docs/ROADMAP.md)


A full-stack onboarding and expense tracking app using Angular, ASP.NET Core, and Azure-ready CI/CD.

## Status

- Basic repository layout initialized
- Architecture blueprint imported
- Next step: add `/backend` and `/frontend` projects

## Quick start

1. Clone the repo.
2. Create the Angular app in `/frontend`.
3. Create the ASP.NET Core API in `/backend`.
4. Update workflow paths for your actual solution and project names.
5. Push to `develop` to run TEST pipeline.

## Repository layout

- `/backend` - backend API code
- `/frontend` - Angular frontend code
- `/.github` - CI/CD workflows and templates
- `README.md` - project summary and specification
- `docs/specs/` - project specifications (enhanced_onboarding_expense_app_spec_final.md)

# Enhanced System Context & Architecture Blueprint: Onboarding & Expense Tracker App

This document serves as the updated master technical specification for the onboarding and expense tracking application. It incorporates enterprise-grade architecture patterns, secure CI/CD practices, controlled production approvals, and Azure cloud deployment standards.

---

# 1. Executive Project Summary

## Purpose

A lightweight, secure, and production-ready full-stack web application for:

- User onboarding
- Authentication
- Personal expense tracking
- Dashboard analytics
- Financial reporting

## Architecture Principle

The application is designed to:

- Operate within Azure free-tier constraints where possible
- Follow enterprise-grade deployment practices
- Support controlled production releases
- Enable secure cloud-native operations
- Provide realistic DevOps workflows
- Support future SaaS scalability

## Deployment Philosophy

The platform uses a simplified enterprise deployment workflow:

```text
Develop Branch  -> TEST Environment (Automatic)
Main Branch     -> PROD Environment (Manual Approval Required)
```

This balances:
- simplicity,
- deployment safety,
- CI/CD automation,
- production control.

---

# 2. Environment Strategy

## TEST Environment

Purpose:
- Continuous integration validation
- Smoke testing
- QA/UAT testing
- Migration verification

Deployment:
```text
Automatic deployment from develop branch
```

Infrastructure:
- expense-api-test
- expense-ui-test
- expense-db-test

---

## PROD Environment

Purpose:
- Real production traffic
- Final approved releases
- Stable production hosting

Deployment:
```text
Manual approval required before deployment
```

Infrastructure:
- expense-api-prod
- expense-ui-prod
- expense-db-prod

---

# 3. Definitive Technical Stack

## Frontend

- Angular (Latest LTS)
- Standalone Components
- Reactive Forms
- Angular Route Guards
- JWT HttpInterceptors
- ng-recaptcha integration

## Backend API

- ASP.NET Core 8 Web API
- RESTful architecture
- Dependency Injection
- Middleware pipeline
- JWT authentication
- Global exception middleware

## Data Access

- Entity Framework Core
- Code-first migrations
- Repository + Service architecture
- DTO separation
- FluentValidation

## Database

### Local
- SQL Server 2022 Developer Edition

### Cloud
- Azure SQL Database
- Retry policies enabled
- Automated migrations

## Observability

- Serilog
- Splunk HEC
- Dynatrace
- Application Insights
- Correlation IDs
- Health checks

## CI/CD

- GitHub Actions
- GitHub Environments
- Automated TEST deployments
- Manual PROD approvals
- Smoke testing

## Infrastructure as Code

- Azure Bicep
- Managed Identity
- Azure Key Vault

---

# Mermaid Enterprise Architecture Diagram

This diagram illustrates the complete system architecture including frontend hosting, backend APIs, security services, observability, CI/CD automation, and Azure infrastructure.

```mermaid
flowchart TD

    A[Angular Frontend]
    B[Azure Static Web Apps TEST and PROD]
    C[ASP NET Core API]
    D[Entity Framework Core]
    E[Azure SQL Database]

    A --> B
    B --> C
    C --> D
    D --> E

    subgraph Security
        S1[JWT Authentication]
        S2[BCrypt]
        S3[Azure Key Vault]
        S4[Rate Limiting]
    end

    subgraph Observability
        O1[Serilog]
        O2[Splunk]
        O3[Dynatrace]
        O4[Application Insights]
    end

    subgraph Environments
        T1[TEST Environment]
        T2[PROD Environment]
    end

    subgraph CICD
        C1[GitHub Actions]
        C2[GitHub Environments]
        C3[Manual Approval Gate]
        C4[Smoke Tests]
    end

    C --> S1
    C --> O1

    C1 --> T1
    C2 --> T2
    C3 --> T2
```

---

# Mermaid Application Sequence Diagram

This sequence diagram demonstrates the authentication and expense creation lifecycle.

```mermaid
sequenceDiagram
    autonumber

    actor User
    participant UI as AngularUI
    participant API as ASPNETAPI
    participant AUTH as AuthService
    participant JWT as JWTService
    participant DB as AzureSQL

    User->>UI: Login
    UI->>API: POST Login

    API->>AUTH: Validate Credentials
    AUTH->>DB: Query User
    DB-->>AUTH: User Record

    AUTH->>JWT: Generate Token
    JWT-->>AUTH: JWT Token

    API-->>UI: Return Access Token

    User->>UI: Create Expense
    UI->>API: POST Expense

    API->>JWT: Validate Token
    JWT-->>API: Token Valid

    API->>DB: Save Expense
    DB-->>API: Expense Stored

    API-->>UI: Expense Created
```

---

# Mermaid Deployment Sequence Diagram

This diagram illustrates the enterprise deployment workflow using GitHub Actions and manual production approvals.

```mermaid
sequenceDiagram
    autonumber

    actor Developer
    participant GitHub as GitHubRepo
    participant Actions as GitHubActions
    participant TEST as TestEnvironment
    participant PROD as ProductionEnvironment
    participant Reviewer as ProductionApprover

    Developer->>GitHub: Push to develop

    GitHub->>Actions: Trigger TEST Pipeline

    Actions->>Actions: Build Application
    Actions->>Actions: Execute Tests
    Actions->>TEST: Deploy TEST Environment
    Actions->>TEST: Run Smoke Tests

    TEST-->>Developer: QA Validation

    Developer->>GitHub: Merge to main

    GitHub->>Actions: Trigger PROD Pipeline

    Actions-->>Reviewer: Waiting For Approval

    Reviewer->>Actions: Approve Deployment

    Actions->>PROD: Deploy Production
    Actions->>PROD: Run Smoke Tests

    PROD-->>Developer: Production Live
```

---

# Mermaid CI CD Flow Diagram

This diagram represents the automated CI/CD workflow for TEST deployments and controlled manual approvals for production releases.

```mermaid
flowchart TD

    A[Developer Commit]
        --> B[Feature Branch]
        --> C[Pull Request]
        --> D[Develop Branch]

    D --> E[GitHub Actions TEST Pipeline]

    subgraph TEST_PIPELINE
        E --> F[Restore Dependencies]
        F --> G[Build Backend]
        G --> H[Build Frontend]
        H --> I[Run Unit Tests]
        I --> J[Run Integration Tests]
        J --> K[Deploy TEST Environment]
        K --> L[Run Smoke Tests]
        L --> M[QA and UAT Validation]
    end

    M --> N[Merge to Main]

    N --> O[GitHub Production Environment]

    O --> P[Manual Approval Required]

    P --> Q[Deploy PROD Environment]

    Q --> R[Run Production Smoke Tests]

    R --> S[Production Live]
```

---

# Mermaid Database Migration Diagram

This diagram explains how Entity Framework Core migrations are validated in TEST before being promoted safely into production.

```mermaid
flowchart LR

    A[Developer Updates Entity Models]
        --> B[Create EF Migration]

    B --> C[Commit Migration Files]

    C --> D[Deploy TEST Environment]

    D --> E[Execute TEST Database Migration]

    E --> F[Run Smoke Tests]

    F --> G[QA Validation]

    G --> H[Manual Production Approval]

    H --> I[Execute PROD Migration]

    I --> J[Production Schema Updated]
```

---

# 4. Enterprise Architecture Enhancements

Mandatory enterprise features include:

- Global exception middleware
- DTO separation architecture
- JWT refresh token lifecycle
- Rate limiting
- Automated testing
- Azure Key Vault integration
- Pagination and filtering
- Infrastructure as Code
- Structured logging
- Correlation IDs
- Smoke testing
- Manual production approvals
- Controlled CI/CD pipelines

---

# 5. Deployment Rules

## TEST Deployment

Automatically deploy when:

```text
Code is merged into develop branch
```

## PROD Deployment

Deploy only when:

```text
Code is merged into main branch
AND
Manual approval is granted
```

## Production Approval

GitHub Environments must require:

```text
Required reviewers enabled
```

---

# 6. Smoke Testing Requirements

Smoke tests must execute:

- After TEST deployment
- After PROD deployment

## Required Smoke Tests

- API health endpoint
- Authentication validation
- Database connectivity
- Expense creation validation
- Dashboard summary validation

---

# 7. Updated Database Schema

## User Table

```text
Id
FirstName
LastName
Email
Username
PasswordHash
CreatedAt
UpdatedAt
LastLoginAt
IsActive
```

## Expense Table

```text
Id
UserId
Date
Amount
Note
Category
CreatedAt
UpdatedAt
IsDeleted
DeletedAt
```

## RefreshToken Table

```text
Id
UserId
Token
ExpiresAt
CreatedAt
RevokedAt
```

---

# 8. Updated Backend Folder Structure

```text
/backend
  /Controllers
  /Services
  /Repositories
  /Entities
  /DTOs
  /Validators
  /Middleware
  /Mappings
  /Authentication
  /Logging
  /Migrations
  /Tests
```

---

# 9. Updated Frontend Folder Structure

```text
/frontend/src/app
  /core
  /shared
  /features
    /auth
    /expenses
    /dashboard
```

---

# 10. Final Architecture Goals

The platform must support:

- Enterprise-grade security
- Safe deployment approvals
- Automated TEST deployments
- Controlled PROD releases
- Smoke-tested production deployments
- CI/CD automation
- Secure Azure infrastructure
- Observability and telemetry
- Azure free-tier experimentation
- Future enterprise scalability
