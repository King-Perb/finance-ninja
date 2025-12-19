<!--
Sync Impact Report:
- Version change: N/A → 1.0.2 (selected React, clarified JPA/Hibernate)
- Added sections: Core Principles (6 principles), Security Requirements, Development Workflow, Governance
- Modified sections: Technology Stack Standards (selected React, clarified Spring Data JPA/Hibernate relationship)
- Templates requiring updates: ⚠ pending (templates not yet initialized)
- Follow-up TODOs: Initialize spec-kit templates, verify alignment with plan/spec/tasks templates
-->

# Finance Ninja Constitution

## Core Principles

### I. Security First (NON-NEGOTIABLE)
All financial data handling MUST implement defense-in-depth security. Authentication and authorization are mandatory for all endpoints. Sensitive financial data MUST be encrypted at rest and in transit. All user inputs MUST be validated and sanitized. Spring Security with JWT tokens is required for authentication. Role-based access control (RBAC) MUST be implemented for different user roles. Audit logging is mandatory for all financial transactions and sensitive operations. Security vulnerabilities take precedence over feature development.

**Rationale**: Finance applications handle sensitive personal and financial data. A single security breach can result in catastrophic financial loss and legal liability. Security cannot be an afterthought.

### II. Data Integrity & Precision (NON-NEGOTIABLE)
All monetary calculations MUST use `BigDecimal` with appropriate precision and rounding modes. Never use `float` or `double` for financial calculations. Database transactions MUST be properly managed with `@Transactional` annotations. All financial operations MUST be atomic and consistent. Implement proper database constraints, foreign keys, and validation rules. Use optimistic locking for concurrent updates to prevent data corruption.

**Rationale**: Financial calculations require absolute precision. Rounding errors or data inconsistencies can lead to incorrect balances, reports, and legal issues. BigDecimal ensures decimal precision, and proper transaction management prevents partial updates.

### III. Test-First Development (NON-NEGOTIABLE)
All financial logic MUST be covered by unit tests before implementation. Test-Driven Development (TDD) is mandatory for business logic, especially financial calculations. Integration tests are required for transaction flows, API endpoints, and database operations. Edge cases and boundary conditions MUST be tested (zero amounts, negative balances, large numbers, concurrent transactions). Test coverage for financial modules MUST exceed 90%. All tests MUST pass before code can be merged.

**Rationale**: Financial software cannot afford bugs. A single calculation error can result in incorrect balances, failed transactions, or regulatory violations. Comprehensive testing is the only way to ensure correctness.

### IV. Layered Architecture
The application MUST follow a strict layered architecture: Controller → Service → Repository → Database. Controllers handle HTTP requests/responses and validation. Services contain business logic and orchestration. Repositories handle data access. DTOs MUST be used for data transfer between layers. Domain entities MUST NOT be exposed directly in API responses. Each layer has clear responsibilities and dependencies flow in one direction only.

**Rationale**: Finance applications require clear separation of concerns for maintainability, testability, and security. Layered architecture enables proper transaction management, security boundaries, and makes the codebase easier to understand and modify.

### V. Performance & Scalability
Database queries MUST be optimized with proper indexes, pagination, and lazy/eager fetching strategies. N+1 query problems MUST be avoided. Use JPQL and Criteria queries appropriately. Implement caching for frequently accessed, non-sensitive data. API responses MUST be paginated for large datasets. Performance testing is required for critical paths (transaction processing, report generation). Database connection pooling MUST be properly configured.

**Rationale**: Finance applications often process large volumes of transactions and generate complex reports. Poor performance can lead to timeouts, poor user experience, and system failures during peak loads.

### VI. Code Quality & Maintainability
Code MUST follow Java and Spring Boot best practices. Meaningful variable names, clear method signatures, and comprehensive documentation are required. Complex business logic MUST be broken into smaller, testable methods. Code reviews are mandatory before merging. Refactoring is encouraged to improve code quality. Technical debt MUST be tracked and addressed. Code duplication MUST be eliminated through proper abstraction.

**Rationale**: Finance applications are long-lived and require ongoing maintenance. High code quality reduces bugs, makes onboarding easier, and enables safe refactoring of critical financial logic.

## Security Requirements

### Authentication & Authorization
- Spring Security with JWT tokens for stateless authentication
- Password hashing using BCrypt or Argon2
- Session management with appropriate timeouts
- Role-based access control (RBAC) with roles: USER, ADMIN, FINANCE_OFFICER
- All endpoints MUST be secured by default (whitelist approach for public endpoints)

### Data Protection
- All sensitive data MUST be encrypted at rest (database encryption)
- All data in transit MUST use HTTPS/TLS
- PII (Personally Identifiable Information) MUST be handled according to privacy regulations
- Financial data MUST never be logged in plain text
- Implement data retention and deletion policies

### Audit & Compliance
- All financial transactions MUST be logged with timestamp, user, and action details
- Audit logs MUST be immutable and tamper-proof
- Implement audit trail for all data modifications
- Compliance with financial data protection regulations (GDPR, PCI-DSS considerations)

## Development Workflow

### Code Review Process
- All code changes require at least one approval before merging
- Security-sensitive changes require additional security review
- Financial calculation changes require review by someone familiar with the business logic
- Code reviews MUST verify test coverage and security compliance

### Testing Requirements
- Unit tests for all business logic (especially financial calculations)
- Integration tests for API endpoints and database operations
- End-to-end tests for critical user flows (transaction creation, report generation)
- Performance tests for high-load scenarios
- Security tests for authentication, authorization, and input validation

### Quality Gates
- All tests MUST pass (unit, integration, e2e)
- Code coverage MUST exceed 80% overall, 90% for financial modules
- No high or critical security vulnerabilities
- Static code analysis (SonarQube, Checkstyle) MUST pass
- Build MUST succeed before merging

### Deployment
- Database migrations MUST be versioned and reversible
- Feature flags for gradual rollouts of new features
- Rollback plan required for all deployments
- Production deployments require approval and monitoring

## Technology Stack Standards

### Backend
- Java (LTS version)
- Spring Boot for framework
- Spring Data JPA with Hibernate as JPA implementation for ORM
  - Spring Data JPA provides repository abstraction and query methods
  - Hibernate implements the JPA specification and handles object-relational mapping
  - Both work together: Spring Data JPA uses Hibernate under the hood
- Oracle Database for persistence
- Spring Security for authentication/authorization
- Maven for build management
- Camunda for workflow orchestration and business process management (BPMN)

### Frontend
- **React** for UI framework (selected for better ecosystem and TypeScript integration)
- TypeScript for type safety
- Component-based architecture
- Responsive design for mobile and desktop

**Note**: Vue.js was considered but React was selected for this project. If frontend framework needs to change, update this constitution.

### Data Access
- Repository pattern with Spring Data JPA (which uses Hibernate as the JPA provider)
- Proper use of `@Transactional` for data consistency
- Lazy loading for relationships to avoid N+1 queries
- Database indexes on frequently queried columns
- Connection pooling configuration

## Governance

This constitution supersedes all other development practices and guidelines. All code, architecture decisions, and development processes MUST comply with these principles.

### Amendment Process
1. Proposed amendments MUST be documented with rationale
2. Amendments require review and approval
3. Version number MUST be updated according to semantic versioning:
   - MAJOR: Backward incompatible changes to principles
   - MINOR: New principles or significant expansions
   - PATCH: Clarifications and minor refinements
4. All dependent templates and documentation MUST be updated
5. Team MUST be notified of constitution changes

### Compliance Review
- All pull requests MUST verify compliance with constitution principles
- Regular architecture reviews to ensure ongoing compliance
- Security audits at least quarterly
- Performance reviews for critical paths

### Version History
- Version 1.0.0: Initial constitution creation for Finance Ninja platform
- Version 1.0.1: Added Camunda for workflow orchestration, specified Maven as build tool
- Version 1.0.2: Selected React as frontend framework, clarified Spring Data JPA/Hibernate relationship

**Version**: 1.0.2 | **Ratified**: 2025-12-17 | **Last Amended**: 2025-12-17
