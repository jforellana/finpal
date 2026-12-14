# Personal Financial Management Application

## 1. Project statement

The purpose of this project is to design and develop a comprehensive personal financial management application that enables individuals and households to understand, manage, and plan their finances through a centralized platform.

The application should go beyond traditional expense tracking by combining budgeting, financial account management, transaction management, financial goals, debt management, reporting, cash flow forecasting, and scenario analysis. Users should be able to understand their historical financial activity, evaluate their current financial position, and make informed decisions about their future.

The application should be built incrementally using a secure, modular, maintainable architecture. Financial accuracy, data ownership, privacy, usability, and extensibility are fundamental requirements. The long-term vision is a system that can evolve without requiring a complete redesign of its foundation.

## 2. Product objectives

- Provide a centralized view of income, expenses, assets, liabilities, and net worth.
- Allow users to create budgets, allocate funds, and monitor spending against plans.
- Support individual and shared household financial management.
- Reduce manual work through imports, categorization rules, and eventual bank integrations.
- Enable users to establish financial goals and evaluate progress.
- Support debt repayment planning and loan analysis.
- Forecast future cash flow and compare hypothetical financial decisions.
- Provide transparent, reproducible financial calculations and actionable reports.
- Preserve user control over financial data, including export and deletion.

## 3. Scope and decisions

This document defines the proposed direction, not a finalized specification. The initial working assumption is a responsive web application for personal and household use. Commercial distribution, native mobile applications, offline operation, supported currencies, hosting budget, budgeting methodology, and bank connectivity requirements remain to be decided.

The initial release should prioritize a reliable financial foundation over feature breadth. Advanced features are roadmap items, not authorization to implement them immediately.

## 4. Functional domains

| Domain | Intended capabilities |
| --- | --- |
| Identity and households | Registration, login, recovery, invitations, membership, roles, shared and private financial data |
| Accounts | Checking, savings, cash, credit cards, loans, investments, health accounts, other assets and liabilities; opening balances and reconciliation |
| Transactions | Income, expenses, transfers, refunds, splits, categories, tags, merchants, notes, pending/cleared states, search, filters and bulk editing |
| Budgets | Periods, category allocations, actual spending, remaining amounts, rollover policies and templates |
| Goals | Target amounts and dates, contributions, priorities and projected completion |
| Debt | Amortization, principal and interest, extra payments, payoff strategies and refinancing comparisons |
| Recurring activity | Bills, subscriptions, income schedules and expected transactions |
| Reporting | Income and expenses, cash flow, net worth, budget variance, merchant analysis, savings rate and historical comparisons |
| Forecasting | Projected balances, expected income and expenses, assumptions and uncertainty |
| Scenarios | Independent hypothetical events such as home purchases, vehicle purchases, childbirth, job changes and debt repayment |
| Imports and integrations | CSV mapping, validation, duplicate detection, review, reconciliation and eventual bank synchronization |
| Automation and AI | Categorization suggestions, anomaly detection, receipt extraction, natural-language queries and financial summaries |
| Settings and administration | Preferences, currency, timezone, data export, account deletion, audit history and integration management |

## 5. User experience

### Primary views

| View | Purpose |
| --- | --- |
| Authentication and onboarding | Establish identity, household, preferences and initial accounts |
| Dashboard | Summarize balances, income, expenses, budget performance and financial alerts |
| Accounts | Manage accounts, view balances, transaction history and reconciliation |
| Transactions | Search, filter, create, edit, categorize and review transactions |
| Budgets | Allocate funds and compare planned versus actual spending |
| Goals | Monitor savings targets and contribution progress |
| Debt | View outstanding balances and compare repayment strategies |
| Calendar | View expected income, bills and recurring obligations |
| Reports | Explore historical financial activity and trends |
| Forecasts and scenarios | Model future financial positions without changing actual records |
| Imports | Upload files, map columns, preview records and resolve duplicates |
| Settings | Manage identity, household access, preferences, integrations and data |

### Design principles

- Responsive desktop and mobile layouts, with desktop optimized for analysis and mobile optimized for quick interactions.
- Consistent reusable components, typography, spacing, forms, tables and charts.
- Accessible keyboard navigation, readable contrast, meaningful labels and screen-reader support.
- Explicit loading, empty, error, success and permission-denied states.
- Financial metrics must show their period, currency and relevant calculation assumptions.
- Charts should support drill-down to underlying records where appropriate.
- Destructive actions require appropriate confirmation; sensitive data must not be exposed through UI state or error messages.

## 6. Proposed technical architecture

Use a modular monolith initially. Keep domain boundaries explicit so components can evolve independently without premature microservices complexity.

```mermaid
flowchart TD
    UI[Responsive web frontend] --> API[Server API and authorization]
    API --> DOMAIN[Financial domain services]
    DOMAIN --> DATA[Data access layer]
    DATA --> DB[(PostgreSQL)]
    API --> AUTH[Managed identity provider]
    DOMAIN --> STORAGE[Private object storage]
    DOMAIN --> JOBS[Background jobs]
    JOBS --> EXT[External integrations]
```

### Candidate technology stack

| Layer | Proposed technology |
| --- | --- |
| Frontend and server | Next.js, React, TypeScript |
| Styling and components | Tailwind CSS, shadcn/ui |
| Charts | Recharts |
| Persistence | PostgreSQL via Supabase |
| Authentication | Supabase Auth |
| Database access | Supabase client and SQL migrations; evaluate Drizzle or Prisma if justified |
| File storage | Supabase Storage with private access policies |
| Hosting | Vercel and Supabase |
| Validation | Zod or equivalent runtime schema validation |
| Testing | Vitest and Playwright |
| Version control and CI | GitHub and GitHub Actions |

These are candidate technologies, not approved dependencies. Confirm choices through architecture decision records before implementation. Prefer the simplest approach that satisfies the requirements. Do not add an ORM, queue, cache, or separate backend service without a demonstrated need.

### Application layers

- Presentation: views, components, forms and client-side interaction state.
- Application/API: request validation, authentication, authorization, orchestration and error handling.
- Domain: financial rules, calculations and invariants, independent of UI components.
- Persistence: database queries, transactions, migrations and access policies.
- Integrations: provider-specific adapters, import parsers and background processing.

Use server-side financial calculations as the authoritative source. Define typed request and response contracts, consistent errors, pagination, filtering and idempotency for operations that may be retried.

## 7. Persistence and financial data model

### Candidate entities

- `users`, `households`, `household_members`, `user_preferences`
- `institutions`, `accounts`, `transactions`, `ledger_entries`, `transaction_splits`
- `categories`, `tags`, `transaction_tags`
- `budgets`, `budget_allocations`
- `goals`, `goal_contributions`, `loans`, `recurring_rules`
- `balance_snapshots`, `scenarios`, `scenario_events`
- `import_batches`, `bank_connections`, `attachments`, `notifications`, `audit_logs`

These entities are conceptual. Create only the tables required by the current phase. Define cardinality, ownership, constraints, lifecycle and indexes in an ERD before implementing each domain.

### Financial integrity requirements

- Use exact monetary representations: integer minor units or fixed-precision decimals with an explicit rounding policy. Never use binary floating-point arithmetic for authoritative monetary calculations.
- Store currency codes explicitly. Do not aggregate different currencies without a defined conversion policy.
- Prefer a balanced double-entry ledger as the financial foundation. Validate the design before committing to it.
- Every posted journal transaction must balance. A transfer must update both accounts atomically and must not count as income or spending.
- Credit card payments must not double-count purchases as expenses.
- Define how refunds, opening balances, loan principal, interest, fees, investment valuations and split transactions affect reports.
- Derive authoritative balances from posted ledger entries. Any cached balances must be reproducible and reconciled.
- Separate pending, posted, planned, forecasted and simulated activity. Forecasts and scenarios must never modify actual financial records.
- Preserve an audit trail for changes to posted financial records; use controlled reversals or corrections.
- Use database constraints, foreign keys and atomic transactions to enforce invariants.
- Store effective financial dates separately from UTC creation and update timestamps.
- Design imports to be idempotent. Use stable provider identifiers where available and review ambiguous duplicate matches rather than silently discarding legitimate transactions.
- Version database migrations and test backup restoration.

### Example financial acceptance cases

| Event | Expected behavior |
| --- | --- |
| Transfer $500 from checking to savings | Checking decreases $500, savings increases $500, net worth and expenses unchanged |
| Purchase $100 using a credit card | Expense increases $100 and credit card liability increases $100 |
| Pay that credit card $100 from checking | Checking and liability decrease $100; no additional expense |
| Split a $100 purchase into $60 and $40 | Category allocations total exactly $100; transaction is counted once |
| Reimport an already imported statement | No duplicate posted transactions; ambiguous matches are reviewable |
| Create a hypothetical home purchase | Only scenario projections change; actual balances remain unchanged |

## 8. Authentication, authorization and security

Use a managed authentication provider rather than implementing credential storage or token issuance from scratch.

Support email verification, login, logout, password recovery and secure session handling in the initial release. Evaluate MFA, passkeys and social login based on requirements.

Model household membership independently of identity. Proposed roles are owner, member and viewer. Shared versus private account visibility and permission inheritance must be explicitly defined before implementation.

Security requirements:

- Deny access by default; enforce permissions on every server operation and through database row-level security where applicable.
- Test cross-household isolation, including direct API calls, exports, reports, attachments and background jobs.
- Never expose privileged service credentials or bank tokens to the browser.
- Use TLS, encryption at rest, secure session settings, input validation and appropriate CSRF/XSS protections.
- Store secrets outside source control; provide a sanitized `.env.example`.
- Use private object storage and authorized, time-limited file access.
- Avoid financial records, credentials and personal identifiers in logs, analytics and test fixtures.
- Define backup, restoration, retention, export and deletion procedures.
- Evaluate privacy, legal and operational requirements before any commercial release or external financial integration.

## 9. AI and automation principles

AI is an optional assistance layer, not the financial system of record. Deterministic domain functions must calculate balances, budgets, interest, projections and other financial metrics.

AI should access only authorized, necessary data through controlled interfaces. Treat imported descriptions, receipts and external content as untrusted input. Do not send sensitive financial data to external AI services without an approved privacy and consent design. Require confirmation before AI-generated proposals change financial records.

## 10. Development roadmap

### Phase 0 — Discovery and technical foundation

- [ ] Confirm target users, platforms, scope, budget and primary use cases.
- [ ] Define budgeting methodology, account types, financial semantics and household permissions.
- [ ] Create product requirements, user stories and acceptance criteria.
- [ ] Evaluate and approve the technology stack through ADRs.
- [ ] Design initial wireframes, navigation, ERD and ledger model.
- [ ] Establish repository structure, development environment and coding standards.
- [ ] Configure migrations, linting, type checking, testing and CI.
- [ ] Create threat model and initial data access policies.

**Exit criteria:** Core requirements and architecture approved; reproducible local environment; CI passes; financial model and authorization design reviewed.

### Phase 1 — Minimum viable product

- [ ] Authentication, onboarding and household foundation.
- [ ] Account creation, editing, archiving and opening balances.
- [ ] Transaction management, transfers, refunds and splits.
- [ ] Categories, tags, search and filtering.
- [ ] Monthly budgets and planned-versus-actual calculations.
- [ ] Dashboard and basic income, expense and balance reports.
- [ ] CSV import with mapping, preview, validation and duplicate handling.
- [ ] Reconciliation, data export and essential settings.
- [ ] Financial integrity, authorization and end-to-end tests.
- [ ] Secure deployment, monitoring and tested backups.

**Exit criteria:** A user can securely manage accounts, record and import transactions, reconcile balances, create a monthly budget, review spending and export their data. Core financial acceptance cases and isolation tests pass.

### Phase 2 — Financial planning and analytics

- [ ] Savings goals and contribution tracking.
- [ ] Recurring income, expenses, subscriptions and calendar.
- [ ] Debt management and amortization calculators.
- [ ] Net worth history and advanced reports.
- [ ] Cash flow forecasting with explicit assumptions.
- [ ] Independent scenarios and side-by-side comparisons.
- [ ] Budget templates and additional approved budgeting methodologies.

**Exit criteria:** Users can plan future cash flow, monitor goals, compare debt strategies and evaluate scenarios without changing actual records.

### Phase 3 — Integrations and automation

- [ ] Evaluate bank aggregation providers, coverage, costs and privacy implications.
- [ ] Implement approved bank connectivity and synchronization.
- [ ] Handle pending-to-posted transitions, retries, disconnects and reconciliation.
- [ ] Add automatic categorization rules and merchant normalization.
- [ ] Add notifications and recurring activity reminders.
- [ ] Support private receipt attachments and additional import formats.
- [ ] Expand household collaboration and permissions.

**Exit criteria:** Approved integrations are secure, observable, recoverable and idempotent; users can review and correct automated results.

### Phase 4 — Advanced intelligence and expansion

- [ ] Natural-language financial queries and summaries.
- [ ] AI-assisted categorization and receipt extraction.
- [ ] Unusual spending and subscription detection.
- [ ] Advanced financial simulations and personalized insights.
- [ ] Evaluate native mobile applications and offline capabilities.
- [ ] Evaluate commercial readiness if the product direction warrants it.

**Exit criteria:** Advanced features preserve financial accuracy, user consent, privacy and access controls; their value is validated before expansion.

## 11. Quality and operational requirements

- Unit tests for domain calculations, rounding, date boundaries and financial invariants.
- Integration tests for database transactions, constraints, migrations and APIs.
- Authorization tests for each role and cross-household access attempt.
- End-to-end tests for onboarding, account creation, transactions, budgets, imports and export.
- Import tests for malformed records, duplicates, legitimate identical purchases and partial failures.
- Accessibility, responsive layout and performance testing with synthetic transaction histories.
- Separate development, staging and production environments and credentials.
- CI checks for linting, formatting, type safety, tests and production builds.
- Monitor errors, job failures and availability without exposing sensitive data.
- Define measurable performance, availability, recovery and retention targets during discovery rather than inventing them.

## 12. Suggested repository structure

Adapt this structure to the approved framework and actual needs. Avoid creating empty modules merely to match the diagram.

```text
/
  PROJECT.md
  README.md
  AGENTS.md
  docs/
    requirements/
    architecture/
    adr/
    data-model/
    api/
    ui-ux/
  src/
    app/
    components/
    domains/
    server/
    lib/
  supabase/
    migrations/
    seed.sql
  tests/
  .github/workflows/
  .env.example
```

## 13. Development workflow for Codex and contributors

1. Read `PROJECT.md`, `AGENTS.md` (when present), relevant documentation and existing code before changing the repository.
2. Identify the current approved phase and requested task. Do not implement later phases without explicit authorization.
3. Inspect existing architecture and dependencies before proposing changes.
4. Identify missing requirements and ask focused questions when they materially affect financial behavior, security or architecture.
5. Present a scoped implementation plan, dependencies, acceptance criteria and significant trade-offs before substantial changes.
6. Implement small, cohesive vertical slices with corresponding tests and documentation.
7. Preserve existing behavior unless a change is explicitly requested. Avoid unrelated refactors and unnecessary dependencies.
8. Never silently change financial semantics, permissions, schemas or public contracts. Record significant decisions in ADRs and obtain approval for destructive migrations or sensitive operations.
9. Run relevant tests, linting, type checks and builds. Report actual results and disclose anything that could not be verified.
10. Summarize changes, files affected, assumptions, blockers and remaining work. Update roadmap checkboxes only when acceptance criteria have been met.

### Definition of done

A feature is complete when its approved acceptance criteria are met, financial and authorization invariants hold, relevant tests pass, errors and UI states are handled, migrations and documentation are updated where necessary, and remaining limitations are disclosed. A generated implementation is not considered verified merely because code exists.

## 14. Open decisions

Resolve these during Phase 0. Do not treat the proposed answers elsewhere in this document as final approvals.

- Is the application personal, household-only, or eventually commercial?
- Which budgeting methodology and rollover rules should the MVP implement?
- Should household members have private accounts, and who may see aggregated private balances?
- Which financial accounts, currencies and transaction types are required initially?
- Is the proposed technology stack acceptable? What are the hosting and integration budgets?
- Should the initial experience be online-only, or is offline support essential?
- What existing spreadsheets or bank statement formats must be supported?
- Which ledger, reconciliation and financial reporting conventions should be adopted?
- What authentication methods and security requirements are mandatory at launch?
- What data retention, deletion, export and recovery policies are required?

## 15. Immediate next step

Begin Phase 0. Review this document with the project owner, resolve the highest-impact open decisions, and produce a prioritized MVP backlog, initial financial data model, architecture decisions and acceptance criteria. Do not begin production feature implementation until the foundational decisions are approved.
