# System Architecture

Cacophony is structured as a TypeScript monorepo orchestrated with npm workspaces. The codebase separates data models, persistent storage, scheduling and execution logic, web presentation, and developer tooling into dedicated packages.

## Monorepo Structure

```
cacophony/
  packages/
    shared-types/      # Common interfaces, Zod schemas, and DTOs
    db/                # SQLite persistence, migrations, and repository implementations
    engine/            # Daemon, task scheduler, git integration, test harnesses, and LLM bridge
    frontend/          # Angular standalone application with mobile-first UI components
    tools/             # Build scripts, migration helpers, and maintenance utilities
  docs/                # Project documentation and specifications
```

### Package Responsibilities

1. **`@cacophony/shared-types`**:
   - Contains immutable type definitions shared across backend and frontend.
   - Defines schemas for tasks, HITL tickets, models, fleet nodes, evaluation benchmarks, and user sessions.
   - Guarantees strict contracts without circular dependencies between packages.

2. **`@cacophony/db`**:
   - Uses `better-sqlite3` operating in Write-Ahead Logging (WAL) mode.
   - Contains linear migrations registered in `MigrationRegistry.ts`.
   - Exposes concrete repository classes (`TaskRepository`, `HitlTicketRepository`, `UserSessionRepository`, `AuditLogRepository`) implementing domain interfaces.

3. **`@cacophony/engine`**:
   - Houses `CacophonyDaemon`, the long-running daemon managing background processes.
   - Houses `CacophonyHttpServer`, providing REST and Server-Sent Event (SSE) endpoints.
   - Contains `TaskScheduler` and `TaskComplexityEstimator`, handling priority-based dispatch, queue aging, and task decomposition.
   - Contains `TypeScriptMethodSplicer` for precise AST manipulation during refactoring stages.
   - Contains `DiagnosticPreFlightChecker` for compiler diagnostic parsing and error sanitization.
   - Contains `PromptSlipstreamGuard` and `HitlIssueIngestionService` for safe community issue intake.

4. **`@cacophony/frontend`**:
   - Single-Page Application (SPA) built on Angular with signals and standalone components.
   - Implements mobile-first layouts with CSS variables for light and dark theme switching.
   - Includes reusable components: `app-scrollable-tabs`, `app-collapsible-sidebar`, `app-metric-card`, and `app-terminal-panel`.
   - Provides contributor `/issues` view and administrator `/admin/hitl-gateway` view.

5. **`@cacophony/tools`**:
   - Command-line utilities for database inspections, manual migration runs, and task queue seeding.

## Runtime Data Flow

1. **Issue Arrival**:
   - External issues are polled from GitHub via `HitlIssueIngestionService`.
   - The issue content is scanned by `PromptSlipstreamGuard` to detect prompt injection or adversarial payloads.
   - External tickets are stored in `hitl_tickets` with status `HITL_PENDING`.

2. **HITL Review**:
   - System administrator accesses `/admin/hitl-gateway`.
   - Administrator inspects flagged tokens, edits task prompt hints, and either approves or rejects the submission.

3. **Arena Execution**:
   - Approved tickets become active tasks with `P1` priority.
   - The scheduler matches task requirements with available local or remote model workers.
   - A fresh git workspace branch is provisioned.
   - The task executes in isolated stages: scaffolding, implementation, compiler verification, and test execution.

4. **Pull Request Submission**:
   - When all unit and integration tests pass, changes are committed to a feature branch.
   - A pull request is pushed to Gitea/GitHub for review.

---

