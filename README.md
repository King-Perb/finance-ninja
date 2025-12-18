# Finance Ninja - Personal Finance & Investment Management Platform

A comprehensive web-based personal finance platform built with Java, Spring Boot, Oracle Database, and React. Features transaction tracking, budget management, investment portfolio tracking, and comprehensive financial analytics.

## Features

- **User Authentication & Security**: Secure user accounts with JWT-based authentication and role-based access control
- **Account Management**: Support for multiple bank accounts (checking, savings, credit cards, investment accounts)
- **Transaction Tracking**: Record and manage income and expense transactions with categories and tags
- **Budget Management**: Create monthly budgets with alerts for approaching or exceeding limits
- **Investment Portfolio**: Track stocks, ETFs, and crypto investments with performance analytics
- **Financial Analytics**: Comprehensive dashboards with spending breakdowns, cash flow trends, and portfolio allocation
- **Workflow Automation**: Camunda-based approval workflows for budget approvals and expense reimbursements

## Project Structure

```
finance-ninja/
├── .specify/              # Spec-Driven Development artifacts
│   ├── memory/            # Project constitution and memory
│   ├── specs/             # Feature specifications
│   └── templates/         # Spec templates
├── src/                    # Source code (to be created)
│   ├── main/
│   │   ├── java/           # Java source files
│   │   └── resources/      # Configuration files
│   └── test/               # Test files
├── .cursor/                # Cursor AI rules
│   └── rules/              # Development rules and standards
└── README.md               # This file
```

## Technology Stack

### Backend
- **Language**: Java (LTS version)
- **Framework**: Spring Boot
- **ORM**: Spring Data JPA / Hibernate
- **Database**: Oracle Database
- **Security**: Spring Security with JWT
- **Build Tool**: Maven
- **Workflow Engine**: Camunda (BPMN)

### Frontend
- **Framework**: React
- **Language**: TypeScript
- **Architecture**: Component-based
- **Design**: Responsive (mobile and desktop)

## Development

### Prerequisites
- Java Development Kit (JDK) - LTS version
- Maven 3.6+
- Oracle Database (or Docker container)
- Node.js and npm (for frontend development)

### Setup

1. **Clone the repository** (when GitHub remote is configured):
   ```bash
   git clone <repository-url>
   cd finance-ninja
   ```

2. **Configure Database**:
   - Set up Oracle Database instance
   - Update `src/main/resources/application.properties` with database connection details

3. **Configure Environment Variables**:
   - Create `.env` file with required configuration
   - Set JWT secret keys and other security settings

4. **Build the project**:
   ```bash
   mvn clean install
   ```

5. **Run the application**:
   ```bash
   mvn spring-boot:run
   ```

## Project Rules

See `.cursor/rules/` for AI-assisted development rules including:
- **Commit Standards**: Conventional Commits format
- **Git Workflow**: Feature branch strategy and PR workflow
- **Test Maintenance**: TDD requirements and test coverage standards
- **Constitution**: Project principles and development guidelines (`.specify/memory/constitution.md`)

## Spec-Driven Development

This project uses Spec-Driven Development (SDD) methodology:

1. **Constitution** (`.specify/memory/constitution.md`): Project principles and standards
2. **Specifications** (`.specify/specs/`): Feature specifications with user stories
3. **Implementation Plans**: Technical plans for each feature
4. **Tasks**: Breakdown of implementation tasks

### Available Commands

- `/speckit.constitution`: Create or update project constitution
- `/speckit.specify`: Create feature specifications
- `/speckit.plan`: Create technical implementation plans
- `/speckit.tasks`: Generate task breakdowns
- `/speckit.implement`: Execute implementation tasks

## Security

- All financial data is encrypted at rest and in transit
- JWT-based stateless authentication
- Role-based access control (USER, ADMIN, FINANCE_OFFICER)
- Comprehensive audit logging for all financial transactions
- Input validation and sanitization on all endpoints

## Testing

- **Unit Tests**: All business logic, especially financial calculations
- **Integration Tests**: API endpoints and database operations
- **Test Coverage**: Minimum 80% overall, 90% for financial modules
- **TDD**: Test-Driven Development mandatory for business logic

## License

[To be determined]

## Status

🚧 **In Development** - Currently in specification phase. See `.specify/specs/001-personal-finance-platform/` for the initial feature specification.

