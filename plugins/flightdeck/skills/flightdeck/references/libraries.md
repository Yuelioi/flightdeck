# Project libraries

Create a library only for a useful first entry. Link it from Deck or a related page, directly or through an overview when there are multiple destinations. Keep one authoritative body.

| Library | Keep here | Enter when |
| --- | --- | --- |
| `knowledge/` | Verified, reusable project practices, including architecture guidance when useful. See [knowledge.md](knowledge.md) for capture and version scope. | A decision needs a project practice. Use a direct link or find the relevant topic through its overview. |
| `troubleshooting/` | Reusable clues from a costly resolved blockage or a user-supplied solution, organized by symptom or failure pattern. | A Work is blocked or a familiar failure appears; inspect matching clues before repeating expensive investigation. |
| `references/` | Durable source material, research and external references useful across Work. | A Work or selected topic links evidence or background needed for the decision. |

Work owns goal-specific context, plan, progress, unresolved investigation and next action. A
Work-specific specialist output can stay under its own optional `references/`; shared material
belongs in root `references/`. Source files, canonical repository docs, ADRs and externally
owned records remain where they are, linked rather than copied. Do not move existing files just
to populate a new library. Keep new entries [reachable](navigation.md).

## Troubleshooting clues

Before retrying a costly diagnosis, search likely symptoms or causes in `troubleshooting/` if it
exists. Compare the saved environment, version, observed signals and source links with the
current case. The saved remedy is a candidate: reproduce or validate its applicability before
using it. When it does not fit, continue diagnosis and keep that evidence in the current Work.

After a substantial investigation or a user-provided solution resolves a problem, capture a
plausibly reusable entry. State the symptom, conditions, verified cause or discriminating
evidence, remedy, verification, and known limits. Link the originating Work or source. If the
solution has not been checked, keep it in Work or supporting References as an unverified lead.
Update a matching failure-pattern entry instead of creating one per incident. For a mechanical
recurrence, consider a test, validator or other deterministic prevention in the repository.

## Reference material

Keep the source, provenance and question it helps answer clear. References are evidence and
background, not a second authoritative practice or implementation description. Work links a
needed item; proven reusable guidance is written once in Knowledge or Troubleshooting and links
back to its evidence. Keep a project-wide `references/` shelf selective so it does not become a
dump of every transient Work artifact.
