# Cacophony Project Documentation

Welcome to the Cacophony project documentation. This wiki provides technical reference material, architecture overviews, debugging and testing instructions, and contributor submission workflows.

## Navigation

- [System Architecture](Architecture)
- [Bug Reporting and Reproduction](Bug-Reporting-and-Reproduction)
- [Ticketing and HITL Gateway](Ticketing-and-HITL-Gateway)
- [UI Component Guide ("Lego Instructions")](Component-System-Lego-Guide)

## Overview

Cacophony is an autonomous code maintenance, refactoring, and test-driven evaluation engine designed to operate against git repositories. The system accepts discrete tasks, provisions isolated workspaces, runs language-specific compilers and test runners, evaluates output diagnostics, and submits pull requests.

### Core Repositories and Interfaces

- **GitHub Repository**: [https://github.com/Brennername/cacophony](https://github.com/Brennername/cacophony)
- **Issue Tracker**: [https://github.com/Brennername/cacophony/issues](https://github.com/Brennername/cacophony/issues)
- **Contributor Portal**: Available at `/issues` when running the local or self-hosted Cacophony daemon.
- **Administrative HITL Gateway**: Available at `/admin/hitl-gateway` for review and sanitization of incoming external submissions.

---

