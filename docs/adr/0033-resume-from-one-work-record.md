---
status: accepted
---

# Resume from one Work record

Date: 2026-12-16

## Context

A short handoff can fit the goal, acceptance, evidence and next action on one screen.
Spreading that information over a folder overview, context, plan and execution record
adds four places to check. Even a fully verified task used to need another conversation
to leave Focus. Larger efforts still need room for constraints, dependencies and local evidence.

## Decision

Keep Deck and a shared Work overview. Link new Work directly to `work/<id>/work.md`.
Start there and follow the links needed for the current decision. Preserve existing overviews
and detailed plans that help readers find constraints or acceptance. Create extra documents
only when they give a fresh session something the record cannot convey clearly.

During execution, finish on evidence for the whole goal. Honor explicit review requirements.
Saving for the day, listing, inspecting history and upgrading the workspace preserve lifecycle.
Keep version comparison in requested maintenance. Use the full package marker on creation
and after a verified upgrade.

## Consequences

The record must make acceptance visible or link to its owner. A passed stage, an assumption
or a missing check cannot justify completion. The overview remains stable across status changes.
Direct links keep small collections accessible. Larger libraries can still use summaries.
Moves require checking actual inbound links. Keep archived evidence intact.

This revises the recovery sequence in ADR-0014, the context requirement in ADR-0021,
the confirmation and history rules in ADR-0029, and the mandatory indexes and library
reads in ADR-0031 and ADR-0032. Their original rationale remains available. Existing
review gates and historical outcomes survive an upgrade.
