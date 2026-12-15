---
status: accepted
---

# Local libraries separate guidance and evidence

Date: 2026-10-20

## Decision

Work and Knowledge retain their existing behavior. Two other top-level libraries are created only
when a useful first entry exists, with an `index.md` and Deck link:
`troubleshooting/` for resolved failure clues and `references/` for shared supporting material.
Knowledge holds reusable practices. A Work may still own references specific to it.

On start or recovery, read the Knowledge overview when present. Check Troubleshooting for a
blockage or matching symptom, and References through a relevant link or question. A saved
troubleshooting remedy is a candidate that must be checked against the
current environment. Costly verified resolutions, including user-provided ones, can be distilled
by failure pattern. Repeated mechanical failures should also be considered for deterministic
prevention.

Reusable architecture guidance may remain in Knowledge. Existing repository docs remain at their
current paths; this decision does not move or rewrite them.

## Consequences

No new library is required. Existing material is not moved merely to fill categories. Navigation
stays short, and each conclusion has one authoritative body with links from other contexts. This
preserves ADR-0031's Knowledge discovery and ADR-0030's treatment of change-sensitive guidance.
