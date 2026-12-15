---
status: accepted
---

# Knowledge keeps useful versions and verification anchors

Ordinary Knowledge remains unversioned prose. When a practice differs by node/API/product version,
state applicability in headings or text. Keep small differences together; split independently useful
versions into ordinary topic files only when necessary, linked from a readable local topic entry.
Preserve important older guidance for legacy use, migration, or explanation. Git history must not
be the only way to retrieve it.

For important change-sensitive guidance, optionally record last verification date, applicability
scope, and the Git commit actually verified. Include repository identity when needed and disclose
uncommitted differences rather than presenting HEAD as an exact verified snapshot. No fabricated
baseline, per-edit revision record, required metadata, or automatic stale state is introduced.

Reusing selected guidance checks the target scope and relevant changes, including working-tree
and dependency changes where consequential. Age is a reason to inspect, not proof of expiry.
Update affected guidance from evidence; if the baseline or accumulated changes make incremental
review unreliable, re-verify and rewrite that scope while retaining useful other versions.
Wording edits or routine consultation do not refresh verification dates.

This refines the repair/remove wording of ADR-0026 and bounded discovery in ADR-0027. Their
metadata-free, advisory, demand-grown model remains; optional evidence is ordinary Markdown.
