---
status: accepted
---

# Confirm delivery and keep readable Work history

At delivery or relevant recovery, AI checks the original Goal and acceptance, presents results,
and proactively requests completion confirmation. Until the user confirms the delivered Work,
Status remains Open with Current/Next describing the pending confirmation. No fourth status,
automatic timeout, or background reminder is introduced.

Permission to implement is not confirmation of the final result. Clear confirmation already
given for that result is reused, not requested again. Stopped requires deliberate cancellation
or authorization to stop, never age or inactivity alone.

After terminal transition, remove that Work from deck and summarize it in flightdeck/work/index.md:
link, status, concise result/reason, and known confirmation/stop date. Preserve other entries and
stable Work paths. The history is a readable summary, not a second status authority or Save log.
Unknown old dates stay unknown; migration does not demand retroactive confirmation.

Relevant recovery repairs navigation drift from Work evidence. It does not scan all history or
automatically reopen terminal Work. This refines ADR-0006, ADR-0015, and ADR-0017.
