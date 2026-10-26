# Cacophony Project Documentation

Welcome to the Cacophony project documentation. This wiki provides technical reference material, architecture overviews, debugging and testing instructions, and contributor submission workflows.

## Navigation

- [Name Origin: The Pandemonium of Shouting Demons](Name-Origin)
- [System Architecture](Architecture)
- [Bug Reporting and Reproduction](Bug-Reporting-and-Reproduction)
- [Ticketing and HITL Gateway](Ticketing-and-HITL-Gateway)
- [UI Component Guide ("Lego Instructions")](Component-System-Lego-Guide)

## Overview

Cacophony is an autonomous code maintenance, refactoring, and test-driven evaluation engine designed to operate against git repositories. The system accepts discrete tasks, provisions isolated workspaces, runs language-specific compilers and test runners, evaluates output diagnostics, and submits pull requests.

## Name Origin: The Pandemonium of Shouting Demons

The name **Cacophony** directly derives from Oliver Selfridge's foundational 1959 artificial intelligence and cognitive architecture, the **Pandemonium model**, in which independent processing units called **demons** shout simultaneously in order to reach a decision on a matter.

In Selfridge's paradigm, specialized feature demons examine raw inputs and shout when they recognize specific patterns. Higher-level cognitive demons listen to this racket and shout with a volume proportional to their confidence. At the apex, the **Decision Demon** listens to the deafening bedlam—a literal cacophony of competing voices—and selects the loudest, most confident voice to determine the final action.

In the Cacophony engine, this principle is realized through a decentralized fleet of local edge models, specialized advisory reviewers, and automated test runners that concurrently propose diffs, critique implementations, and assert invariants until verified consensus is reached.

For complete historical context and reconstructed passages from Oliver Selfridge (1959), John Milton (1667), and Daniel Dennett (1991), see [The Origin of the Name](Name-Origin).

### Core Repositories and Interfaces

- **GitHub Repository**: [https://github.com/Brennername/cacophony](https://github.com/Brennername/cacophony)
- **Issue Tracker**: [https://github.com/Brennername/cacophony/issues](https://github.com/Brennername/cacophony/issues)
- **Contributor Portal**: Available at `/issues` when running the local or self-hosted Cacophony daemon.
- **Administrative HITL Gateway**: Available at `/admin/hitl-gateway` for review and sanitization of incoming external submissions.

---


