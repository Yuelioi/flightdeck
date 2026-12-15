---
status: accepted
---

# Deck stays at Work granularity

The deck presents one Open Work list with exactly one Focus marker and stable project links. It
never points to Plan stages, Slices, Steps, References, or commits, so local execution and small
commits do not churn the repository-wide landing page; only Work creation, focus changes, and
terminal lifecycle changes update it.

Current behavior is refined by [ADR-0028](0028-focus-supports-scoped-parallel-work.md).
