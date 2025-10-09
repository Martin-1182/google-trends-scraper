# Google Trends Constitution

<!--
SYNC IMPACT REPORT - Constitution v1.0.0 (Initial Creation)
================================================================================
Version Change: None → 1.0.0
Type: MINOR (initial constitution establishment)
Rationale: First formalization of project governance and development principles

Modified Principles: N/A (initial creation)
- All principles newly established based on Laravel best practices and project context

Added Sections:
- Core Principles (5 principles covering Laravel conventions, testing, security, performance, maintainability)
- Quality Standards (code quality, documentation, error handling)
- Development Workflow (review process, deployment, monitoring)
- Governance (amendment procedure, compliance, versioning)

Removed Sections: N/A (initial creation)

Templates Requiring Updates:
- ✅ plan-template.md - UPDATED: Added detailed Constitution Check with all 5 principles, updated Technical Context with Laravel defaults, updated Project Structure with Laravel-specific directories
- ✅ spec-template.md - No changes needed: Requirements sections align with functional requirements principle
- ✅ tasks-template.md - No changes needed: Test-first workflow mentioned, aligns with TDD principle
- ✅ agent-file-template.md - No changes needed: Technology extraction compatible with Laravel stack

Follow-up TODOs: None

Created: 2025-10-09
================================================================================
-->

## Core Principles

### I. Laravel Conventions & Best Practices

**MUST follow Laravel framework conventions and architectural patterns**

- All features MUST adhere to Laravel's MVC (Model-View-Controller) architecture
- Database interactions MUST use Eloquent ORM or Query Builder (no raw SQL without justification)
- Routing MUST follow RESTful conventions where applicable
- Business logic MUST be encapsulated in Service classes or Actions (not Controllers)
- Controllers MUST remain thin, delegating complex operations to Services
- Form Requests MUST be used for validation logic (not inline controller validation)
- Migrations MUST be reversible (include both `up()` and `down()` methods)
- Configuration values MUST be stored in config files and accessed via `config()` helper
- Secrets and environment-specific values MUST use `.env` and never be committed

**Rationale**: Laravel conventions ensure maintainability, team collaboration, and leverage framework optimizations. Deviations create technical debt and confusion.

### II. Test-First Development (NON-NEGOTIABLE)

**Test-Driven Development (TDD) is MANDATORY for all features**

- Tests MUST be written BEFORE implementation code
- Tests MUST fail initially (Red phase)
- Implementation proceeds only after test failures are verified (Green phase)
- Refactoring occurs only with passing tests (Refactor phase)
- Feature Tests MUST cover user-facing workflows using `pest()` or `it()` syntax
- Unit Tests MUST cover individual class methods and edge cases
- Integration Tests MUST validate database interactions and third-party service integrations
- Test coverage SHOULD aim for 80%+ on critical business logic
- All tests MUST pass before merge to main branch

**Rationale**: TDD prevents regressions, documents expected behavior, enables confident refactoring, and reduces debugging time. Non-negotiable because quality and reliability are foundational.

### III. Security & Data Protection

**Security MUST be proactive, not reactive**

- Authentication MUST use Laravel's built-in systems (Breeze, Sanctum, Passport)
- Authorization MUST be enforced via Policies and Gates (not inline checks)
- All user inputs MUST be validated using Form Requests or validation rules
- SQL injection prevention MUST use parameterized queries (Eloquent/Query Builder)
- CSRF protection MUST be enabled for all state-changing requests
- XSS prevention MUST use Blade's `{{ }}` syntax (auto-escaping) or explicit `e()` helper
- Sensitive data (passwords, tokens) MUST be encrypted at rest
- API endpoints MUST use rate limiting via middleware
- Mass assignment vulnerabilities MUST be prevented via `$fillable` or `$guarded` properties
- Dependencies MUST be regularly updated to patch security vulnerabilities

**Rationale**: Security breaches damage user trust and project reputation. Proactive security practices are cheaper than incident response.

### IV. Performance & Scalability

**Performance MUST be measurable and optimized**

- Database queries MUST avoid N+1 problems (use eager loading: `with()`, `load()`)
- Heavy operations MUST be queued (use Jobs and Queue workers)
- Response times MUST target <200ms for p95 API requests
- Database indexes MUST be added for frequently queried columns
- Caching MUST be implemented for expensive computations (use `cache()` helper)
- Assets MUST be minified and versioned (use Vite for builds)
- Pagination MUST be used for large datasets (avoid loading all records)
- Database transactions MUST be used for multi-step data modifications
- Background jobs MUST have retry logic and failure handling

**Rationale**: Poor performance degrades user experience and increases infrastructure costs. Scalability issues compound as usage grows.

### V. Code Maintainability & Documentation

**Code MUST be self-documenting and maintainable by others**

- Class and method names MUST clearly describe their purpose (avoid abbreviations)
- Complex logic MUST include inline comments explaining the "why" (not "what")
- Public APIs MUST have PHPDoc blocks with `@param`, `@return`, `@throws` annotations
- Magic numbers MUST be replaced with named constants or config values
- Code duplication MUST be refactored into reusable methods or classes
- Feature documentation MUST be created in `docs/` or feature-specific READMEs
- Database schema changes MUST be documented in migration files with clear naming
- Breaking changes MUST be documented in CHANGELOG.md
- Code reviews MUST check for readability and maintainability

**Rationale**: Maintainability determines long-term project velocity. Unclear code creates onboarding friction and increases bug risk.

## Quality Standards

### Code Quality

- PHP code MUST follow PSR-12 coding standards
- Code MUST pass Laravel Pint formatting checks (`composer pint`)
- Static analysis SHOULD pass PHPStan/Larastan level 5+ (if configured)
- No unused imports, variables, or methods (IDE warnings MUST be addressed)
- Error suppression (`@`) MUST be avoided unless absolutely necessary with justification
- Dead code MUST be removed (not commented out)

### Documentation

- Feature specs MUST exist in `.specify/specs/[###-feature-name]/spec.md`
- Implementation plans MUST exist in `.specify/specs/[###-feature-name]/plan.md`
- API contracts MUST be documented (OpenAPI/Swagger or inline PHPDoc)
- Database schema MUST be documented via migrations and ER diagrams (if complex)

### Error Handling

- Exceptions MUST be caught and logged appropriately
- User-facing errors MUST provide helpful messages (not stack traces in production)
- HTTP status codes MUST be semantically correct (200, 201, 400, 401, 403, 404, 422, 500)
- Failed jobs MUST log errors and notify developers via configured channels

## Development Workflow

### Code Review Requirements

- All changes MUST go through pull request review
- At least one approval required before merge
- PR descriptions MUST link to feature spec and summarize changes
- Constitution compliance MUST be verified during review
- Tests MUST pass in CI/CD pipeline before merge

### Deployment Process

- Deployments MUST use Laravel's deployment best practices (`php artisan optimize`, `php artisan migrate --force`)
- Environment-specific configuration MUST be managed via `.env` files (not committed)
- Database migrations MUST be backward-compatible or include rollback procedures
- Zero-downtime deployment SHOULD be achieved via queue workers and maintenance mode
- Production deployments MUST be tagged with semantic version numbers

### Monitoring & Observability

- Application logs MUST use Laravel's logging facade (`Log::info()`, `Log::error()`)
- Errors MUST be tracked via error monitoring service (Sentry, Bugsnag, or similar)
- Performance metrics SHOULD be collected (response times, queue lengths, cache hit rates)
- Database query performance MUST be monitored in production (Laravel Telescope or similar)

## Governance

### Amendment Procedure

This constitution supersedes all other development practices. Amendments require:

1. **Proposal**: Document proposed change with justification and impact analysis
2. **Review**: Team discussion and approval (consensus or majority vote)
3. **Migration Plan**: Update dependent templates, documentation, and existing code
4. **Versioning**: Increment constitution version following semantic versioning

### Versioning Policy

- **MAJOR** (X.0.0): Backward-incompatible principle removals or redefinitions
- **MINOR** (x.Y.0): New principles added or material expansions to guidance
- **PATCH** (x.y.Z): Clarifications, wording fixes, non-semantic refinements

### Compliance Review

- All pull requests MUST verify constitution compliance
- Violations MUST be justified in `plan.md` Complexity Tracking section
- Repeated violations trigger architecture review and potential refactoring
- Constitution updates MUST propagate to all templates and documentation

### Runtime Development Guidance

For active technology stacks, commands, and recent project changes, refer to the auto-generated guidance file (if configured). This constitution defines the non-negotiable principles; runtime guidance adapts to current project state.

---

**Version**: 1.0.0 | **Ratified**: 2025-10-09 | **Last Amended**: 2025-10-09
