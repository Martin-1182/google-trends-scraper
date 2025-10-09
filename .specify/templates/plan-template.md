# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: PHP 8.2+
**Framework**: Laravel 12.x
**Primary Dependencies**: Laravel Breeze (authentication), Laravel Sail (Docker), Pest PHP (testing)
**Storage**: MySQL/MariaDB via Eloquent ORM
**Testing**: Pest PHP (feature tests, unit tests, integration tests)
**Target Platform**: Web (browser-based), Docker containers for development
**Project Type**: Web application (Laravel MVC)
**Performance Goals**: <200ms p95 response time for API/web requests
**Constraints**: PSR-12 compliance, Laravel conventions, TDD workflow
**Scale/Scope**: [domain-specific, e.g., 10k users, 100 endpoints or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Verify compliance with `.specify/memory/constitution.md` principles:

- **I. Laravel Conventions**: Does feature follow MVC, use Eloquent/Query Builder, thin controllers, Form Requests?
- **II. Test-First Development (NON-NEGOTIABLE)**: Are tests planned before implementation? Red-Green-Refactor workflow?
- **III. Security & Data Protection**: Authentication via Laravel's built-in systems? Input validation? CSRF/XSS prevention?
- **IV. Performance & Scalability**: N+1 query prevention? Heavy operations queued? Caching planned? <200ms p95 target?
- **V. Code Maintainability**: Clear naming? Documentation planned? PHPDoc annotations? No code duplication?

**Quality Standards**: PSR-12 compliance? Laravel Pint formatting? Proper error handling with HTTP codes?

**Violations**: If any principle is violated, document in Complexity Tracking section with justification.

## Project Structure

### Documentation (this feature)

```
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```
# [REMOVE IF UNUSED] Option 1: Laravel Web Application (DEFAULT for this project)
app/
├── Http/
│   ├── Controllers/      # Thin controllers (delegate to Services)
│   ├── Requests/         # Form Request validation classes
│   └── Middleware/       # Custom middleware
├── Models/               # Eloquent models
├── Services/             # Business logic layer
├── Policies/             # Authorization policies
└── Jobs/                 # Queueable jobs

resources/
├── views/                # Blade templates
└── js/                   # Frontend JavaScript (Vite)

routes/
├── web.php               # Web routes
├── api.php               # API routes
└── console.php           # Artisan commands

database/
├── migrations/           # Database migrations (reversible)
├── seeders/              # Database seeders
└── factories/            # Model factories for testing

tests/
├── Feature/              # Feature tests (user-facing workflows)
├── Unit/                 # Unit tests (individual classes)
└── Integration/          # Integration tests (DB, third-party services)

# [REMOVE IF UNUSED] Option 2: API-Only Laravel Application
app/
├── Http/
│   ├── Controllers/Api/  # API controllers
│   ├── Requests/         # Form Request validation
│   └── Resources/        # API resources (JSON transformers)
├── Models/               # Eloquent models
├── Services/             # Business logic
└── Jobs/                 # Background jobs

tests/
├── Feature/Api/          # API feature tests
└── Unit/                 # Unit tests

# [REMOVE IF UNUSED] Option 3: Single project (Non-Laravel)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
