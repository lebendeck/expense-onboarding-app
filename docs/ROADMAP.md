# Project Roadmap

This ROADMAP maps high-level milestones to concrete work items (GitHub Issues) to start development quickly.

## Summary
- Goal: Build the Enhanced Onboarding & Expense Tracker app (Angular frontend + ASP.NET Core backend) per specs in docs/specs/enhanced_onboarding_expense_app_spec_final.md

## Issues / Work Items
1. Creating repository scaffold — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/1
2. Initializing frontend app — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/2
3. Initializing backend API — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/3
4. Configuring CI/CD workflows — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/4
5. Setting up database and EF Core — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/5
6. Implementing JWT authentication — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/6
7. Implementing expenses API — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/8
8. Implementing frontend auth flow — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/10
9. Building frontend expenses features — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/7
10. Integrating logging & telemetry — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/12
11. Creating smoke tests — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/11
12. Creating infrastructure IaC — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/9
13. Adding docs/specs index — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues/13

## Suggested short sprints (2-week cadence)
- Sprint 1: repo-scaffold, init-frontend, init-backend, docs-index
- Sprint 2: setup-database, implement-auth, expenses-api
- Sprint 3: frontend-auth-flow, frontend-expenses-features, smoke-tests
- Sprint 4: configure-ci, observability-logging, infrastructure-iac

## Acceptance and Testing
- Each issue contains an "Acceptance" section. Mark done when automated or manual acceptance steps pass.
- Use the TEST environment for integration verification before PROD approvals.

## Where to track
- Canonical: GitLab Issues (migrate or recreate as needed) — https://gitlab.com/lebendeck-group/expense-onboarding-app/-/issues
- Lightweight planning: docs/ROADMAP.md (this file)
- Optional: GitLab Issue Board for sprint planning (recommended)

---

Created by Copilot CLI integration.