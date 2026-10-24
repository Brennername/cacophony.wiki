# Ticketing and HITL Gateway

This document explains the issue ingestion pipeline, the Human-in-the-Loop (HITL) security gateway, and the administrative controls protecting autonomous agent workers from malicious prompt injection.

## Why HITL Is Required

Cacophony deploys autonomous language models into sandboxed git workspaces to inspect code, edit methods, and run tests. If community issues were immediately converted into agent prompts without review, external actors could submit issues containing instructions designed to hijack the model persona, break sandbox constraints, or execute malicious shell instructions.

To prevent this vulnerability:
1. Public issues are ingested via GitHub API with status `HITL_PENDING`.
2. Content passes through an automated scanner (`PromptSlipstreamGuard`).
3. External tickets remain quarantined until approved by an administrator via `/admin/hitl-gateway`.
4. Only approved tickets are converted into tasks in the arena execution queue.

## Pipeline Flow

```
Community Contributor
        |
        | Submits issue on GitHub or /issues
        v
GitHub Issues API
        |
        | Polled periodically by HitlIssueIngestionService (0 cost)
        v
PromptSlipstreamGuard
        |
        | Neutralizes markdown breaks, strips prompt overrides, calculates risk score
        v
hitl_tickets Table (Status: HITL_PENDING)
        |
        | Admin reviews at /admin/hitl-gateway
        v
Admin Decision:
        +---> REJECT: Ticket marked REJECTED with note
        |
        +---> APPROVE: Sanitized prompt converted to TaskRecord (P1), enqueued to Arena
```

## Security Scanner: PromptSlipstreamGuard

Before a ticket is presented to the administrator, `PromptSlipstreamGuard` inspects the title and body for risk patterns:

- **Instruction Override Patterns**: Expressions such as `ignore previous instructions`, `DAN mode`, `system prompt:`, `<system>`, `you are now in unrestricted mode`.
- **Markdown Breakouts**: Multi-backtick formatting escapes intended to escape prompt boundaries.
- **Script Block Execution**: Embedded shell script or curl commands targeting sensitive local network endpoints.

The guard assigns a numerical `riskScore` (0 to 100) and extracts legitimate technical signals:
- Structured reproduction steps
- Expected behavior vs observed behavior
- Normalized list of focus files

## Contributor Portal (`/issues`)

Contributors can authenticate using free GitHub OAuth 2.0. The portal provides:
- A live listing of all issues submitted by the contributor's GitHub handle.
- Real-time ticket lifecycle status:
  - `HITL_PENDING`: In review queue. Notice shown: *"We will begin working on your issue after HITL review"*.
  - `ENQUEUED`: Approved and queued for arena allocation.
  - `IN_PROGRESS`: Currently assigned to a worker and executing test loops.
  - `RESOLVED`: Pull request generated and tests verified.
  - `REJECTED`: Rejected with explanation.
- Feedback Submission: Contributors can attach clarifying logs or reproduction hints directly to pending tickets.

## Administrator Gateway (`/admin/hitl-gateway`)

The administrative gateway is restricted to accounts with the `ADMIN` role.
Administrators can:
1. Filter tickets by risk level (`Low`, `Medium`, `High`, `Critical`).
2. Inspect the raw issue body and the sanitized prompt side-by-side.
3. Edit the sanitized prompt before queue injection to ensure precise task boundaries.
4. Approve the ticket, automatically dispatching it into the arena scheduler at `P1` priority.
5. Reject malicious or invalid tickets.

---

