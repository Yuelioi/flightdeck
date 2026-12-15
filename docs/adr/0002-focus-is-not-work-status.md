---
status: accepted
---

# Focus is not Work status

The deck selects one focused Work for immediate recovery while any number of other Works may remain
Open and resumable. Switching Focus does not create a `Paused` lifecycle state; this avoids storing
the same navigation fact in both the deck and each Work.

Current behavior is refined by [ADR-0028](0028-focus-supports-scoped-parallel-work.md).
