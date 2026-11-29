# SpendWise — Personal Finance Manager

## Overview

SpendWise is a personal finance management application that helps users record income and expenses, organize transactions, set budgets, and understand their spending over time.

The project is designed as a practical backend-engineering learning project built with **FastAPI** and **PostgreSQL**. The frontend can be developed separately, with AI assistance for HTML, CSS, and JavaScript. The primary learning focus is the API, database design, authentication, testing, and deployment.

## Goals

- Build a well-structured REST API with FastAPI.
- Model relational data and persist it in PostgreSQL.
- Implement secure user authentication and authorization.
- Support complete transaction CRUD operations.
- Add filtering, sorting, and pagination.
- Provide category-based budgets and spending summaries.
- Test the API and deploy it using Docker.

## Core Features

### 1. User accounts and authentication

- Register a user with an email and password.
- Hash passwords before storing them.
- Log in and issue access tokens.
- Protect private endpoints.
- Ensure users can access only their own records.

### 2. Transactions

Users can create and manage income and expense transactions.

Each transaction should include:
- Amount
- Type: `income` or `expense`
- Description
- Category
- Transaction date
- Creation and update timestamps

Users should be able to:
- Create a transaction.
- List their transactions.
- Retrieve a transaction by ID.
- Update a transaction.
- Delete a transaction.
- Filter by date range, type, category, and amount.
- Sort and paginate results.

### 3. Categories

- Provide common default categories, such as food, transport, rent, salary, and entertainment.
- Allow users to create custom categories.
- Distinguish income categories from expense categories.
- Prevent users from using another user's private categories.

### 4. Budgets

- Let users set a spending limit for a category and month.
- Show the amount spent against the budget.
- Calculate the remaining budget.
- Warn when spending reaches or exceeds the limit.

### 5. Analytics

Provide API endpoints for summaries such as:
- Total income and expenses for a selected period.
- Net balance for a selected period.
- Spending grouped by category.
- Month-by-month spending trends.
- Budget usage.

Analytics should be calculated from stored transactions rather than maintained as manually edited totals.

## Initial Data Model

The initial database can use these entities:

| Entity | Purpose |
|---|---|
| `User` | Account details and password hash |
| `Transaction` | A user's income or expense record |
| `Category` | A default or user-created transaction category |
| `Budget` | A category spending limit for a given month |
| `RecurringTransaction` | A planned repeating income or expense |

Use foreign keys and database constraints to preserve data integrity. Store monetary values using an appropriate fixed-precision numeric type rather than floating-point values.

## Initial API Outline

### Authentication and users

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Authenticate and obtain a token |
| `GET` | `/users/me` | Get the current user's profile |

### Transactions

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/transactions` | Create a transaction |
| `GET` | `/transactions` | List and filter transactions |
| `GET` | `/transactions/{transaction_id}` | Get one transaction |
| `PATCH` | `/transactions/{transaction_id}` | Partially update a transaction |
| `DELETE` | `/transactions/{transaction_id}` | Delete a transaction |

### Categories

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/categories` | Create a category |
| `GET` | `/categories` | List available categories |
| `PATCH` | `/categories/{category_id}` | Update a category |
| `DELETE` | `/categories/{category_id}` | Delete a category when safe to do so |

### Budgets and analytics

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/budgets` | Create a monthly category budget |
| `GET` | `/budgets` | List budgets |
| `GET` | `/analytics/summary` | Get totals for a period |
| `GET` | `/analytics/categories` | Get spending grouped by category |
| `GET` | `/analytics/monthly` | Get monthly trends |

The API may evolve as the project is implemented. Keep endpoint behavior and response schemas documented.

## Suggested Technology Stack

- **Backend:** Python, FastAPI
- **Validation and settings:** Pydantic, Pydantic Settings
- **ORM:** SQLAlchemy (or SQLModel)
- **Database:** PostgreSQL
- **Migrations:** Alembic
- **Authentication:** Password hashing and OAuth2/JWT-based authentication
- **Testing:** pytest and FastAPI TestClient or HTTPX
- **Containerization:** Docker and Docker Compose
- **Version control and CI:** Git and GitHub Actions
- **Frontend:** Separate web client; implementation can be AI-assisted

Choose either SQLAlchemy or SQLModel for the initial implementation and use it consistently. If following a course that teaches SQLAlchemy, using SQLAlchemy directly is a good choice.

## Learning and Implementation Plan

Build the application incrementally. Do not implement every feature at once.

### Phase 1 — API foundations and transaction CRUD

- Create the FastAPI application.
- Add routers and request/response schemas.
- Implement transaction CRUD.
- Add path and query parameter validation.
- Handle common errors and status codes.
- Start with a simple database setup, then connect PostgreSQL.

**Milestone:** A working transaction API with validated requests and persistent data.

### Phase 2 — Relational database design

- Add users and categories.
- Define relationships and foreign keys.
- Add budgets.
- Use database sessions and transactions correctly.
- Introduce Alembic migrations.
- Add pagination, filtering, and sorting.

**Milestone:** A relational PostgreSQL schema that can evolve through migrations.

### Phase 3 — Authentication and authorization

- Implement registration and login.
- Hash passwords securely.
- Issue and validate access tokens.
- Protect private endpoints.
- Enforce ownership checks for every user-owned resource.
- Return appropriate errors for unauthenticated and unauthorized requests.

**Milestone:** Multiple users can use the application without accessing each other's data.

### Phase 4 — Budgets and analytics

- Implement budget creation and updates.
- Calculate spending against budgets.
- Add summary and trend endpoints.
- Validate date ranges and query parameters.

**Milestone:** The API can answer useful questions about a user's finances.

### Phase 5 — Testing and reliability

- Add unit tests for business logic.
- Add integration tests for API endpoints.
- Test authentication and authorization failures.
- Use an isolated test database.
- Test invalid input, missing records, and database constraint failures.
- Add structured logging and a health-check endpoint.

**Milestone:** Core behavior is covered by repeatable automated tests.

### Phase 6 — Production basics

- Configure settings through environment variables.
- Add Dockerfiles and Docker Compose.
- Run the API and PostgreSQL as separate services.
- Configure production database migrations.
- Add a CI workflow.
- Deploy the application and verify its health.

**Milestone:** A deployed application with documented setup and deployment steps.

## Engineering Requirements

- Validate all incoming data with explicit schemas.
- Keep database models separate from public request and response schemas where appropriate.
- Never store plaintext passwords.
- Never expose password hashes or secrets in API responses.
- Enforce resource ownership on the server; do not rely on frontend restrictions.
- Use database constraints and transactions to protect data integrity.
- Use decimal/fixed-precision values for money.
- Store timestamps consistently, preferably in UTC.
- Return meaningful HTTP status codes and consistent error responses.
- Keep secrets out of source control.
- Write tests for both successful requests and failure cases.

## Out of Scope for the First Version

Avoid adding these until the core application works:

- Bank account integrations and payment processing.
- Real-money transfers.
- Investment tracking.
- Tax calculations.
- Multi-currency exchange-rate services.
- AI-generated financial advice.
- Complex recurring-payment scheduling.
- Real-time WebSocket updates.

These can be considered later as independent extensions.

## Definition of Done

The first complete version is ready when:

- A user can register and log in.
- A user can create, view, update, and delete their own transactions.
- Categories and budgets work correctly.
- Transactions can be filtered and paginated.
- Analytics return accurate totals.
- Users cannot access another user's data.
- Database migrations can create and update the schema.
- Automated tests cover the critical API behavior.
- The application runs through Docker Compose.
- The application is deployed with configuration and secrets managed safely.
- The README explains local setup, environment variables, migrations, tests, and deployment.

## Working Method

Use the course to learn each concept, then implement that concept independently in SpendWise. Treat the course as a source of explanations, not as a codebase to reproduce.

AI may be used to scaffold or implement frontend HTML, CSS, and JavaScript. Keep ownership of backend design and implementation: understand the models, schemas, dependencies, queries, authorization rules, error handling, and tests. Review AI-generated code before integrating it.

**The main objective is not to finish a feature checklist. It is to become capable of designing, implementing, testing, debugging, and explaining a real backend application.**
