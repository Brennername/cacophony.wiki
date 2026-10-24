# Bug Reporting and Reproduction

This document outlines the process for identifying bugs within Cacophony, reproducing them in an isolated environment, and submitting comprehensive bug reports to the issue tracker.

## How to Find and Identify Bugs

Bugs within the system generally fall into three categories:

1. **Compilation and Build Failures**:
   - TypeScript compiler diagnostic errors across monorepo workspaces.
   - Run a full clean build to verify compilation:
     ```bash
     npm run build --workspaces
     ```

2. **Unit and Integration Test Failures**:
   - Engine test failures:
     ```bash
     # Compile engine first
     npm run build --workspace=@cacophony/engine
     # Run all unit tests
     node --test packages/engine/dist/tests/*.test.js
     # Run a specific test suite
     node --test packages/engine/dist/tests/task_complexity_estimator.test.js
     ```
   - Frontend test failures:
     ```bash
     npm test --workspace=@cacophony/frontend -- --watch=false
     ```

3. **Runtime Daemon and Scheduler Exceptions**:
   - Inspect daemon logs for unhandled rejections or timeout aborts:
     ```bash
     # Standard daemon log location
     tail -f ~/.cacophony/logs/daemon.log
     ```
   - Inspect HTTP API errors returned to the frontend or curl requests.

## How to Capture and Structure a Bug Report

To ensure an issue can be reproduced and resolved efficiently, include the following details in your report:

### 1. Clear Technical Summary
Use a concise, descriptive title indicating the affected subsystem:
- Good: `[engine/scheduler] TaskComplexityEstimator throws on empty focusFiles array`
- Poor: `The scheduler is broken again`

### 2. Affected Subsystem
Specify the package and directory:
- `@cacophony/engine` (`src/scheduler`, `src/daemon`, `src/refactoring`, `src/auth`, `src/security`)
- `@cacophony/db` (`src/migrations`, `src/repositories`)
- `@cacophony/frontend` (`src/app/components`, `src/app/services`, `src/app/guards`)
- `@cacophony/shared-types`

### 3. Environment Information
- Operating System and Version (e.g., Linux Ubuntu 24.04 x86_64)
- Node.js version (`node -v`, required: 20+)
- npm version (`npm -v`)
- Commit hash or tag (`git rev-parse HEAD`)

### 4. Reproduction Steps
Provide deterministic, step-by-step instructions:
1. Start daemon with `npm start`
2. Send HTTP request `POST /api/hitl/sync` with header `...`
3. Observe process termination with exit code 1

### 5. Observed vs Expected Behavior
- **Observed**: Exact terminal output, stack trace, or HTTP status code.
- **Expected**: Expected return payload, status code, or state change.

### 6. Focus Files
List the specific source files involved in the defect:
- `packages/engine/src/scheduler/TaskComplexityEstimator.ts`
- `packages/engine/src/daemon/CacophonyHttpServer.ts`

## Where to Submit Tickets

You can submit tickets through either of the following channels:

1. **GitHub Issues Tracker (Standard Web Interface)**:
   - Visit [https://github.com/Brennername/cacophony/issues](https://github.com/Brennername/cacophony/issues)
   - Click "New Issue" or open the bug report template directly:
     [Submit New Bug Report](https://github.com/Brennername/cacophony/issues/new?template=bug_report.md)

2. **Cacophony Contributor Portal (Local / Web Interface)**:
   - Navigate to `/issues` in the Cacophony web application.
   - Click "Sign in with GitHub" to authenticate via free GitHub OAuth.
   - Click "Submit New Issue" to open the pre-filled bug report form.
   - View the live processing status of your submitted tickets as they undergo review and execution.

> **Important Contributor Notice**: All externally submitted issues display the notice:
> *"We will begin working on your issue after HITL review"*.
> External tickets are quarantined in the Human-in-the-Loop gateway until verified by an administrator to prevent prompt injection and unauthorized model execution.

---

