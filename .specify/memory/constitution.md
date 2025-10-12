# Google Trends Tracker Constitution

<!--
=============================================================================
SYNC IMPACT REPORT
=============================================================================
Version Change: [NEW] → 1.0.0
  Rationale: Initial constitution establishment for the Google Trends Tracker project

Modified Principles: N/A (initial creation)
Added Sections:
  - All core principles (I-VII):
    * I. SOLID Principles (NON-NEGOTIABLE)
    * II. Controller Design Discipline
    * III. Component Architecture
    * IV. Test-First Discipline
    * V. Service Layer & Contracts
    * VI. Enums & Type Safety
    * VII. Observability & Error Handling
  - Architecture Standards (Data Flow, Storage Strategy, API Integration, Scheduled Tasks)
  - Development Workflow (Code Quality Gates, Complexity Justification, Technology Constraints)
  - Governance (Constitution Authority, Amendment Process, Versioning Policy, Compliance Review)

Removed Sections: N/A

Templates Status:
  ✅ .specify/templates/plan-template.md - Updated Constitution Check section with specific gates
  ✅ .specify/templates/spec-template.md - Reviewed, compatible (user stories, requirements structure aligned)
  ✅ .specify/templates/tasks-template.md - Reviewed, compatible (test-first approach aligned)
  ✅ .claude/commands/*.md - Reviewed, no changes needed (no agent-specific references to update)

Follow-up TODOs: None

Date: 2025-10-12
=============================================================================
-->

## Core Principles

### I. SOLID Principles (NON-NEGOTIABLE)

All code MUST adhere to SOLID design principles:
- **Single Responsibility**: Each class has one reason to change
- **Open/Closed**: Open for extension, closed for modification
- **Liskov Substitution**: Subtypes must be substitutable for base types
- **Interface Segregation**: No client forced to depend on unused methods
- **Dependency Inversion**: Depend on abstractions, not concretions

**Rationale**: SOLID principles ensure maintainable, testable, and scalable code architecture. Given the complexity of web scraping, data transformation, and API integrations, proper separation of concerns is critical.

### II. Controller Design Discipline

Controllers MUST follow these rules:
- Only CRUD methods allowed (index, create, store, show, edit, update, destroy)
- If another method is needed, create a new controller
- Single-method controllers MUST use `__invoke()`
- Complex logic MUST be extracted to Action classes
- Controllers orchestrate; they do not implement business logic

**Rationale**: Keeps controllers thin, predictable, and easy to test. Action classes provide explicit, reusable, and testable business operations.

### III. Component Architecture

Livewire components MUST be:
- Small and isolated (specific UI section, form, widget)
- Single-purpose (one concern per component)
- NOT full-page views or monolithic components
- Performance-conscious (minimize reactive properties)

**Rationale**: Small components improve performance, readability, reduce complexity, and enable better testing. Large components become maintenance bottlenecks.

### IV. Test-First Discipline

Testing requirements:
- PEST framework MUST be used for all tests
- Critical paths MUST have contract tests (API responses, scraping outputs)
- Integration tests MUST cover: CSV parsing, Google Sheets API, scheduled tasks
- Test structure: `tests/Feature/`, `tests/Unit/`, `tests/Integration/`
- Tests document expected behavior

**Rationale**: Automated testing prevents regressions in scraping logic, data transformations, and API integrations. Web scraping is fragile; tests catch breakage early.

### V. Service Layer & Contracts

Business logic MUST use:
- Services for complex operations (scraping, data transformation, API calls)
- Traits for shared behavior (WITH interfaces/contracts)
- Contracts (interfaces) for dependency injection
- Avoid fat models; logic belongs in services

**Rationale**: Services and contracts enable testing with mocks, ensure loose coupling, and provide clear boundaries between layers.

### VI. Enums & Type Safety

Type requirements:
- PHP 8.2+ enums MUST be used for fixed value sets
- NO database enums allowed
- Type hints MUST be used on all method signatures
- Strict types enabled in all PHP files

**Rationale**: PHP enums provide type safety, IDE support, and refactoring confidence. Database enums are migration nightmares.

### VII. Observability & Error Handling

All code MUST include:
- Structured logging for scraping operations (Laravel Log facade)
- Error context (URL, parameters, response status)
- Rate limit detection and backoff strategies (429 errors)
- Failed job tracking (queue failures logged)
- Debug mode outputs for development troubleshooting

**Rationale**: Web scraping and external APIs are unpredictable. Comprehensive logging enables debugging production issues without reproducing them locally.

## Architecture Standards

### Data Flow
- User Input → Controller → Action/Service → Model → Database
- External API → Service → Data Transformer → Model → Database
- Scheduled Task → Action → Service → Queue → Worker → Database

### Storage Strategy
- CSV data stored as JSON in database (properly indexed)
- Files labeled by section and timestamp
- Use Eloquent casts for JSON columns
- Soft deletes for projects

### API Integration
- Google Sheets API uses service account: `sheets-writer@invelity-49165.iam.gserviceaccount.com`
- Credentials stored in `.env`, never committed
- API calls wrapped in services with retry logic
- Rate limiting respected (Google Trends 429 prevention)

### Scheduled Tasks
- Daily execution at 05:00 for "Running" projects
- Use Laravel Scheduler, not cron directly
- Tasks queued (not synchronous)
- Failed tasks logged and alerted

## Development Workflow

### Code Quality Gates
1. All PRs MUST pass PEST test suite
2. Laravel Pint MUST pass (code style)
3. No direct commits to `master` branch
4. Action classes required for complex controller logic

### Complexity Justification
If violating simplicity (e.g., introducing repository pattern, multiple abstraction layers), MUST document:
- Why the pattern is needed
- What simpler alternative was rejected and why
- How it improves maintainability

### Technology Constraints
- **PHP**: 8.2+
- **Laravel**: 12.x
- **Testing**: PEST
- **Frontend**: Livewire 3 + Alpine.js + Tailwind CSS 4 + Flowbite
- **Scraping**: Playwright/Puppeteer (headless browser for JS-rendered content)
- **Python Integration**: omaralalwi/laravel-py (if Python scripts needed)

## Governance

### Constitution Authority
- This constitution supersedes all other coding practices and style guides
- All team members MUST follow these principles
- All PR reviews MUST verify compliance with core principles

### Amendment Process
1. Propose amendment with rationale in team discussion
2. Document why change is needed and impact analysis
3. Require approval from project lead
4. Update constitution with version bump (semantic versioning)
5. Update dependent templates and commands
6. Announce changes to team with migration guidance

### Versioning Policy
- **MAJOR**: Backward-incompatible governance changes (principle removal/redefinition)
- **MINOR**: New principle added or section materially expanded
- **PATCH**: Clarifications, wording fixes, non-semantic refinements

### Compliance Review
- All PRs reviewed against constitution principles
- Constitution violations flagged in PR comments
- Violations require justification or code changes

### Runtime Guidance
- For development best practices beyond governance, see project README.md
- For specific implementation patterns, see .docs/spec_doc.md

**Version**: 1.0.0 | **Ratified**: 2025-10-12 | **Last Amended**: 2025-10-12
