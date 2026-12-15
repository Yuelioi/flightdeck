---
status: accepted
---

# Work has three lifecycle states

Work is Open while resumable, Finished only when its Goal and applicable acceptance checks are
satisfied, and Stopped when an unsatisfied Goal is deliberately cancelled or superseded. Blocked
conditions remain Current/Next facts and switching Focus does not create a Paused state, preventing
the lifecycle from becoming a workflow engine.

Current behavior is refined by [ADR-0029](0029-completion-needs-confirmation-and-readable-history.md).
